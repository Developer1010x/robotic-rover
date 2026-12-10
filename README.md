# Robotic Rover

[![IEEE Xplore: CSITSS 2024](https://img.shields.io/badge/IEEE_Xplore-CSITSS_2024-00629B)](https://doi.org/10.1109/csitss64042.2024.10816816) ![Platform: ESP32](https://img.shields.io/badge/Platform-ESP32-E7352C?logo=espressif&logoColor=white) ![Arduino: IDE](https://img.shields.io/badge/Arduino-IDE-00878F?logo=arduino&logoColor=white) [![Licence: MIT](https://img.shields.io/badge/Licence-MIT-2EA44F)](LICENSE)

An ESP32-based robotic rover project with a Wi-Fi-controlled driving platform,
a live camera feed and a servo-driven robotic arm. The rover and the arm are
each operated from a browser on the same network, with no app to install.

> Note: This is a partially confidential project; only the firmware sketches in
> this repository are shared publicly.

## Paper

> **S Prajwall Narayana**, Sandeep S, Smit Patel, Yogesh M and K Badari Nath, "Web-Server Controlled Rover with Robotic Arm and Object Detection," *IEEE CSITSS 2024*. [doi:10.1109/csitss64042.2024.10816816](https://doi.org/10.1109/csitss64042.2024.10816816)

## Overview

The project is split into three independent Arduino sketches. Each one is a
complete program for one ESP32 or ESP32-CAM board:

- `CAM_Router.ino` and `Robot_Arm_router.ino` serve a web page and take
  `key,value` text commands over WebSockets.
- `OpenCV_Cam.ino` serves JPEG stills over plain HTTP.

All three join an existing Wi-Fi network (station mode) and listen on port 80.
None of them creates its own access point.

## Sketches

### `CAM_Router.ino`
The rover controller for an **ESP32-CAM (AI-Thinker)** board. It drives two
motors (differential drive), controls the light by PWM and streams VGA
(640x480) JPEG frames to the browser.

| Interface | Purpose |
|-----------|---------|
| `GET /` | Control page |
| WebSocket `/Camera` | Binary JPEG frames, sent to the most recently connected client only |
| WebSocket `/CarInput` | `MoveCar,<n>` (0 stop, 1 forward, 2 backward, 3 left, 4 right), `Speed,<0-255>`, `Light,<0-255>` |
| `GET /control?command=<c>` | `forward`, `backward`, `left`, `right` or `stop` |

- The drive arrows on the page respond to **touch only**, not mouse clicks.
- Motors stop and the light goes off when a `/CarInput` client disconnects.
- `/control` sets direction only. Speed is zero after boot, so the motors do not
  turn until a `Speed` command has been sent over `/CarInput` (the control page
  sends 150 when it connects).
- A `/control` movement continues until `stop` is sent. The reply is
  `Command received` even for a missing or unknown command.

### `Robot_Arm_router.ino`
Controls a four-servo arm (**Base, Shoulder, Elbow, Gripper**) on an ESP32.

| Interface | Purpose |
|-----------|---------|
| `GET /` | Slider page |
| WebSocket `/RobotArmInput` | `Base,<0-180>`, `Shoulder,<0-180>`, `Elbow,<0-180>`, `Gripper,<0-180>`, `Record,<1\|0>`, `Play,<1\|0>` |

- The sliders work with touch or mouse; the **Record** and **Play** buttons
  respond to touch only.
- Recording keeps the starting position and each later move with its delay, in
  RAM only. Starting a new recording clears the old one.
- Playback steps back to the starting position, waits two seconds, then replays
  the moves with their recorded delays. It **repeats until Play is turned off**.

### `OpenCV_Cam.ino`
A JPEG still server for an **ESP32-CAM (AI-Thinker)**, intended as a camera
source for OpenCV or other computer-vision code on a host machine (no such code
is included here).

| Path | Requested size | Size selected by `esp32cam` |
|------|----------------|-----------------------------|
| `/cam-lo.jpg` | 320x240 | 320x240 |
| `/cam-mid.jpg` | 350x530 | 800x600 |
| `/cam-hi.jpg` | 800x600 | 800x600 |

The library picks the first resolution at least as large in both directions, so
`mid` and `hi` currently give the same size.

### `RoverUtils.h`
A header-only set of optional helpers. **No sketch includes it yet**, so none of
its protections are active.

- `clampInt()`, `clampServoAngle()`, `clampPwm()`, `inRange()`: range handling
  for servo angles (0-180) and PWM duty values (0-255).
- `parseKeyValue()`: splits a `key,value` command and rejects input with no
  comma or an empty key.
- `connectWiFi()`: connects with a timeout (15 s by default).

## Hardware / Wiring Overview

| Component | Notes |
|-----------|-------|
| ESP32-CAM (AI-Thinker) | Runs `CAM_Router.ino` or `OpenCV_Cam.ino` (one at a time per board) |
| ESP32 development board | Runs `Robot_Arm_router.ino` |
| H-bridge motor driver (e.g. L298N) | One enable and two direction inputs per motor |
| 2x DC gear motors | Differential drive (left and right) |
| 4x hobby servos | Base, Shoulder, Elbow, Gripper |
| LED / light | PWM-controlled, on GPIO 4 |

**Motor pins (`CAM_Router.ino`):**
- Right motor: EnA `12`, IN1 `13`, IN2 `15`
- Left motor: EnB `12`, IN3 `14`, IN4 `2`
- Both enable inputs share GPIO `12`, so one speed applies to both motors.
- Light: GPIO `4` (the on-board flash LED on AI-Thinker boards)

GPIO 2, 12 and 15 are ESP32 strapping pins. If the board will not boot or flash
with the motor driver connected, disconnect those wires and try again.

**Servo pins (`Robot_Arm_router.ino`):**
- Base `27`, Shoulder `26`, Elbow `25`, Gripper `33` (all start at 90°)

**Camera pins:** the AI-Thinker ESP32-CAM pin map.

## Configuration

Set your Wi-Fi details in each sketch before uploading, replacing the values
already there. The variable names differ:

```cpp
// CAM_Router.ino and Robot_Arm_router.ino
const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// OpenCV_Cam.ino
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";
```

Do not commit real credentials.

> **Security:** the web pages, WebSockets and HTTP endpoints have no
> authentication or encryption. Anyone on the same network can drive the rover,
> move the arm or view the camera. Use a trusted network only.

## Build and Upload (Arduino IDE)

1. Install the **Arduino IDE**.
2. Add the ESP32 board support URL in *File → Preferences → Additional Boards
   Manager URLs*:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
   then install **esp32 by Espressif Systems** from the Boards Manager. Choose
   the version by sketch:
   - `CAM_Router.ino` needs a **2.x** release: it uses `ledcSetup()` and
     `ledcAttachPin()`, which were removed in 3.0.
   - Current releases of `esp32cam`, used by `OpenCV_Cam.ino`, ask for **3.x**.
3. Install the libraries:
   - `ESPAsyncWebServer` and `AsyncTCP` for `CAM_Router.ino` and `Robot_Arm_router.ino`
   - `ESP32Servo` for `Robot_Arm_router.ino`
   - [`esp32cam`](https://github.com/yoursunny/esp32cam) for `OpenCV_Cam.ino`
4. Put the sketch you want in a folder of the same name (for example
   `CAM_Router/CAM_Router.ino`). The Arduino IDE expects this, and it keeps the
   three programs from being compiled together.
5. Select the board: **AI Thinker ESP32-CAM** for `CAM_Router.ino` and
   `OpenCV_Cam.ino`, or your ESP32 development board for
   `Robot_Arm_router.ino`.
6. Set the Wi-Fi details, then upload. An ESP32-CAM must be put into flash mode
   as required by your USB-to-serial adapter.

## Usage

1. Open the **Serial Monitor** at `115200` baud and reset the board to read its
   IP address. The sketch waits until Wi-Fi connects. `CAM_Router.ino` logs
   continuously afterwards, so the address soon scrolls past.
2. **Rover or arm:** browse to `http://<device-ip>/` from a device on the same
   network. Each board has its own address.
3. **OpenCV camera:** request frames from `http://<device-ip>/cam-lo.jpg` (or
   `cam-mid.jpg` / `cam-hi.jpg`).

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Design](docs/DESIGN.md)

## Repository Layout

```
robotic-rover/
├── CAM_Router.ino          # Rover drive and camera streaming web controller
├── Robot_Arm_router.ino    # Four-servo arm controller with record and playback
├── OpenCV_Cam.ino          # JPEG still server for OpenCV
├── RoverUtils.h            # Optional helpers (not yet used by the sketches)
├── docs/
│   ├── REQUIREMENTS.md
│   └── DESIGN.md
├── .gitignore
├── LICENSE
└── README.md
```

---

Built by **S. Prajwall Narayana** · [Portfolio](https://sprajwallnarayana.vercel.app) · [GitHub](https://github.com/Developer1010x)
