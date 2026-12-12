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

### Sat 12 Dec: Hardware foundation

- [ ] Start 3D printing: base, servo mounts, head and arm parts
- [ ] Connect the OV5647 to CAM0 and check the camera feed
- [ ] Run `mono2d_body_detection` and check detections in the web viewer
- [ ] Run YOLOv8 phone detection on its own
- [ ] Run both AI models at the same time; measure latency and resource use
- [ ] Check the I2C devices: PCA9685 (0x40) and MPU6050 (0x68)
- [ ] Test each servo on its own
- [ ] Check the touch sensor and IMU readings

**Done when:** both AI models have run together, and every hardware part gives valid readings or moves.

### Sun 13 Dec: Mechanical assembly and intelligence

- [ ] Assemble the lamp base, head and available arm joints
- [ ] Calibrate each servo's centre position and safe movement limits
- [ ] `luox_servo`: slow ramps, park, hold-to-stop and movement limits
- [ ] `luox_phone`: YOLOv8 phone detection as a ROS 2 node
- [ ] `luox_focus`: person tracking and focus state (focused, slacking, away)
- [ ] `luox_behaviour`: follow, idle, angry shake, stretch and pause
- [ ] 30-minute work timer
- [ ] Make the timer and slacking thresholds configurable, with a short demo mode (for example, phone for 10 s instead of 10 min)
- [ ] Connect touch-to-stop to every movement command
- [ ] Log IMU tilt against commanded servo angles
- [ ] Test the full behaviour sequence

**Fallback decision, Sunday 4 PM:** if the full arm isn't assembled and calibrated, switch to a 2-servo head (base rotation and head tilt).

**Done when:** Luox follows a person, reacts angrily to a phone, and stops moving when its head is held.

### Mon 14 Dec: Stabilisation and showcase

- [ ] Fix integration issues and smooth out the movements
- [ ] Looking-away rule with face landmarks (if time allows)
- [ ] Measure T1–T4 and complete the benchmark table
- [ ] Save BPU proof, benchmark logs and screenshots to `docs/evidence/stage3/`
- [ ] Run a 30-minute stability test
- [ ] Check what happens when a sensor disconnects, and how it recovers
- [ ] README Quick Start: clone, build, launch, stop, recovery
- [ ] Document calibration, hardware connections and safety instructions
- [ ] Record the demo video (3–7 min, at least 30 s of continuous AI, using demo-mode thresholds)

**Done when:** the main features work reliably, the demo video is recorded and the repository can be reproduced.

### Tue 15 Dec (morning): Release and submission

- [ ] Upload the demo video and add its link to the README
- [ ] Final Discord announcement
- [ ] Update the showcase file to Stage 3
- [ ] Open the final showcase pull request

**Done when:** the documentation, demo video and showcase submission are complete.

## If behind schedule

Cut in this order:

1. Looking-away rule
2. Face landmark model
3. Nod animation
4. Stretch animation
5. Arm joints beyond base rotation and head tilt
6. Advanced IMU fusion (keep logging IMU tilt against commanded angles)

Never cut:

- Person following
- Phone detection
- Angry reaction
- Touch-to-stop
- Basic head movement
- Basic IMU logging (Stage 3 requires sensor fusion or a documented approach to timing several sensors)
- Demo video

## Critical milestones

| # | Milestone | When |
|---|---|---|
| M1 | Hardware checks complete | Sat night |
| M2 | Both AI models running together | Sat night |
| M3 | Arm assembled, or 2-servo fallback chosen | Sun 4 PM |
| M4 | Main interactive behaviours working | Sun night |
| M5 | Demo recorded and repository ready | Mon night |
| M6 | Final showcase submitted | Tue morning |
