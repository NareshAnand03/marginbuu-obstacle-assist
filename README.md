# MarginBuu: A Smartphone-Assisted Wearable Prototype for Supplementary Obstacle Awareness

## Project Overview

MarginBuu is a low-cost, shoulder-mounted wearable assistive prototype designed to provide supplementary obstacle awareness for people with visual impairments.

The system uses three ultrasonic sensors to detect nearby obstacles, an ESP32 controller to process distance measurements, a vibration motor for haptic feedback, an ESP32-CAM for image capture, and an Android smartphone for voice guidance.

## Problem Statement

People with visual impairments may face difficulties identifying nearby obstacles while moving through unfamiliar environments.

This project proposes a wearable electronic system that provides additional obstacle information through vibration alerts and spoken guidance.

## Project Objectives

1. Detect obstacles in left, front, and right directions.
2. Provide vibration alerts based on obstacle proximity.
3. Deliver spoken guidance through an Android smartphone.
4. Capture images using an ESP32-CAM module.
5. Develop an affordable and modular assistive prototype.

## Hardware Requirements

- ESP32 DevKit
- Three HC-SR04 Ultrasonic Sensors
- ESP32-CAM (AI Thinker)
- Vibration Motor
- Transistor or MOSFET Driver
- Optional Servo Interface
- Android Smartphone
- Power Supply
- Connecting Wires

## Software Requirements

- Arduino IDE
- ESP32 Board Package
- Arduino ESP32 Wi-Fi Library
- WebServer Library
- ESP32 Camera Driver
- Android Studio
- Kotlin
- Android TextToSpeech API

## Repository Files

| File | Description |
| :--- | :--- |
| [`sensor_controller.ino`](sensor_controller.ino) | ESP32 DevKit firmware reading left/front/right ultrasonic sensors, driving vibration/servo feedback, and serving status |
| [`esp32_cam.ino`](esp32_cam.ino) | ESP32-CAM (AI Thinker) firmware providing JPEG snapshot capture over HTTP |
| [`MainActivity.kt`](MainActivity.kt) | Android Kotlin activity polling sensor status, speaking guidance via TextToSpeech, and checking camera snapshots |
| [`AndroidManifest.xml`](AndroidManifest.xml) | Android application manifest declaring permissions and components |
| [`build.gradle.kts`](build.gradle.kts) | Gradle build configuration for the Android project |
| [`gradle.properties`](gradle.properties) | Gradle JVM and AndroidX build properties |
| [`settings.gradle.kts`](settings.gradle.kts) | Gradle repository and module settings (`MarginBuu`) |
| [`project_config.example.json`](project_config.example.json) | Example configuration settings for the prototype |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Detailed hardware and software system architecture documentation |
| [`WIRING.md`](WIRING.md) | Pinout and hardware wiring guide for sensors, actuators, and ESP32 boards |
| [`SETUP.md`](SETUP.md) | Environment setup instructions for firmware and Android app |
| [`TEST_PLAN.md`](TEST_PLAN.md) | Staged testing and validation procedures |
| [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) | Demonstration flow and walkthrough notes |
| [`ROADMAP.md`](ROADMAP.md) | Planned enhancements and future development milestones |
| [`SAFETY_AND_LIMITATIONS.md`](SAFETY_AND_LIMITATIONS.md) | Prototype safety guidelines, operational limits, and disclaimers |
| [`PROJECT_REPORT.md`](PROJECT_REPORT.md) | Technical project report and system summary |
| [`MarginBuu_IEEE_Format_Paper.docx`](MarginBuu_IEEE_Format_Paper.docx) | Project paper formatted in IEEE style |
| [`GITHUB_DESCRIPTION.txt`](GITHUB_DESCRIPTION.txt) | Repository summary text |
| [`marginbuu-block-diagram.png`](marginbuu-block-diagram.png) | System block diagram showing ultrasonic sensing, ESP32 processing, ESP32-CAM, vibration alert, and Android guidance |

## System Architecture

The system consists of two embedded boards and an Android smartphone.
![System Block Diagram](marginbuu-block-diagram.png)

### 1. Obstacle Detection

Three ultrasonic sensors measure distances in the left, front, and right directions.

### 2. ESP32 Processing

The ESP32 DevKit processes sensor readings and generates proximity status information.

### 3. Vibration Feedback

A vibration motor provides physical alerts through a suitable driver circuit.

### 4. Camera Module

The ESP32-CAM captures JPEG images and provides them through an HTTP endpoint.

### 5. Android Application

The smartphone receives sensor information through Wi-Fi and converts status messages into spoken guidance.

## Working Principle

1. Ultrasonic sensors continuously measure nearby obstacle distances.
2. ESP32 processes the measurements and determines the proximity state.
3. The vibration motor provides alerts according to the detected obstacle.
4. Sensor information is transmitted through a local Wi-Fi network.
5. The Android application uses TextToSpeech to announce guidance.
6. ESP32-CAM provides JPEG snapshots for future image-processing development.

## Example Obstacle Detection States

| State   | Function                                                |
| ------- | ------------------------------------------------------- |
| UNKNOWN | Sensor status unavailable                               |
| STOP    | Urgent obstacle warning                                 |
| CAUTION | Direction and approximate distance guidance             |
| CLEAR   | No nearby obstacle detected within the configured range |

Example prototype thresholds:

- Warning threshold: 120 cm
- Critical threshold: 55 cm

These are adjustable prototype values, not clinically validated safety thresholds.

## Communication Architecture

- ESP32 DevKit communicates sensor status using Wi-Fi and HTTP.
- ESP32-CAM provides image capture through an HTTP endpoint.
- Android application requests sensor data in JSON format.
- Android TextToSpeech provides spoken guidance.

## Applications

- Assistive technology
- Wearable obstacle awareness
- Indoor mobility assistance
- Smart accessibility systems
- Educational robotics and embedded systems projects

## Advantages

- Low-cost prototype design
- Three-direction obstacle detection
- Vibration-based alerts
- Smartphone voice guidance
- Wireless communication
- Modular hardware architecture

## Limitations and Safety

- Ultrasonic sensors may not reliably detect soft, narrow, angled, or transparent objects.
- The system does not reliably detect downward steps, holes, or drop-offs.
- Camera-based object recognition and OCR are future extensions.
- The prototype is not certified and must not replace a white cane, guide dog, or established mobility techniques.

## Future Enhancements

- AI-based object detection
- Optical Character Recognition (OCR)
- Currency recognition
- Colour and shape classification
- Battery monitoring
- Secure device pairing
- Improved sensor filtering
- Supervised usability testing

## Project Status

This repository documents the proposed architecture, hardware interfaces, firmware workflow, and validation plan. Physical-hardware measurements and user-study results have not yet been supplied.

## Author

**Naresh Anand D**

Department of Electrical and Electronics Engineering

---

**Project Name:** MarginBuu
**Category:** Assistive Technology / Embedded Systems
