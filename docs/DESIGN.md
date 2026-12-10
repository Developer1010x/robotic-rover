# Design

## Flow

```mermaid
flowchart LR
    B[Browser] <-->|HTTP page, /CarInput, /Camera| R["ESP32-CAM<br>CAM_Router.ino"]
    B <-->|HTTP page, /RobotArmInput| A["ESP32<br>Robot_Arm_router.ino"]
    S[Script] -->|GET /control| R
    H[Host vision program] -->|GET /cam-*.jpg| C["ESP32-CAM<br>OpenCV_Cam.ino"]
    R --> M[H-bridge and motors]
    R --> L[Light]
    A --> V[Four servos]
```

`CAM_Router.ino` and `OpenCV_Cam.ino` both target the ESP32-CAM, so one board
runs only one of them at a time.

## Sketch responsibilities

| File | Responsibility |
|------|----------------|
| `CAM_Router.ino` | Rover page, drive and light control, camera streaming |
| `Robot_Arm_router.ino` | Arm page, servo control, record and playback |
| `OpenCV_Cam.ino` | On-request JPEG stills |
| `RoverUtils.h` | Optional clamping, parsing and Wi-Fi helpers; not included by any sketch |

## Pins

| Function | GPIO | Sketch |
|----------|------|--------|
| Motor enable, both motors (PWM) | 12 | `CAM_Router.ino` |
| Right motor IN1 / IN2 | 13 / 15 | `CAM_Router.ino` |
| Left motor IN3 / IN4 | 14 / 2 | `CAM_Router.ino` |
| Light (PWM) | 4 | `CAM_Router.ino` |
| Camera | AI-Thinker map | `CAM_Router.ino`, `OpenCV_Cam.ino` |
| Base / Shoulder / Elbow / Gripper | 27 / 26 / 25 / 33 | `Robot_Arm_router.ino` |

## Main decisions and trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Separate sketches for rover and arm | Each program stays small; the arm does not compete for ESP32-CAM pins | Two boards, two addresses, two pages |
| Pages embedded in the firmware | No file system or app needed | Changing a page means reflashing |
| Text `key,value` messages over WebSockets | Easy to send and debug | No validation or acknowledgement |
| One PWM channel for both motor enables | Uses one pin | No independent motor speeds or gentle turns; turns are on the spot |
| One JPEG per WebSocket message, one viewer | Simple streaming with limited memory | A new viewer takes the stream from the previous one |
| Blocking `delay()` during arm playback | Simple timing | Turning Play off cannot interrupt a recorded delay already in progress |
| Station mode with no authentication | Quick to set up | Anyone on the network has full control |
