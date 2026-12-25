# Gesture-Controlled-Car

# TiltDrive: a wearable tilt controller for mobile robots

**Tilt your hand, drive the robot.** No joystick, no phone app, no router.

![Driving the car by tilting a hand](docs/media/demo.gif)

## The story
Imagine someone who wants to move a small robot across a room to fetch or check something. The usual answer is a joystick or a phone screen, and both assume quick, precise fingers. For a person with a weak grip or unsteady hands, that assumption can shut them out before they start.

We asked: **what if the control was the movement of the hand itself?**

TiltDrive is our first step. A sensor on the hand reads its tilt, and a four-wheel car follows: tilt forward to move, tilt sideways to turn, come level to stop. It is a prototype and has not yet been tested with users who have motor impairments. It still needs a button held down, which is one of the first things we want to change.

## Where it could help
- **Assistive mobility:** an alternative input where fine thumb control is hard
- **Hazardous spaces:** driving a robot from a safer distance, within sight and radio range
- **Learning robotics:** a low-cost platform for sensors, wireless links and motor control

## See it
| Front | Side |
|---|---|
| ![Front view](Photos%20and%20Videos/car-front.jpeg) | ![Side view](Photos%20and%20Videos/car-side.jpeg) |

Watch the glove control video: https://youtu.be/m_DAfd1HGZ

## How it works
```mermaid
flowchart LR
  A[MPU6050 tilt sensor] --> B[ESP32 glove]
  B -- ESP-NOW --> C[ESP32 car]
  S[HC-SR04 ultrasonic] --> C
  C --> D[L298N driver] --> E[4 DC motors]
```

### 1. Reading the hand
While the button is pressed, the glove reads the accelerometer about every 20 ms. Readings are limited to ±1 g and scaled to one byte per axis (0 to 254, level is 127), so each packet is only 3 bytes.

### 2. Sending it
ESP-NOW sends packets directly from one ESP32 to the other on Wi-Fi channel 1, addressed to the car's MAC.

### 3. Turning tilt into motion
| Stage | What the car does | Why |
|---|---|---|
| Dead zone | Ignores small values (25 for throttle, 35 for steering) | A hand is never perfectly still |
| Steering scale | Uses 60% of the steering value | Gentler turns |
| Differential mix | Right = throttle + steering, left = throttle − steering | Turns without a steering servo |
| Reverse correction | Flips steering when reversing | Keeps turning intuitive |
| Smoothing | Blends 75% old speed with 25% new | Softer starts and changes |
| Minimum speed | Lifts small non-zero speeds to 40 of 255 | Helps the motors overcome friction |

### 4. Watching for obstacles
When a packet arrives, the car checks the ultrasonic sensor. If something is closer than 25 cm and the command is forward, the motors stop. Reverse stays available.

## Why these choices
- **ESP-NOW:** built into the ESP32, with no router or pairing screen.
- **Accelerometer tilt:** simple to compute, since gravity gives the angle reference.
- **Differential drive:** fewer mechanical parts than a steering linkage.

## Hardware
| Glove | Car |
|---|---|
| ESP32 | ESP32 |
| MPU6050 | L298N motor driver |
| Push button | 4 DC motors and wheels |
| 9 V battery | HC-SR04 and battery pack |

Full pin tables details are given in detail in the repo under the folder Hardware.

## Quick start
1. Install the Arduino IDE, the **esp32** board package (3.3 or newer) and the **MPU6050** library by Electronic Cats.
2. Wire both boards.
3. Flash `firmware/esp32_car`, then note the car's MAC address from the upload log.
4. Put that MAC into `receiverMac` in `firmware/esp32_glove` and flash it.
5. With the wheels off the ground, hold the button, tilt and check the directions.

## Repository layout 
```
├── Photos and Videos/   demo clips (Video1.mp4–Video5.mp4) and car photos
├── hardware/            car/glove structure notes and circuit diagrams
├── src/
│   ├── receiver/          ESP32 car code + earlier NRF24 sketch (CodeWithNRF.ino)
│   └── transmitter/       ESP32 glove code + earlier NRF24 sketch (CodeWithNRF.ino)
├── Abstract.pdf
├── Basic Architecture.txt
├── LICENSE
└── README.md
```

## Our journey
We also built an Arduino Nano + NRF24L01 version, with no obstacle sensor. The ESP32 version uses the radio already on the board, which removes the external modules.

## Known limitations
- The ESP32 car has no signal timeout. If packets stop (button released or link lost), it holds its last command, so level your hand before letting go.
- The obstacle check runs only while packets arrive, and only faces forward.
- The link is unencrypted and the car does not check who is sending.
- Response time and range have not been measured.

## Future scope
**Next: safety**
- Stop automatically when the signal is lost
- Check for obstacles continuously, including behind
- Pair glove and car, with encryption

**Then: accessibility**
- Test with users and therapists, and design around their feedback
- Replace the held button with an easier safety switch
- Per-user calibration for limited or uneven range of motion
- Tremor filtering and adjustable sensitivity
- A light, comfortable wearable enclosure

**Later: capability**
- Head or foot mounting for people who cannot use their hands
- Battery and link status feedback by vibration
- A camera for remote viewing
- Adapting the controller to other devices, starting in a supervised test setup

## Team
Akshita Gupta, Akansha Nagar, Palash Mittal, Kshitika Barnwal , Deepanshi  Goswami 

## Credits and license
MIT, see [LICENSE](LICENSE). Credit to Ujwal Nandanwar.


