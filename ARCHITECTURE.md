# Luox Robot Lamp: Architecture

Stage 2, Challenge 2: AI system architecture. See also the [Proposal](../PROPOSAL.md) and the [Engineering plan](ENGINEERING_PLAN.md).

## 1. Data flow

```mermaid
flowchart LR
  subgraph SENS["Sensors"]
    CAM["OV5647 camera<br/>960×544, 30 FPS"]
    IMU["MPU6050 IMU<br/>100 Hz"]
    TOUCH["TTP223 touch"]
  end
  subgraph BPU["BPU: AI models"]
    BODY["Body detection<br/>you, head, hands"]
    FACE["Face landmarks<br/>head direction"]
    PHONE["YOLOv8<br/>phone"]
  end
  subgraph CPU["CPU: decisions"]
    FOCUS["Focus<br/>fusion + focused / slacking / away"]
    BEH["Behaviour<br/>30 min timer + movements"]
    SERVO["Servo control<br/>limits + stop"]
  end
  CAM --> BODY
  CAM --> FACE
  CAM --> PHONE
  BODY --> FACE
  BODY --> FOCUS
  FACE --> FOCUS
  PHONE --> FOCUS
  IMU --> FOCUS
  FOCUS --> BEH
  TOUCH --> BEH
  TOUCH -- "hold = stop" --> SERVO
  BEH --> SERVO
  SERVO --> HAT["PCA9685 HAT"] --> MOTORS["5 × MG946R servos"]
  SERVO -. joint angles .-> FOCUS
  SWITCH["Rocker switch"] -. cuts motor power .-> HAT
```

The camera image goes to all three models through shared memory, with no copying. A hold on the touch sensor goes straight to servo control, so stopping doesn't wait for the rest of the system. The rocker switch cuts motor power in hardware.

## 2. Modules

| Module (node) | Runs on | Does | Failure modes | Safe fallback |
|---|---|---|---|---|
| Camera (`mipi_cam`, TROS) | Camera ISP | Publishes 960 × 544 frames at 30 FPS | No frames; room too dark | Hold still; park after 5 s with no frames |
| Body detection (`mono2d_body_detection`, TROS) | BPU | Finds you, your head and your hands, with a tracking ID | Misses you for a moment; mixes you up with someone behind | Keep the last position for up to 1 s; stay with your tracking ID; missing for 5 s counts as *away* |
| Face landmarks (`face_landmarks_detection`, TROS) | BPU | Works out which way your head is turned | Face hidden, or tilted down while writing | Use the head box instead; head down with your hands moving counts as focused |
| Phone detection (`luox_phone`, YOLOv8) | BPU | Finds a phone, on every 3rd frame | Phone hidden or flat on the desk; false phone | Counts only when the phone overlaps your hand; the 10 min threshold ignores short false hits |
| IMU (`luox_imu`) | CPU | Reads the head's tilt and turn rate | I2C error | Use the commanded servo angles and log the error |
| Touch (`luox_touch`) | CPU | Turns the sensor into tap and hold | Missed tap; stuck on | A hold stops the motors; a signal stuck on for 10 s also stops and parks |
| Focus (`luox_focus`) | CPU | Fuses the IMU, servo angles and detections; decides focused, slacking or away | Wrong state | States must hold for several seconds before they count; slacking needs 10 min (phone) or 5 min (looking away) |
| Behaviour (`luox_behaviour`) | CPU | Runs the 30 min timer; chooses nod, angry shake or stretch; keeps the camera on you | Stuck in one state | Every movement has a time limit; a watchdog returns to idle |
| Servo control (`luox_servo`) | CPU → PCA9685 | Sends angles to the servos with joint limits and slow speed ramps | I2C error; servos stall or the supply sags | No new command for 200 ms → hold, then park slowly; on error, switch the PWM off |

## 3. Compute allocation

| Work | Where | Input size | Target rate |
|---|---|---|---|
| Body detection | BPU | 960 × 544 | 30 FPS |
| Face landmarks | BPU | 128 × 128 per face | 30 FPS |
| YOLOv8 phone detection | BPU | 640 × 640 | 10 FPS (every 3rd frame) |
| Image capture | Camera ISP | 960 × 544 | 30 FPS |
| Fusion, focus, behaviour | CPU | — | 10–30 Hz |
| IMU reading | CPU | — | 100 Hz |
| Servo output | CPU | — | 50 Hz |
| Off-board | None | — | The TROS web viewer (port 8000) is only for debugging |

**Assumptions**
- **Latency (T2 ≤ 150 ms):** capture about 33 ms, body detection about 10 ms, focus and behaviour about 5 ms, one 50 Hz servo tick 20 ms, servo response 20–40 ms. That adds up to about 110 ms.
- **Stop time (T4 ≤ 100 ms):** a touch hold goes straight to `luox_servo`, which stops on the next 20 ms tick.
- **Power:** the RDK X5 has its own 27 W USB-C supply. The servos get 12 V into the HAT, whose regulator gives 5 V at 3 A, so movements are slow and ramped and not all joints move fast at once. The HAT is wired with jumpers, not stacked, so its 5 V never reaches the board.
- **Thermal:** the SoC temperature is logged during testing. If it climbs too high, phone detection drops to 5 FPS.

## 4. ROS 2 node graph

```mermaid
flowchart LR
  cam([mipi_cam]) -- "/hbmem_img 30 Hz" --> body([mono2d_body_detection])
  cam -- "/hbmem_img" --> face([face_landmarks_detection])
  cam -- "/hbmem_img" --> phone([luox_phone])
  body -- "/hobot_mono2d_body_detection 30 Hz" --> face
  body -- "/hobot_mono2d_body_detection" --> focus([luox_focus])
  face -- "/hobot_face_landmarks_detection 30 Hz" --> focus
  phone -- "/luox/phone 10 Hz" --> focus
  imu([luox_imu]) -- "/imu/data 100 Hz" --> focus
  servo([luox_servo]) -- "/luox/joint_states 50 Hz" --> focus
  focus -- "/luox/focus_state 5 Hz" --> beh([luox_behaviour])
  focus -- "/luox/target 30 Hz" --> beh
  touch([luox_touch]) -- "/luox/touch" --> beh
  touch -- "/luox/touch" --> servo
  beh -- "/luox/joint_goal 50 Hz" --> servo
```

| Topic | Message type | From → to | Rate | QoS |
|---|---|---|---|---|
| `/hbmem_img` | `hbm_img_msgs/HbmMsg1080P` (shared memory) | camera → body, face, phone | 30 Hz | Best effort, depth 1 |
| `/hobot_mono2d_body_detection` | `ai_msgs/PerceptionTargets` | body → face, focus | 30 Hz | Best effort, depth 5 |
| `/hobot_face_landmarks_detection` | `ai_msgs/PerceptionTargets` | face → focus | 30 Hz | Best effort, depth 5 |
| `/luox/phone` | `ai_msgs/PerceptionTargets` | phone → focus | 10 Hz | Best effort, depth 5 |
| `/imu/data` | `sensor_msgs/Imu` | IMU → focus | 100 Hz | Best effort, depth 10 |
| `/luox/joint_states` | `sensor_msgs/JointState` | servo → focus | 50 Hz | Best effort, depth 5 |
| `/luox/target` | `geometry_msgs/PointStamped` (your position, lamp-base frame) | focus → behaviour | 30 Hz | Best effort, depth 1 |
| `/luox/focus_state` | `std_msgs/String` (`focused`, `slacking_phone`, `slacking_away_look`, `away`) | focus → behaviour | 5 Hz and on change | Reliable, transient local |
| `/luox/touch` | `std_msgs/String` (`tap`, `hold_start`, `hold_end`) | touch → behaviour, servo | On event | Reliable, depth 10 |
| `/luox/joint_goal` | `sensor_msgs/JointState` | behaviour → servo | 50 Hz | Best effort, depth 1 (only the newest goal matters) |

Standard message types are used throughout, so no custom message package is needed.
