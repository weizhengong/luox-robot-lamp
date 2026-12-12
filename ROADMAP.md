# Luox Robot Lamp: Roadmap

Day-by-day plan to the final submission on **Tuesday 15 December 2026**, working about 12 hours a day. Details: [Proposal](PROPOSAL.md) · [Architecture](docs/ARCHITECTURE.md) · [Engineering plan](docs/ENGINEERING_PLAN.md)

## Stage 1: Ignite ✅

- [x] Flash RDK OS 3.5.0, set up SSH and Wi-Fi
- [x] Microphone on the 3.5 mm jack through ALSA
- [x] YOLOv8 on the BPU (scissors at 0.93)

## Stage 2: Build ✅ (Sat 12 Dec)

- [x] Proposal, architecture, engineering plan, this roadmap
- [x] Discord update
- [x] Showcase pull request

## Stage 3: Launch

### Sat 12 Dec (evening)
- [ ] Start printing the lamp parts if they aren't printed yet
- [ ] OV5647 on CAM0; `mono2d_body_detection` running and checked in the web viewer
- [ ] YOLOv8 phone detection running at the same time
- [ ] `i2cdetect` shows the HAT (0x40) and MPU6050 (0x68); each servo moves; touch and IMU give readings

**Done when:** two models run live together, and every part gives data or moves.

### Sun 13 Dec
- [ ] Assemble the arm; set each servo's centre and limits
- [ ] `luox_servo`: slow ramps, park, hold-to-stop
- [ ] `luox_focus` and `luox_behaviour`: follow me, 30 min timer, nod, angry shake, stretch, pause when I leave
- [ ] IMU tilt vs commanded angle logged (fusion)

**Done when:** the lamp follows me, gets angry at my phone, and stops when I hold its head. If it doesn't by Sunday night, switch to a 2-servo head on Monday morning.

### Mon 14 Dec
- [ ] Looking-away rule with face landmarks (only if there's time)
- [ ] Measure T1–T4 and fill in the benchmark table
- [ ] README Quick Start (clone, build, launch, stop, recovery), calibration and safety notes
- [ ] Record the demo video (3–7 min, at least 30 s of continuous AI)

**Done when:** the video is recorded and the repo is complete.

### Tue 15 Dec (morning)
- [ ] Upload the video; add the link to the README
- [ ] Final Discord post
- [ ] Update the showcase file to Stage 3 and open the pull request

## If behind schedule

Cut in this order: looking-away rule → face landmark model → nod → arm joints beyond base turn and head tilt. Keep following, phone detection, the angry move, hold-to-stop and the demo video.
