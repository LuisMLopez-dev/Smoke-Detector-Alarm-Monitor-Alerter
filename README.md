# The Safer Signal
## Overview
Smoke detectors rely primarily on adubile alerts, which can ineffective for individuals who are deaf, hard of hearing, or have hearing loss. The goal of this project is to develop a solution to this problem with an affordable, no installation-required alert system that detects smoke alarm patterns and wirelessly communicates to multiple receiver alarm units. This is for all age ranges, and the key areas are accesiblity, affordability, and portability.

## Documentation
- [Project Brochure](Documentation/Safer-Signal-Brochure.pdf) — product overview and problem statement
- [Project Proposal](Documentation/Safer-Signal-Project-Proposal.pdf) — full design: schematics, PCB layout, enclosure, and system architecture

<img width="1681" height="582" alt="Software Design Flow Chart drawio" src="https://github.com/user-attachments/assets/63d1e4c3-ee70-416b-8941-23ebd848d977" />

<img width="552" height="742" alt="High-Level Block Diagram drawio" src="https://github.com/user-attachments/assets/99721705-4783-43f2-aa3b-66d4e62e6986" />

## Main Components
1. Listener Unit
2. Placeable Alarm Unit
3. Wearable Alarm Unit
4. Smartphone Application

### Listener Unit
- Digital signal processing on an audio input signal
- Detects the Temporal-3 (T3) alarm pattern which is three beeps, each 0.5 s, and then a pause that is 1.5 s
- Uses ADC sampling, DSP, a FSM, and timing-based state transitions for pattern recognition

Transmits alert status via:
1. ESP-NOW which is device-to-device communication
2. Bluetooth Low Energy, or BLE, for smartphone connectivity

### Placeable Alarm Unit
- Receives ESP-NOW messages/data from the listener unit
- Activates high-brightness LEDs that are strobe lights for clear visual alerts
- Designed for placement in important locations such as the bedroom, living room, etc.

### Wearable Alarm Unit
- Receives ESP-NOW messages/data from the listener unit
- Activates a vibration motor to alert the user through pulsed vibrations
- Designed to provide immediate personal alerts

<img width="802" height="932" alt="Low-Level Block Diagram drawio" src="https://github.com/user-attachments/assets/30d86488-9341-477a-8221-63076717d7ec" />

### Smartphone Application
- Connects to the listener unit via BLE
- Receives alarm notifications in real time
- Utilizes vibration and high-priority notifications to alert the user

## Subsystem Testing
The folder named Subsystem Testing contains the files for the individual subsystems of the listener unit and alarm units broken down into their core tasks. This allows us to test each subsystem to ensure that it works as intended and makes it easier for us to make any changes if needed.

## Tech Stack
ESP32-S3-Devkit-Lipo by Olimex (Arduino IDE), ESP-NOW, BLE (NimBLE-Arduino), C/C++, Autodesk Fusion (schematics/PCB/enclosures), Android Studio (Android app, iOS app is a potential future development)
