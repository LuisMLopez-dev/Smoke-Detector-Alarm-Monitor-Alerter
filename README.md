# The Safer Signal
## Overview
Smoke detectors rely primarily on audible alerts, which can be ineffective for individuals who are deaf, hard of hearing, or have hearing loss. The goal of this project is to develop a solution to this problem with an affordable, no installation-required alert system that detects smoke alarm patterns and wirelessly communicates to multiple receiver alarm units. This is for all age ranges, and the key areas are accessibility, affordability, and portability.

## Documentation
- [Project Brochure](Documentation/Safer-Signal-Brochure.pdf) — product overview and problem statement
- [Project Proposal](Documentation/Safer-Signal-Project-Proposal.pdf) — full design: schematics, PCB layout, enclosure, and system architecture

### Firmware Flowchart

<img width="1682" height="582" alt="Software Design Flow Chart drawio" src="https://github.com/user-attachments/assets/391a4dea-a577-4d1a-ab9e-578863c5c411" />

## Main Components
1. Listener Unit
2. Placeable Alarm Unit
3. Wearable Alarm Unit
4. Smartphone Application

### Listener Unit
- Digital signal processing on an audio input signal
- Detects the Temporal-3 (T3) alarm pattern which is three beeps, each 0.5 s, and then a pause that is 1.5 s
- Uses ADC sampling, DSP, a finite state machine (FSM), and timing-based state transitions for pattern recognition

Transmits alert status via:
1. ESP-NOW which is device-to-device communication
2. Bluetooth Low Energy, or BLE, for smartphone connectivity

### Placeable Alarm Unit
- Receives ESP-NOW messages/data from the listener unit
- Activates high-brightness LEDs configured as strobe lights for clear visual alerts
- Designed for placement in important locations such as the bedroom, living room, etc.

### Wearable Alarm Unit
- Receives ESP-NOW messages/data from the listener unit
- Activates a vibration motor to alert the user through pulsed vibrations
- Designed to provide immediate personal alerts

### Smartphone Application
- Connects to the listener unit via BLE
- Receives alarm notifications in real time
- Utilizes vibration and high-priority notifications to alert the user

### System Architecture
<img width="802" height="932" alt="Low-Level Block Diagram drawio" src="https://github.com/user-attachments/assets/30d86488-9341-477a-8221-63076717d7ec" />

## Final Working Prototype Videos
Below are videos of the prototype working both in and outside of the enclosures, both with and without a USB-C connection showcasing the portability and battery backup system

https://github.com/user-attachments/assets/44bc85f1-88d8-4c58-a7e4-bba835d376fc

https://github.com/user-attachments/assets/2a3f839e-b913-4ef3-980d-7ebacf430364

https://github.com/user-attachments/assets/ec2205c7-1d85-469f-96db-1b30861113c6

https://github.com/user-attachments/assets/ef77006e-0ff9-4290-b11e-d4517bb13057

## Tech Stack
ESP32-S3-DevKit-LiPo by Olimex (Arduino IDE), ESP-NOW, BLE (NimBLE-Arduino), C/C++, Autodesk Fusion (schematics/PCB/enclosures), Android Studio (Android app, iOS app is a potential future development)

## Subsystem Testing
The folder named Subsystem Testing contains the files for the individual subsystems of the listener unit and alarm units broken down into their core tasks. This allows us to test each subsystem to ensure that it works as intended and makes it easier for us to make any changes if needed. Please read the README in that folder for more specific information about the testing, and all testing photos are located in the proposal, which can be accessed above with the link or through the Documentation folder.
