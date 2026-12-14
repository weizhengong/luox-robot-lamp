# Luox Robot Lamp: Roadmap

Details: [Proposal](PROPOSAL.md) · [Architecture](docs/ARCHITECTURE.md) · [Engineering plan](docs/ENGINEERING_PLAN.md)

## Stage 1: Ignite ✅

- [x] Flash RDK OS 3.5.0, set up SSH and Wi-Fi
- [x] Microphone on the 3.5 mm jack through ALSA
- [x] YOLOv8 running on the BPU

## Stage 2: Build ✅ (Sat 12 Dec)

- [x] Proposal, architecture, engineering plan and roadmap
- [x] Discord update
- [x] Showcase pull request

## Stage 3: Launch 🚀

**Body:** 2-servo head (base rotation and head tilt) on MG946R servos. It is my own design and uses no third-party files. The full arm comes back only if everything else is finished.

M3 and M4 don't need the printed parts, so do them while M2 prints.

### M1: Design

- [ ] Design the base, pan-tilt servo mounts and head for the MG946R
- [ ] Make room in the head for the OV5647, touch sensor and MPU6050, and leave slack for the camera ribbon at the pan joint
- [ ] Export the STL files

### M2: 3D print

- [ ] Print the base, servo mounts and head
- [ ] Test-fit an MG946R in its mount

### M3: Hardware checks

- [ ] Camera feed from the OV5647 on CAM0
- [ ] I2C devices found: PCA9685 (0x40) and MPU6050 (0x68)
- [ ] Each servo moves on its own; the touch sensor and IMU give valid readings

### M4: Both AI models together

- [ ] `mono2d_body_detection` and YOLOv8 phone detection run at the same time on the BPU
- [ ] Latency and resource use measured

### M5: Assembly

- [ ] Assemble the base, pan-tilt and head
- [ ] Calibrate each servo's centre position and safe movement limits

### M6: Main behaviours

- [ ] `luox_servo`: slow ramps, park and movement limits
- [ ] `luox_phone`: YOLOv8 phone detection as a ROS 2 node
- [ ] `luox_focus`: person tracking, focus state (focused, slacking, away) and the 30-minute work timer
- [ ] `luox_behaviour`: follow, idle, angry shake and pause
- [ ] Touch-to-stop on every movement command
- [ ] Log IMU tilt against commanded servo angles
- [ ] Demo mode with short thresholds (for example, phone for 10 s instead of 10 min)

**Done when:** Luox follows a person, reacts angrily to a phone, and stops moving when its head is held.

### M7: Demo and repository

- [ ] Fill in the T1–T4 benchmark table, and save the BPU proof, logs and screenshots to `docs/evidence/stage3/`
- [ ] Run a 30-minute stability test, and check how it recovers when a sensor disconnects
- [ ] README Quick Start, calibration, hardware connections and safety instructions
- [ ] Record the demo video (3–7 min, at least 30 s of continuous AI, using demo-mode thresholds)

### M8: Submission

- [ ] Upload the demo video and add its link to the README
- [ ] Final Discord announcement
- [ ] Update the showcase file to Stage 3 and open the final showcase pull request

## If behind schedule

Cut in this order:

1. Looking-away rule
2. Face landmark model
3. Nod animation
4. Stretch animation
5. Advanced IMU fusion (keep logging IMU tilt against commanded angles)

Never cut:

- Person following
- Phone detection
- Angry reaction
- Touch-to-stop
- Basic head movement
- Basic IMU logging (Stage 3 requires sensor fusion or a documented approach to timing several sensors)
- Demo video
