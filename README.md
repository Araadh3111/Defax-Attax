# ⚽ Attax & Defax Attax — Robo Football Tournament

> Two robots. One platform. One team.

---

## 🤖 The Robots

### Attax — Striker
4WD striker built to push, strike, and score. Aggressive forward drive, sharp turns, full Bluetooth control. It doesn't defend. It scores.

### Defax Attax — Defender
4WD defender built to block, hold ground, and protect the goal. Same hardware, pure defensive purpose. Fast enough to reposition, strong enough to hold the line.

---

## ⚙️ Hardware (Both Robots)

| Component | Details |
|---|---|
| Microcontroller | ESP32 Dev Board |
| Motor Driver | 2x BTS7960 Motor Driver Boards |
| Motors | 4x Johnson DC Gear Motors (300 RPM) |
| Drivetrain | 4-Wheel Drive (4WD) |
| Battery | Bonka 11.1V 3S LiPo |
| Power Management | Buck Converter (11.1V → 5V for ESP32) |
| Control | Bluetooth via Dabble Mobile App |
| Wheels | 4x Rubber Tyres |

---

## 🔌 Wiring Summary

```
Bonka 11.1V Battery
  ├── → BTS7960 Board 1 (B+ / B-)   — Left motors
  ├── → BTS7960 Board 2 (B+ / B-)   — Right motors
  └── → Buck Converter IN+/IN-
          └── → ESP32 VIN + GND (5V output)

ESP32 GPIO → BTS7960 Board 1 (Left side)
  GPIO 25 → RPWM
  GPIO 26 → LPWM
  GPIO 27 → R_EN + L_EN
  3.3V    → VCC
  GND     → GND

ESP32 GPIO → BTS7960 Board 2 (Right side)
  GPIO 14 → RPWM
  GPIO 12 → LPWM
  GPIO 13 → R_EN + L_EN
  3.3V    → VCC
  GND     → GND

BTS7960 Board 1 → Motors
  Motor A → Front Left
  Motor B → Rear Left

BTS7960 Board 2 → Motors
  Motor A → Front Right
  Motor B → Rear Right
```

> ⚠️ All GNDs must be connected together (ESP32, both BTS7960 boards, buck converter)

---

## 📱 Control

Both robots are controlled using the **Dabble app** over Bluetooth.

- Download Dabble on Android or iOS
- Open the Gamepad module
- Pair with the ESP32
- Use joystick / D-pad to drive

---

## 💻 Getting Started

### Requirements
- Arduino IDE (with ESP32 board support installed)
- Dabble library for ESP32
- USB cable (Micro USB or USB-C depending on your ESP32 board)

### Setup
1. Install Arduino IDE
2. Add ESP32 board support via Board Manager
3. Install the Dabble library
4. Upload the code to your ESP32
5. Open Dabble app → Gamepad → connect and drive

---

## 📁 Project Structure

```
/
├── README.md
├── attax/
│   └── attax.ino          # Striker robot code
└── defax_attax/
    └── defax_attax.ino    # Defender robot code
```

---

## 👥 Team

| Robot | Role |
|---|---|
| Attax | Striker — push, strike, score |
| Defax Attax | Defender — block, hold, protect |

---

*Built for Robo Football Tournament* 🏆
