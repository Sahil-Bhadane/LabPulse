# LabPulse — Smart Laboratory Surveillance & Telemetry System

LabPulse is an IoT laboratory monitoring and surveillance system combining an **ESP32-CH340C** sensor/control node, an **ESP32-CAM (OV3660)** camera node, **Supabase** (PostgreSQL + Storage), and a responsive **Progressive Web App (PWA)** hosted on GitHub Pages.

---

## Features

* **Mobile-First 4-Page Navigation:** Bottom navigation bar with dedicated views for **Live**, **Sensors**, **Snapshots**, and **Settings**.
* **Dual Saffron Themes:** Switch between **Dark (Black + Saffron)** and **Light (White + Saffron)** themes.
* **Live Camera Stream & Shutter Capture:** View the live MJPEG feed (`:81/stream`) with fullscreen support and trigger snapshot uploads (`shutter` / `/upload`) to Supabase Storage.
* **Automated Cupboard Intrusion Snapshots:** IR sensor detection on the cupboard triggers a hardware pulse (`GPIO 13`) to the ESP32-CAM to capture and upload a snapshot automatically.
* **Real-Time Telemetry & Controls:** Tracks room occupancy, gas/smoke levels, hazard status, and PIR-driven lab lights status via `lab_sensors`, plus remote LED control (`test_led_on`) via `device_controls`.
* **Date-Grouped Snapshot Gallery:** Displays captured snapshots organized by date and labeled with capture time, with tap-to-preview inspection.
* **Alerts:** Highlights active cupboard/hazard alerts and supports browser notifications when enabled.

---

## System Architecture

```text
+-----------------------+       Wi-Fi / HTTPS       +-----------------------------+
|   ESP32-CH340C Node   | ------------------------> |          Supabase           |
|  - IR Cupboard Sensor |   POST /lab_sensors       |  - Table: lab_sensors       |
|  - MQ-2 Gas Sensor    |   GET/PATCH /device_...   |  - Table: device_controls   |
|  - PIR Motion Sensor  |                           |  - Bucket: snapshots        |
|  - Relays / Buzzer    |                           +--------------+--------------+
|  - GPIO 13 Trigger    |                                          |
+-----------+-----------+                                          | Realtime & Storage
            | GPIO 13 Pulse                                          v
            v                                       +-----------------------------+
+-----------------------+       Wi-Fi / HTTPS       |      LabPulse Web App       |
|   ESP32-CAM (OV3660)  | ------------------------> |  - index.html               |
|  - :81/stream (MJPEG) |   Upload JPEG to bucket   |  - manifest.json & icon.png |
|  - /upload Snapshot   |                           |  - GitHub Pages / PWA       |
+-----------------------+                           +-----------------------------+
