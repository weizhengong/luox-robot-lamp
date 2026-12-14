# Luox Robot Lamp: Engineering Plan

Stage 2, Challenge 3: engineering plan. See also the [Proposal](../PROPOSAL.md), the [Architecture](ARCHITECTURE.md) and the [Roadmap](../ROADMAP.md).

## 1. Bill of materials

All parts are bought. Prices are the Cytron and Shopee listing prices, in Malaysian ringgit.

| # | Part | Qty | Supplier / SKU | Voltage / interface | Cost (RM) |
|---|---|---|---|---|---|
| 1 | D-Robotics RDK X5 | 1 | Cytron V-RDK-X5 | 5 V 5 A USB-C in; 40-pin 3.3 V I/O; 2 × MIPI CSI | 589 |
| 2 | 27 W PD 5 V 5 A USB-C adapter | 1 | Cytron V-AD-27W-PD | Powers the X5 only | owned |
| 3 | OV5647 5 MP camera module (Rev 1.3 type) | 1 | Shopee | MIPI CSI, 15-pin ribbon | 24.31 |
| 4 | FPC 22-way to 15-way camera cable, 50 cm | 2 | Cytron WR-CSI-2215-50 | X5 CAM0 to camera (1 spare) | 33.00 |
| 5 | GY-521 MPU6050 IMU | 1 | Cytron SN-MPU6050 | 3.3 V, I2C 0x68 | 10.50 |
| 6 | TTP223 capacitive touch sensor | 1 | Cytron SN-TTP223-MOD | 3.3 V, GPIO output | 2.50 |
| 7 | Waveshare Servo Driver HAT (PCA9685) | 1 | Cytron HAT-SERVO | 3.3 V logic, I2C 0x40; VIN 6–12 V; 5 V 3 A servo output | 69.00 |
| 8 | MG946R metal-gear servo | 6 | Cytron MG946R | 4.8–6 V PWM, 13 kg·cm at 6 V (5 joints + 1 spare) | 174.00 |
| 9 | 12 V 2 A adapter, 5.5 × 2.1 mm | 1 | Cytron AD-12-2 | Feeds the HAT's VIN | 9.90 |
| 10 | DC jack (female, 2.1 mm) to screw terminal | 1 | Cytron CN-126F-DC | Adapter plug to wires | 2.00 |
| 11 | Rocker switch, 2-pin, 6 A | 1 | Cytron SW-KCD-LB31-2IR | In the 12 V + wire: hardware stop | 1.60 |
| 12 | Servo extension cable, 30 cm | 5 | Cytron WR-EX-SERVO | Servo leads through the arm | 10.00 |
| 13 | 40-way female-female jumper wire, 30 cm | 1 | Cytron V-WR-JW-4030 | X5 header to HAT and head sensors | 3.80 |
| 14 | 3D-printed lamp parts, own design for the MG946R | 1 set | Self-printed, PLA | Servo pockets sized for 40.7 × 19.7 × 42.9 mm | ~20 |
| | **Total** | | | | **≈ 950** (≈ 361 without the RDK X5) |

**Wiring** (pin numbers to be checked against the board's printed pinout before connecting)

| RDK X5 40-pin header | Connects to |
|---|---|
| Pin 1 (3.3 V), pin 3 (SDA), pin 5 (SCL), pin 6 (GND) | Servo HAT logic and I2C |
| Pin 17 (3.3 V), pin 9 (GND), pins 3 and 5 (I2C) | MPU6050 on the lamp head |
| Pin 13 (GPIO) | TTP223 output |
| CAM0 | OV5647 through the 22-to-15-pin cable |

The servo HAT is wired with four jumpers, not stacked on the X5, so its 5 V never touches the board. The X5 and the servos share only ground. The 12 V adapter feeds the HAT's VIN through the rocker switch.

## 2. Timeline

| Date | Milestone |
|---|---|
| Nov 2026 | Stage 1 done: board set up, microphone, YOLOv8 on the BPU |
| Sat 12 Dec | Stage 2 submitted; camera with body and phone detection running on the BPU |
| Sun 13 Dec | Arm assembled; the lamp follows you, gets angry at your phone, stretches at break time, stops on hold |
| Mon 14 Dec | T1–T4 measured; Quick Start and docs written; demo video recorded |
| Tue 15 Dec | Stage 3 submitted (morning) |

Day-by-day tasks are in the [Roadmap](../ROADMAP.md).

## 3. Top five risks

| # | Risk | Mitigation | Trigger | Fallback |
|---|---|---|---|---|
| 1 | **Schedule:** printing or assembly takes longer than planned | Print overnight while working on software; build the simplest loop (follow the user) first | The lamp isn't following me by Sunday night | Switch to a 2-servo head (base turn and tilt) running the same software |
| 2 | **Servo power:** five servos sharing 3 A cause brown-outs or jitter | Slow, ramped movements; not all joints moving fast at once; the arm parks when idle | The HAT resets or the servos twitch | Lock one or two joints so fewer servos move |
| 3 | **Arm sag:** the head is heavier than the MG946R can hold steady, and the servos don't report their position | Light head; IMU measures the real tilt and corrects it | The head drifts more than 10° from where it should point | Track with base turn and head tilt only |
| 4 | **False alarms:** Luox gets angry when I'm actually working | Long thresholds (10 min phone, 5 min looking away); a phone only counts in my hand | The angry move happens during real work in testing | Keep phone detection and drop the looking-away rule |
| 5 | **Compute:** three BPU models at once miss the FPS or latency targets | Shared-memory images; phone detection on every 3rd frame | T1 below 25 FPS or T2 above 150 ms | Drop the face landmark model and use the head box only |

## 4. Repository structure

```text
luox-robot-lamp/
├── README.md            # Overview, setup, stage status, benchmarks
├── PROPOSAL.md          # Stage 2 proposal
├── ROADMAP.md           # Day-by-day plan
├── LICENSE              # MIT
├── src/                 # ROS 2 packages (Humble, TogetheROS.Bot)
│   ├── luox_phone/      # YOLOv8 phone detection on the BPU
│   ├── luox_imu/        # MPU6050 → sensor_msgs/Imu
│   ├── luox_touch/      # TTP223 → tap and hold
│   ├── luox_focus/      # fusion and focus state
│   ├── luox_behaviour/  # timer, movements, tracking
│   └── luox_servo/      # PCA9685 driver, limits, stop
├── launch/              # luox.launch.py starts every node
├── config/              # servo calibration and limits, thresholds
├── models/              # README with model download links (.bin files not committed)
├── cad/                 # lamp parts (STL)
├── tests/               # scripts that measure T1–T4
└── docs/
    ├── ARCHITECTURE.md
    ├── ENGINEERING_PLAN.md
    └── evidence/        # stage1/, stage3/ screenshots, logs, benchmark data
```
