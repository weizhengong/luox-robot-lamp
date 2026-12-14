# Luox Robot Lamp: Proposal

Ong Wei Zheng · Robotics Dream Keeper Challenge, Winter 2026

## 1. Problem

When people study or work at a desk, they easily get carried away: they pick up their phone or scroll social media and lose time. Luox is a robot desk lamp that watches with its camera, notices when this happens, and uses expressive motion to keep them motivated.

## 2. Operating scenario and constraints

- **Where:** my desk at home.
- **When:** a whole day, split into several working periods with breaks in between.
- **Compute:** everything runs on the RDK X5. Its BPU gives 10 TOPS for AI, so all the vision models must fit within that, with no cloud or PC.
- **Budget:** about RM950 in total: RM650 for the RDK X5 and RM300 for the camera and motors. All parts are already bought.
- **Safety:** holding the lamp's head stops all motion at once.
- **Privacy:** camera frames stay on the RDK X5 and are never saved or sent.

## 3. Hardware

All parts are bought (from Cytron Malaysia unless noted).

| Part | Model | Connects by |
|---|---|---|
| Computer | D-Robotics RDK X5, with a 27 W USB-C PD adapter | — |
| Camera | OV5647 5 MP (Shopee), with a 22-to-15-pin cable | MIPI CSI |
| IMU | GY-521 MPU6050, on the lamp head | I2C (0x68) |
| Touch sensor | TTP223, on the lamp head | GPIO |
| Servo driver | Waveshare Servo Driver HAT (PCA9685) | I2C (0x40) |
| Motors | 5 × MG946R servos (plus 1 spare) | PWM from the HAT |
| Motor power | 12 V 2 A adapter → rocker switch → HAT | — |
| Lamp body | 3D-printed PLA parts, my own design for the MG946R | — |

## 4. User and interaction

**User:** someone who works alone at home and gets distracted easily.

| What you do | What Luox does |
|---|---|
| Tap its head | Starts a 30-minute work session |
| Stay focused | Watches you quietly and nods now and then |
| Work for 30 minutes | Does a stretch to tell you it's break time |
| Use your phone for 10 minutes, or look away from your work for 5 minutes | Moves in an angry way |
| Leave the desk | Pauses the timer until you come back |
| Hold its head | Stops all motion at once |

## 5. Perception, decision and actuation

**Perception (sensing)**
- **Camera and BPU:** D-Robotics' body detection model finds you, your head and your hands. YOLOv8 (tested in Stage 1) spots a phone in your hand. A face landmark model shows which way your head is turned.
- **IMU (MPU6050):** measures where the lamp head really points, because the servos don't report their position.
- **Touch (TTP223):** tap to start a session, hold to stop.

**Decision (thinking)**
- Every few seconds, Luox decides whether you're **focused**, **slacking** (phone in hand or looking away) or **away** (left the desk).
- A 30-minute timer runs while you work. When it ends, it's break time.
- Everything runs on the RDK X5 within its 10 TOPS: the models on the BPU, the decisions on the CPU.

**Actuation (moving)**
- Five MG946R servos, driven by the PCA9685 HAT, keep the camera pointed at you.
- Expressive movements: a quiet nod when you're focused, an angry shake when you're slacking, and a stretch at break time.

## 6. Innovation compared with a stock demo

| Stock RDK demo | Luox |
|---|---|
| Detects objects and draws boxes on a screen | Reacts physically: what it sees becomes movement |
| Uses a fixed camera | The camera rides on a 5-axis arm and follows you |
| Assumes the motors go exactly where they're told | Sensor fusion: the IMU measures where the head really points and corrects servo sag |
| Runs one model with one answer | Combines body detection, head direction and phone detection to tell focus from slacking |

Luox was inspired by LeLamp (GPL-3.0). The lamp body is my own redesign for the MG946R servos, and no LeLamp files are used.

## 7. Success targets (measured in Stage 3)

| # | Target | How it's measured |
|---|---|---|
| T1 | Detection runs at ≥ 25 FPS on the BPU | FPS log over 60 s |
| T2 | ≤ 150 ms from a camera frame to the motors starting to move | Timestamps in the log |
| T3 | A phone is detected within 8 s of picking it up, in 9 of 10 tries | Log of 10 staged tries |
| T4 | The motors stop ≤ 100 ms after you hold its head | Timestamps in the log |
