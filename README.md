# TiltDrive — Gesture-Controlled Car

**Control a four-wheel robotic car by tilting your hand.**

## The story
Imagine someone who wants to move a small robot across a room to fetch or check something. The usual answer is a joystick or a phone screen, and both assume quick, precise fingers. For a person with a weak grip or unsteady hands, that assumption can shut them out before they start.

We asked: **what if the control was the movement of the hand itself?**

TiltDrive is our first step. A sensor on the hand reads its tilt, and a four-wheel car follows: tilt forward to move, tilt sideways to turn, come level to stop. It is a prototype and has not yet been tested with users who have motor impairments. It still needs a button held down, which is one of the first things we want to change.

## Where it could help
- **Assistive mobility:** an alternative input where fine thumb control is hard
- **Hazardous spaces:** driving a robot from a safer distance, within sight and radio range
- **Learning robotics:** a low-cost platform for sensors, wireless links and motor control

## The Project
TiltDrive is a wearable gesture-control prototype built around an MPU6050 motion sensor, microcontrollers, wireless communication, and a motor-driven car. The repository contains two working implementations:

- **ESP32 + ESP-NOW** — the primary implementation. It uses the ESP32's built-in wireless capability and includes ultrasonic obstacle detection.
- **Arduino Nano + NRF24L01** — the earlier alternative implementation, retained in the repository for reference. It does not include the ESP32 version's ultrasonic obstacle-detection feature.

The ESP-NOW implementation was selected after the external NRF24L01 modules proved unreliable in our setup. Both implementations are retained so the design evolution and alternatives are visible.

> **Project status:** This is a working prototype, not a validated assistive device. It has not been tested with users with motor impairments. The ESP-NOW version currently requires the glove button to be held while driving and does not yet implement an automatic communication-loss stop.

## Project at a glance

| | ESP-NOW version | NRF24L01 version |
|---|---|---|
| Transmitter | ESP32 glove | Arduino Nano glove |
| Receiver | ESP32 car | Arduino Nano car |
| Wireless link | ESP-NOW | NRF24L01 radio modules |
| Motion input | MPU6050 | MPU6050 |
| Motor driver | L298N | L298N |
| Obstacle detection | HC-SR04 ultrasonic sensor | Not implemented |
| Repository status | Primary implementation | Earlier alternative implementation |

## Demo

### Hardware

| Front view | Side view |
|---|---|
| ![Front view of the car](Photos%20and%20Videos/car-front.jpeg) | ![Side view of the car](Photos%20and%20Videos/car-side.jpeg) |

**Video demonstration:** [Watch the glove-controlled car demo on YouTube](https://youtu.be/m_DAfd1HGZ)

Additional recorded clips are available in [`Photos and Videos/`](Photos%20and%20Videos/).

## How it works — ESP-NOW implementation

```mermaid
flowchart LR
    A[MPU6050 on glove] --> B[ESP32 transmitter]
    B -- ESP-NOW --> C[ESP32 receiver on car]
    D[HC-SR04 ultrasonic sensor] --> C
    C --> E[L298N motor driver]
    E --> F[Four DC motors]
```

### 1. Gesture input

The MPU6050 is connected to the glove-side ESP32 over I²C. While the push button is held, the transmitter reads the accelerometer values and converts the X, Y, and Z readings into three unsigned 8-bit values.

The current sketch samples and sends data in a loop with a 20 ms delay. The button uses `INPUT_PULLUP`, so a pressed button reads `LOW`.

### 2. Wireless transmission

The glove sends the three-byte sensor packet to the car using ESP-NOW. Both ESP32 boards are configured for Wi-Fi channel 1. The transmitter sketch contains the receiver's MAC address in `receiverMac`; this must match the station MAC address of the car-side ESP32.

### 3. Motion mapping

The car-side sketch uses the received X and Y values to calculate throttle and steering. It applies dead zones, scales steering, mixes the values for differential drive, and smooths motor-speed changes before sending output to the L298N.

| Processing step | Current implementation |
|---|---|
| Neutral reference | Received byte value is offset by 127 |
| Throttle dead zone | Absolute value below 25 is set to zero |
| Steering dead zone | Absolute value below 35 is set to zero |
| Steering scale | Steering is multiplied by 0.6 |
| Differential mixing | Right = throttle + steering; left = throttle − steering |
| Smoothing | 75% previous value + 25% target value |
| Motor output | Values are constrained to the −255 to 255 range |

The sketch also applies a minimum non-zero motor command of 40 to help the motors start moving.

### 4. Obstacle detection

The car uses an HC-SR04 ultrasonic sensor. When a sensor reading is available and an obstacle is detected closer than 25 cm while the requested throttle is forward, the receiver commands both motor sides to stop. Reverse movement is not blocked by this check.

**Implementation note:** In the current sketch, the ultrasonic measurement is performed inside the ESP-NOW receive callback. The check therefore runs when a packet is received, rather than as a separate continuous sensor-monitoring task.

## Hardware and wiring

The repository's [`hardware/`](hardware/) directory contains the component lists, wiring notes, and NRF24L01 circuit diagrams.

### ESP-NOW build

**Glove / transmitter**
- ESP32 development board
- MPU6050 accelerometer/gyroscope module
- Push button
- Battery supply

**Car / receiver**
- ESP32 development board
- L298N motor driver
- Four DC gear motors
- HC-SR04 ultrasonic sensor
- Battery supply

See:
- [`hardware/GloveSTructure_Final_ESP32.txt`](hardware/GloveSTructure_Final_ESP32.txt)
- [`hardware/CarStructureFinal_ESP32.txt`](hardware/CarStructureFinal_ESP32.txt)

### NRF24L01 build

The earlier Arduino Nano + NRF24L01 wiring notes and circuit diagrams are in:
- [`hardware/Glove_StructureNRF.txt`](hardware/Glove_StructureNRF.txt)
- [`hardware/Car_StructureNRF.txt`](hardware/Car_StructureNRF.txt)
- [`hardware/Glove_circuit_diagramNRF.png`](hardware/Glove_circuit_diagramNRF.png)
- [`hardware/Car_circuit_diagramNRF.png`](hardware/Car_circuit_diagramNRF.png)

## Getting started

### Requirements for the ESP-NOW version

- Arduino IDE
- ESP32 board support package compatible with the ESP-NOW callback API used in the sketches (the current transmitter callback uses the ESP32 Arduino core 3.x API)
- MPU6050 Arduino library that provides the `MPU6050.h` header and `getMotion6()` / `initialize()` methods
- Two ESP32 development boards

### Upload steps

1. Open `src/receiver/esp_working_code.ino` in Arduino IDE.
2. Select the correct ESP32 board and port, then upload the receiver sketch to the car-side ESP32.
3. Obtain the car-side ESP32 **station MAC address**. You can temporarily add `Serial.println(WiFi.macAddress());` after `WiFi.mode(WIFI_STA);` in the receiver's `setup()`, upload, and read the address in Serial Monitor at 115200 baud.
4. Copy that address into the `receiverMac` byte array in `src/transmitter/esp_working_code.ino`. Enter the six MAC bytes in hexadecimal, separated by commas, for example `0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF`.
5. Open `src/transmitter/esp_working_code.ino`, select the transmitter ESP32 board and port, and upload it.
6. With the car's wheels safely raised, power both boards, hold the glove button, and check the movement directions before placing the car on the floor.

### Upload steps for the NRF24L01 version

The earlier transmitter and receiver sketches are both named `CodeWithNRF.ino` and are stored separately:

- Transmitter: `src/transmitter/CodeWithNRF.ino`
- Receiver: `src/receiver/CodeWithNRF.ino`

Upload each sketch to its corresponding Arduino Nano, with the NRF24L01 modules wired according to the notes and diagrams in `hardware/`. Check the radio address and pin definitions in both sketches against your physical wiring before powering the setup.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── Basic Architecture.txt
├── hardware/
│   ├── CarStructureFinal_ESP32.txt
│   ├── GloveSTructure_Final_ESP32.txt
│   ├── Car_StructureNRF.txt
│   ├── Glove_StructureNRF.txt
│   ├── Car_circuit_diagramNRF.png
│   └── Glove_circuit_diagramNRF.png
├── src/
│   ├── receiver/
│   │   ├── esp_working_code.ino
│   │   └── CodeWithNRF.ino
│   └── transmitter/
│       ├── esp_working_code.ino
│       └── CodeWithNRF.ino
└── Photos and Videos/
    ├── car-front.jpeg
    ├── car-side.jpeg
    └── Video1.mp4 – Video5.mp4
```

## Development notes and limitations

- The ESP-NOW link is currently unencrypted, and the receiver sketch does not validate the sender or incoming packet length.
- The receiver does not implement a communication-loss timeout. If packets stop arriving, the last motor command may remain active. This is a safety limitation; test with the wheels raised and keep a way to disconnect motor power readily available.
- Obstacle detection currently checks only the forward direction and only when a packet is received.
- Wireless range, end-to-end latency, and obstacle-detection performance have not been formally measured.
- The ESP32 transmitter's button pin in code and the glove wiring note currently disagree; verify the physical build before reproducing it.
- The NRF24L01 version is retained as an earlier working implementation; the project moved to ESP-NOW after reliability problems with the external NRF modules in our setup.

## Future improvements

- Add a reliable motor-stop failsafe when communication is interrupted.
- Move ultrasonic sensing out of the wireless receive callback and monitor it independently.
- Validate packet size and sender identity; consider ESP-NOW encryption.
- Measure communication range, latency, and obstacle-detection behavior under repeatable conditions.
- Add adjustable gesture calibration and sensitivity settings.
- Evaluate alternative hands-free or lower-effort activation methods with appropriate user feedback.
- Improve battery and connection-status feedback.

## Team

Akshita Gupta, Akansha Nagar, Palash Mittal, Kshitika Barnwal, and Deepanshi Goswami.

## Credits and license

Released under the [MIT License](LICENSE). Credit: Ujwal Nandanwar.
