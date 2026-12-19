# PayPark — Smart EasyPaisa QR Parking System

An automated **ESP32-S3** IoT smart parking management system built as our BE Mechatronics Engineering (2023–2027) ICT Mini-Project at **Air University, Islamabad**.

## Live Demo & Portfolio
- **Google Site:** https://sites.google.com/students.au.edu.pk/paypark

## Features
- Contactless **EasyPaisa / Raast QR** payment workflow (offline Base64 QR embedded in `PROGMEM`)
- Dual **SG90 servo** entry/exit barrier gates with 5-second auto-close timer
- Active-LOW **IR obstacle sensor** for automatic exit detection
- Strict **3-slot capacity lockout** (`MAX_SLOTS = 3`) with `HTTP 409` full-lot protection
- Standalone **Python Digital Twin** simulator (`paypark_sim.py`)

## Hardware Pinout (ESP32-S3)
| Component | Pin |
| :--- | :--- |
| Entry Gate Servo (SG90) | GPIO 4 |
| Exit IR Obstacle Sensor | GPIO 5 |
| Exit Gate Servo (SG90) | GPIO 6 (use GPIO 18 on classic ESP32) |

## Team Members
- **Hafiz Muhammad Muaz Sultan** — Team Lead, Hardware, Firmware & EasyPaisa Webhook
- **Aliyan Malik** — Physical Model, Procurement & Budget Management
- **Emman Fatimah** — Documentation, Formatting & Technical Integration
