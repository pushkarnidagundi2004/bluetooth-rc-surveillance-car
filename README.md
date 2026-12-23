# Bluetooth-Controlled RC Surveillance Car with Ultrasonic Scanning & Wi-Fi Jamming

Course project for **BECE304P – Analog Communication Systems** at **VIT Chennai** (April 2024), supervised by **Dr. Usha Kiran K**.

## Collaboration & Role
- Lead / Hardware & Funding: Pushkar Nidagundi (22BEC1231) — funded, built, and supplied all hardware components for the prototype
- Collaborators: Bhavani Shri (22BEC1047), Srushti Vadnere (22BEC1141), Saswat Mishra (22BEC1155), P Aashi Apuurvaa (22BEC1212), Harish Krishnan P (22BEC1361)
- Context: Group academic project; confirm teammate consent before making the repository public.

## Overview
An embedded RC surveillance platform combining three subsystems:
1. **Bluetooth Remote Control:** Wireless maneuvering via a mobile app sending single-character serial commands (`1`–`5`) to an Arduino UNO using `SoftwareSerial` (pins 7/8) and motor driver pins (2–5).
2. **Ultrasonic Radar Scanner:** A servo-mounted HC-SR04 ultrasonic sensor sweeping `15°–165°` and streaming `angle,distance.` packets over UART (`9600` baud) to a **Processing** polar radar GUI (`40 cm` range display).
3. **Wi-Fi Interference Module:** A relay-switched Wi-Fi module (block diagram and hardware notes list **ESP8266**; abstract and report text reference **ESP32**) powered by a 6× AA battery pack for controlled lab demonstration of 2.4 GHz interference concepts.

## System Schematic / Block Diagram
![System Block Diagram](docs/schematic/Schematic.png)

## Snapshots
| Hardware / Test View | Radar GUI Output |
| :--- | :--- |
| ![Complete Hardware](docs/assets/Complete%20Hardware.jpg) | ![Radar GUI - Clear](docs/assets/GUI%20of%20Radar%20when%20no%20obstacle%20is%20present.jpg) |
| ![Battery Power Supply](docs/assets/Battery%20Powered%20Supply.jpg) | 6× AA power rail (no radar scan) |
| ![12 cm Obstacle Setup](docs/assets/Obstacle%20is%20kept%20at%20around%2012%20cms.jpg) | ![Radar GUI - 12 cm](docs/assets/Radar%20when%20object%20is%20kept%20at%20about%2012cms.jpg) |
| ![5 cm Obstacle Setup](docs/assets/Obstacle%20is%20kept%20at%20about%205cms.jpg) | ![Radar GUI - 5 cm](docs/assets/Radar%20when%20object%20is%20kept%20about%20at%20about%205cms.jpg) |

> Note: In the 5 cm test capture (`Radar when object is kept about at about 5cms.jpg`), the Processing GUI footer reads `6 cm` at Angle `111°`.

## Legal & Safety Notice
- Intended strictly as an **academic communication-systems demonstration**. Operating active RF/Wi-Fi jamming equipment outside a shielded lab environment is illegal in most jurisdictions (including under India's Wireless Telegraphy/DoT rules). Do **not** deploy against live networks.

## Repository Contents
- `src/bluetooth_rc_car.ino` — Arduino sketch for Bluetooth motor control
- `src/ultrasonic_radar_arduino.ino` — Arduino sketch for servo + HC-SR04 sweep
- `src/radar_gui.pde` — Processing 4 sketch rendering the live polar radar GUI
- `docs/schematic/Schematic.png` — System block diagram / schematic
- `docs/assets/` — Hardware photographs, power-supply view, test setups, and radar GUI captures
- `docs/Bluetooth%20Controlled%20RC%20Surveillance%20Car%20Project%20Report.pdf` — Project report (personal Biodata pages removed)
- `LICENSE` — MIT License

## Technical Notes & Quick Start
- **Bluetooth Control (`src/bluetooth_rc_car.ino`):** Uses `SoftwareSerial(7, 8)` at `9600` baud; motor pins `2, 3` (left) and `4, 5` (right). *Note:* In the original sketch, `pinMode()` is not called for the motor pins, and `BT_input = mySerial.read()` reads a raw ASCII byte into a `String`—verify before flashing.
- **Ultrasonic Radar (`src/ultrasonic_radar_arduino.ino` + `src/radar_gui.pde`):** Attach ultrasonic `trigPin = 10`, `echoPin = 11`, servo on pin `12`. Update the COM port string (`"COM5"`) in `radar_gui.pde` to match your system before running in Processing.

## Skills & Stack
Embedded Systems Design · Arduino (C/C++) · Processing (Java) · Bluetooth & Wi-Fi · HC-SR04 Ultrasonic Sensor · Servo Control · UART Serial Interfacing[cite: 6, 7, 8, 9, 11, 12, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30, 32, 33]
