# Requirements

These requirements were written from the existing code. They record what the
sketches do, not an original specification.

## Purpose

Drive a small camera-equipped rover and move its robotic arm over Wi-Fi, and
provide JPEG frames for computer-vision work on a host computer.

## Users

- **Operator:** drives the rover and moves the arm from a browser.
- **Developer:** flashes the boards, or fetches frames and sends commands from
  their own programs.

## Functional requirements

| ID | The system shall | Where in the code |
|----|------------------|-------------------|
| F1 | Join a configured Wi-Fi network and report its IP address on serial | `setup()` in each sketch |
| F2 | Serve a rover control page at `/` | `CAM_Router.ino`: `htmlHomePage`, `handleRoot()` |
| F3 | Drive forward, backward, left, right and stop | `CAM_Router.ino`: `moveCar()`, `rotateMotor()` |
| F4 | Set motor speed and light brightness | `CAM_Router.ino`: `onCarInputWebSocketEvent()` |
| F5 | Accept drive commands over HTTP (`/control`) | `CAM_Router.ino`: `setup()` |
| F6 | Stop the motors and turn off the light when a control client disconnects | `CAM_Router.ino`: `onCarInputWebSocketEvent()` |
| F7 | Send live camera frames to the latest `/Camera` client | `CAM_Router.ino`: `sendCameraPicture()` |
| F8 | Move each of four arm joints from a slider page | `Robot_Arm_router.ino`: `writeServoValues()` |
| F9 | Record arm moves and replay them with their delays until stopped | `Robot_Arm_router.ino`: `writeServoValues()`, `playRecordedRobotArmSteps()` |
| F10 | Serve JPEG stills at `/cam-lo.jpg`, `/cam-mid.jpg` and `/cam-hi.jpg` | `OpenCV_Cam.ino`: `serveJpg()` and handlers |

## Non-functional requirements

There are no automated tests and no measured targets. Each check below is
manual and has not been run as part of writing this document.

| ID | Quality | Requirement | How to check |
|----|---------|-------------|--------------|
| N1 | Usability | Control needs only a browser; rover driving needs a touch screen | Open each page on a phone and use every control |
| N2 | Safety | Motors stop when the control connection closes | Close the page while driving, with the wheels off the ground |
| N3 | Responsiveness | Video is usable for driving (no numeric target) | Read the frame timings that `CAM_Router.ino` prints on serial |
| N4 | Resilience | Pages reconnect their WebSockets two seconds after closure | Reset the board with a page open |
| N5 | Security | None provided: use only on a trusted network | Review the sketches: no authentication or TLS |

## Environment and hardware

- Arduino IDE with the ESP32 Arduino core; see the version note in the
  [README](../README.md#build-and-upload-arduino-ide).
- Libraries: `ESPAsyncWebServer`, `AsyncTCP`, `ESP32Servo`, `esp32cam`.
- Boards: AI-Thinker ESP32-CAM (rover or camera server), ESP32 development
  board (arm).
- H-bridge motor driver, two DC gear motors, four hobby servos, a Wi-Fi network.

## Out of scope

- Object detection and other image processing (the paper's title mentions
  detection; no such code is in this repository).
- Autonomous driving.
- Access-point mode, access from outside the local network, user accounts and
  encryption.
- Keeping recorded arm moves across a restart.
