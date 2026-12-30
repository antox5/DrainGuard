# DrainGuard
**DrainGuard** is a real-time IoT drainage monitoring system designed to detect rising water levels early and help prevent urban waterlogging and overflow. It pairs an **ESP32 + HC-SR04** ultrasonic sensor node with **Firebase Realtime Database** and a live **Flutter** dashboard.
📺 **Demo Video:** [Watch on YouTube](https://www.youtube.com/shorts/8GWLYOcHN3Y)
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/7eda5057-a990-4a00-8121-c742cd4190f6" />
<img width="960" height="693" alt="image" src="https://github.com/user-attachments/assets/7d931af3-0d7d-4e46-9cb2-42712b3b9f9f" />
<img width="863" height="1152" alt="image" src="https://github.com/user-attachments/assets/ab5fb549-89de-4986-89cc-f2cb4ac33a65" />


## Features
- **Live Water-Level Monitoring:** Continuous ultrasonic distance sensing with real-time percentage calculation (`0%–100%`) calibrated to container/drain dimensions (`EMPTY_DIST_CM` / `FULL_DIST_CM`).
- **Real-Time Status & Alerts:** Automatic level classification (**Normal / Warning / Critical**) with visual and audio alerts when thresholds are crossed.
- **History Visualization:** Interactive line chart tracking water-level trends over time.
- **Offline Detection:** Flags stale/disconnected hardware status automatically.
- **Noise-Resistant Readings:** Median filtering and jump-guard logic to reduce erratic ultrasonic echo spikes inside narrow containers.

## Hardware Setup
- **Microcontroller:** ESP32 (Wi-Fi enabled)
- **Sensor:** HC-SR04 Ultrasonic Distance Sensor
- **Mounting:** Positioned flat (**0° perpendicular to the water surface**) with a vented standoff gap to minimize acoustic multi-path bounce inside the jar/drain opening.

## Tech Stack
- **Embedded Firmware:** C++ (`WiFi.h`, `WiFiClientSecure.h`, `HTTPClient.h`)
- **Backend:** Firebase Realtime Database
- **Mobile / Web App:** Flutter & Dart (`firebase_core`, `firebase_database`, Material 3)

## Quick Calibration
1. Mount the sensor securely in its final flat (`0°`) position over the empty container.
2. Open the Serial Monitor at `115200` baud.
3. Send `e` to calibrate and save the empty baseline (`EMPTY_DIST_CM`).
Real-time IoT drainage water-level monitoring system using ESP32, HC-SR04 ultrasonic sensor, Firebase Realtime Database, and a Flutter dashboard with live alerts and history.

