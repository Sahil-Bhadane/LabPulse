# 🔬 LabPulse – IoT-Based Laboratory Monitoring & Surveillance System

**A smart laboratory monitoring and surveillance platform powered by ESP32-CAM, IoT sensors, and a web-based dashboard.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-IoT%20Based-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hardware-ESP32--CAM-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Working-success?style=for-the-badge" />
</p>

---

## 📌 Overview

**LabPulse** is an IoT-based laboratory monitoring and surveillance system designed to provide real-time visibility into laboratory conditions and activities.

The project integrates an ESP32-CAM module, IoT hardware components, and a web-based dashboard to monitor laboratory parameters, view live camera footage, capture images, and manage monitoring data through a centralized interface.

The primary objective is to make laboratory monitoring more accessible, efficient, and intelligent by combining embedded systems, wireless communication, and web technologies.

LabPulse provides a unified platform where users can monitor connected devices, view camera feeds, and access recorded information.

## 🎯 Project Objectives

- Develop a smart laboratory monitoring system using IoT technology.
- Enable remote monitoring through a web-based dashboard.
- Integrate ESP32-CAM for live video streaming and image capture.
- Monitor laboratory parameters using connected sensors.
- Store and manage monitoring data through a centralized system.
- Demonstrate practical applications of embedded systems, wireless communication, and IoT.

## ✨ Key Features

### 📷 1. Live Camera Streaming
- Integrated ESP32-CAM module.
- Real-time MJPEG video streaming.
- Live camera feed accessible through the LabPulse dashboard.
- Camera connection status monitoring.

### 📸 2. Image Capture
- Capture images directly from the camera interface.
- Download captured images.
- Integration with the application's image and snapshot functionality.

### 🌡️ 3. IoT Sensor Monitoring
- Monitor data received from connected IoT sensors.
- Display sensor readings through the dashboard.
- Centralized monitoring interface.

### ☁️ 4. Data Management
- Supabase integration for supported application data.
- Store and retrieve monitoring information.
- Manage snapshots and related records.

### 🖥️ 5. Web-Based Dashboard
- Modern and responsive user interface.
- Centralized monitoring interface.
- Accessible through a web browser.
- Designed for desktop and mobile screens.

### 📡 6. Wireless Connectivity
- ESP32-based Wi-Fi communication.
- Wireless communication between hardware components and the monitoring interface.

## 🛠️ Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32-CAM (AI Thinker) | Camera module and image streaming |
| Wi-Fi Network | Wireless connectivity |
| IoT Sensors | Laboratory parameter monitoring |
| Power Supply | Powering the hardware |
| Computer / Smartphone | Accessing the dashboard |

*Additional components depend on the sensors and hardware configuration used in the implementation.*

## 💻 Software & Technologies

| Technology | Application |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Dashboard styling |
| JavaScript | Application logic and interactions |
| Arduino IDE | ESP32-CAM programming |
| ESP32 Camera Library | Camera initialization and streaming |
| Wi-Fi Library | Wireless connectivity |
| Supabase | Backend and data management |
| GitHub Pages | Web application hosting |

## 🏗️ System Architecture

The LabPulse system consists of three major sections:

**1. Hardware Layer**
- ESP32-CAM module.
- Connected IoT sensors.
- Power and wireless communication infrastructure.

**2. Communication Layer**
- Wi-Fi communication.
- HTTP-based camera streaming.
- Data exchange between connected hardware and the application.

**3. Application Layer**
- LabPulse web dashboard.
- Live camera interface.
- Sensor monitoring interface.
- Supabase-backed application functionality.

### System Workflow

1. ESP32-CAM connects to the available Wi-Fi network.
2. The camera initializes and starts its HTTP streaming server.
3. Connected sensors provide monitoring data.
4. LabPulse receives and displays supported monitoring information.
5. Users access the dashboard through a browser.
6. Users can view the live camera feed and capture images.

## 📂 Project Structure

```text
LabPulse/
│
├── index.html              # Main dashboard
├── manifest.json           # Web app manifest (if included)
├── assets/                 # Images, icons and other assets
│
├── ESP32-CAM/              # Camera firmware (if maintained here)
│   └── camera.ino
│
└── README.md               # Project documentation
```

*The folder structure above is illustrative. Adjust it to match the actual repository.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/LabPulse.git
```

Navigate to the project directory:

```bash
cd LabPulse
```

### 2. Configure ESP32-CAM

1. Open Arduino IDE.
2. Install the ESP32 board package.
3. Select the AI Thinker ESP32-CAM board.
4. Configure the Wi-Fi SSID and password in the firmware.
5. Upload the camera firmware.
6. Open Serial Monitor at 115200 baud.
7. Note the IP address assigned to the ESP32-CAM.

### 3. Configure the Camera IP

In the LabPulse JavaScript configuration, update the camera IP address:

```javascript
const CAM_IP = "YOUR_ESP32_CAM_IP";
```

Replace the example address with the actual IP address displayed in Serial Monitor.

### 4. Run LabPulse Locally

For local camera streaming, serve the application over HTTP.

Using Python:

```bash
python -m http.server 8080 --bind 0.0.0.0
```

Open the application:

```text
http://localhost:8080
```

For access from another device on the same Wi-Fi network:

```text
http://YOUR_COMPUTER_IP:8080
```

**Important:** The local LabPulse page and ESP32-CAM must be accessible on the same Wi-Fi network for this direct HTTP streaming configuration. A GitHub Pages HTTPS deployment cannot directly display the ESP32-CAM's insecure HTTP MJPEG stream in modern browsers.

### 5. Access the Published Application

Visit:

**[LabPulse – Live Web Application](https://sahil-bhadane.github.io/LabPulse/)**

The GitHub Pages deployment provides the hosted dashboard. Use the local HTTP deployment for direct ESP32-CAM live streaming.

## 🔌 ESP32-CAM Configuration

The project uses the AI Thinker ESP32-CAM board.

| Configuration | Value |
|---|---|
| Board | AI Thinker ESP32-CAM |
| Camera Interface | OV2640 |
| Communication | Wi-Fi |
| Image Format | JPEG |
| Stream Protocol | HTTP MJPEG |
| Stream Port | 81 |
| Stream Endpoint | `/stream` |
| Resolution | QVGA (320 × 240) |

Camera stream URL:

```text
http://ESP32_CAM_IP:81/stream
```

## 🔒 Security Considerations

- Keep Wi-Fi credentials private.
- Do not commit Supabase service-role keys or other private credentials to GitHub.
- Use appropriate Supabase Row Level Security (RLS) policies.
- The direct ESP32-CAM HTTP stream is not encrypted or authenticated by default.
- Do not expose the ESP32-CAM directly to the public internet.
- Use an authenticated HTTPS proxy and secure remote-access architecture if remote camera viewing is required.

## 🚀 Future Scope

LabPulse can be extended with additional features:

- AI-based object and activity detection.
- Motion-triggered image capture.
- Automated alerts and notifications.
- Historical sensor-data visualization.
- Temperature and humidity monitoring.
- Improved image storage and retrieval.
- User authentication and role-based access.
- Secure remote camera streaming.
- Cloud-based monitoring and analytics.

## 🎓 Applications

- Educational laboratories.
- Electronics and hardware laboratories.
- Research and development environments.
- IoT-based monitoring applications.
- Laboratory surveillance and equipment monitoring.

## 👨‍💻 Developer

**Sahil Onkar Bhadane**

Electronics & Telecommunication Engineering Student

**Project:** LabPulse – IoT-Based Laboratory Monitoring & Surveillance System

**GitHub:** [Sahil Bhadane](https://github.com/YOUR-USERNAME)

---

## 📜 License

This project is intended for educational and learning purposes.

Choose an appropriate open-source license before redistributing the project.

---

<p align="center">
  <b>LabPulse – Connecting Laboratory Monitoring with IoT Technology.</b>
  <br>
  Built with curiosity, electronics, and innovation. ⚡
</p>
|   ESP32-CAM (OV3660)  | ------------------------> |  - index.html               |
|  - :81/stream (MJPEG) |   Upload JPEG to bucket   |  - manifest.json & icon.png |
|  - /upload Snapshot   |                           |  - GitHub Pages / PWA       |
+-----------------------+                           +-----------------------------+
