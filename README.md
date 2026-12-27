# DrainGuard
**DrainGuard** is a real-time IoT drainage monitoring system designed to detect rising water levels early and help prevent urban waterlogging and overflow. It pairs an **ESP32 + HC-SR04** ultrasonic sensor node with **Firebase Realtime Database** and a live **Flutter** dashboard.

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

