# Luox Robot Lamp

Luox is a 5-axis robot desk lamp that keeps you motivated while you study or work. Its camera follows you and tells whether you're focused or slacking, and Luox responds with expressive motion. All the AI runs on board the D-Robotics RDK X5.

Built for the **Robotics Dream Keeper Challenge, Winter 2026** by Ong Wei Zheng. Inspired by the open-source [LeLamp](https://github.com/humancomputerlab/LeLamp) by Human Computer Lab.

| Stage | Status | Documents |
|---|---|---|
| 1 · Ignite | Done | [Stage 1 evidence](#stage-1-evidence) |
| 2 · Build | Done | [Proposal](docs/PROPOSAL.md) · [Architecture](docs/ARCHITECTURE.md) · [Engineering plan](docs/ENGINEERING_PLAN.md) · [Roadmap](docs/ROADMAP.md) |
| 3 · Launch | Planned | Demo video and benchmarks |

## Stage 1 evidence

All evidence comes from my own RDK X5 running RDK OS 3.5.0.

### Challenge 1: Board bring-up (flash, network, SSH)

I flashed RDK OS 3.5.0 with RDK Studio, logged in to the board from my PC over SSH, and connected the board to Wi-Fi so it reaches the internet.

![Flashing RDK OS 3.5.0 in RDK Studio](docs/evidence/stage1/01a_flash_rdk_studio.png)

![Board online in RDK Studio, SSH verified](docs/evidence/stage1/01b_device_online_ssh_verified.png)

![SSH from my PC to the board, and ping to d-robotics.cc](docs/evidence/stage1/01c_device_ssh.png)

### Challenge 2: Sensor explorer (microphone)

**Interface: analog microphone in the board's 3.5 mm audio jack, read through ALSA (sound card 0, device 0) with `arecord`.** The level meter reaches 69 % with sound and drops to 00 % in silence.

![Microphone levels in arecord](docs/evidence/stage1/02_mic_speaking.png)

### Challenge 3: First AI task (YOLOv8 object detection on the BPU)

I ran D-Robotics' YOLOv8 Python sample on my own photo. The `[BPU_PLAT]` lines show it ran on the BPU. It found the scissors with 0.93 confidence, and labelled a pen as "knife" with 0.48.

![YOLOv8 running on the RDK X5](docs/evidence/stage1/03a_yolo_detection_on_board.png)

![YOLOv8 result image](docs/evidence/stage1/03b_yolo_detection_result.jpg)


## Hardware

| Part | Used for | Interface |
|---|---|---|
| D-Robotics RDK X5 V1.0 | Main computer with BPU | — |
| USB-C data cable to PC | RDK Studio Quick Connect and SSH | USB network (192.168.128.10) |
| Microphone | Stage 1 sensor test | 3.5 mm audio jack |
| OV5647 camera, MPU6050 IMU, TTP223 touch sensor, PCA9685 servo HAT, 5 × MG946R servos | Bought; built into the lamp in Stage 3 (see [Proposal §3](PROPOSAL.md#3-hardware)) | MIPI CSI, I2C, GPIO, PWM |

## Setup

### 1. Flash the board

1. Install **RDK Studio** on a Windows PC.
2. Open **Flasher**, choose **RDK X5**, choose the **RDK OS 3.5.0 Server** image, and write it.
3. Connect the board to the PC with a USB-C cable. RDK Studio shows it online at `192.168.128.10`.

### 2. Log in over SSH (from Windows PowerShell)

```bash
ssh root@192.168.128.10
uname -a
```

### 3. Connect the board to Wi-Fi

The USB connection only reaches the PC, so the board needs Wi-Fi for internet:

```bash
nmcli device wifi rescan
nmcli device wifi list
nmcli device wifi connect "<WIFI_NAME>" password "<WIFI_PASSWORD>"
ping -c 3 d-robotics.cc
```

The connection is saved and reconnects by itself after a reboot.

### 4. Test the microphone

```bash
arecord -l
arecord -D hw:0,0 -c 2 -r 48000 -f S16_LE -V stereo /dev/null
```

Speak and watch the level meter. Stop with `Ctrl+C`.

### 5. Run YOLOv8 on the BPU

Copy a photo to the board (PowerShell on the PC):

```powershell
scp .\pen.jpg root@192.168.128.10:/root/pen.jpg
```

Run detection on the board:

```bash
cd /app/pydev_demo/02_detection_sample/03_ultralytics_yolov8
python3 ultralytics_yolov8.py --test-img /root/pen.jpg --img-save-path /root/result_scissors.jpg
```

Copy the result back (PowerShell on the PC):

```powershell
scp root@192.168.128.10:/root/result_scissors.jpg .
```

## Dependencies

| Component | Version / location |
|---|---|
| RDK OS | 3.5.0 Server (Ubuntu 22.04.5 LTS, Linux 6.1.83 aarch64) |
| Python | Python 3, pre-installed |
| YOLOv8 sample | `/app/pydev_demo/02_detection_sample/03_ultralytics_yolov8`, pre-installed |
| YOLOv8 model | `yolov8x_detect_bayese_640x640_nv12.bin` in `/opt/hobot/model/x5/basic/`, pre-installed |
| Audio | ALSA `arecord`, pre-installed |
| PC tools | RDK Studio; Windows OpenSSH (`ssh`, `scp`) |

## Troubleshooting (problems I hit)

| Problem | Cause | Fix |
|---|---|---|
| `ping: Temporary failure in name resolution` | The board was only connected to the PC by USB, with no internet | Connect Wi-Fi with `nmcli` (Setup step 3) |
| First ping after a reboot fails | Wi-Fi is still connecting | Wait about a minute after boot |
| `/opt/tros/setup.bash: No such file or directory` | That path is for older ROS 2 Foxy builds | On Humble use `/opt/tros/humble/setup.bash`; I used the plain Python sample instead (Setup step 5) |
| RDK Studio freezes on "Translating..." | A `.jpg` was opened as text in File management | Restart RDK Studio; download files instead of opening them, or use `scp` |
| `scp` seems to do nothing | It was typed on the board, not on the PC | Run `scp` in PowerShell on the PC (line starts with `PS C:\...>`) |

## License

MIT, see [LICENSE](LICENSE).
