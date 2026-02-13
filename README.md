# 💳 Roger RFID Card Top-Up System

> **Roger RFID** - A modern RFID-based card management system with real-time web dashboard.

---

## 🌟 Overview

An IoT solution that bridges RFID hardware (ESP8266 + RC522) with a modern web dashboard. The system enables real-time card detection, balance management, and top-up operations through a Socket.IO powered interface.

### ✨ Key Features
- 🔄 **Real-time Updates** - Instant card detection and balance updates via WebSockets.
- 💰 **Balance Management** - Add funds and track card balances (using `localStorage`).
- 📊 **Live Dashboard** - Responsive UI with activity logging.
- 🔧 **Hardware Integrated** - Directly communicates with ESP8266 via MQTT.

---

## 🚀 Live Dashboard
Access your remote dashboard at: **http://157.173.101.159:9203**

---

## 🏗️ System Architecture
```
┌─────────────┐         MQTT          ┌─────────────┐      WebSocket     ┌─────────────┐
│  ESP8266 +  │ ◄──────────────────► │   Node.js   │ ◄─────────────────► │     Web     │
│   RC522     │    (broker.benax.rw)  │   Backend   │   (Socket.IO)      │  Dashboard  │
└─────────────┘                       └─────────────┘                    └─────────────┘
     RFID                               Port 9203 (VPS)                     Dashboard
```

---

## 🔌 Hardware Configuration (ESP8266 to RC522)
| RC522 Pin | ESP8266 Pin | Function |
|-----------|-------------|----------|
| 3.3V      | 3V3         | Power    |
| RST       | D3          | Reset    |
| GND       | GND         | Ground   |
| MISO      | D6          | SPI MISO |
| MOSI      | D7          | SPI MOSI |
| SCK       | D5          | SPI Clock|
| SDA (SS)  | D4          | Chip Select|

---

## 📦 Local Setup & Components

### 1. Backend & Frontend (Node.js)
```bash
cd backend
npm install
node server.js
```
*The local dashboard is then available at `http://localhost:9201`.*

### 2. Firmware (C++/Arduino)
- Located in `firmware/iot_rfid_project/`
- Set WiFi to `EdNet` and upload to your ESP8266.

### 3. ESP8266 Simulator (Testing)
If you don't have hardware connected, use the simulator:
```bash
node backend/simulate_esp.js
```

---

## ☁️ VPS Deployment
The system is configured to run on port **9203** on your VPS.

1. **Upload**: Use `scp` to transfer the `backend` and `frontend` folders.
2. **Install**: Run `npm install` in the backend folder on the VPS.
3. **Run**: 
   ```bash
   PORT=9203 node server.js
   ```

---

## 📡 MQTT Topics
| Topic | Description |
|-------|-------------|
| `rfid/blink_01/card/status` | Card UID and balance when detected |
| `rfid/blink_01/card/topup` | Top-up commands with amount |
| `rfid/blink_01/card/balance` | Confirmation of balance update |

---

## 📄 License
Educational purposes for Year 2 Embedded Systems.

---

<div align="center">
  <p>Made with ❤️ for Roger RFID</p>
</div>
