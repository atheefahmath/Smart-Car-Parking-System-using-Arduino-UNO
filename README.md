# Smart-Car-Parking-System-using-Arduino-UNO
# 🚗 Smart Car Parking System using Arduino UNO

A smart parking management system developed using **Arduino UNO** that automates vehicle entry and exit while monitoring available parking spaces in real time. The system uses **IR sensors**, **servo motors**, and an **LCD display** to improve parking efficiency, reduce traffic congestion, and provide a better user experience. :contentReference[oaicite:0]{index=0}

---

## 📌 Project Overview

Finding an available parking space in busy areas is often time-consuming and frustrating. This project provides an automated parking solution that detects vehicle entry and exit, updates parking slot availability, and controls the parking gate automatically.

The system continuously monitors parking spaces and displays the number of available slots on an LCD screen while allowing only authorized vehicle movement through an automated gate. :contentReference[oaicite:1]{index=1}

---

## 🎯 Objectives

- Develop an automated smart parking management system.
- Detect vehicle entry and exit using IR sensors.
- Automatically open and close the parking gate using a servo motor.
- Display available parking slots on an LCD.
- Reduce parking search time and traffic congestion.

---

## ✨ Features

- 🚗 Automatic vehicle detection
- 🚧 Servo motor controlled entry/exit gate
- 📟 Real-time parking slot display
- 🚦 Parking full notification
- 🔄 Automatic slot counting
- ⚡ Low-cost embedded solution
- 🖥️ Simulation using Proteus
- 💻 Arduino IDE programming

---

## 🛠 Hardware Components

- Arduino UNO R3
- IR Sensors
- Servo Motor
- 16×2 LCD Display
- I2C LCD Module (PCF8574)
- Breadboard
- Connecting Wires
- 5V Power Supply
- Potentiometer

---

## 💻 Software & Tools

- Arduino IDE
- Proteus Professional 8.12
- Arduino C/C++

---

## ⚙️ System Workflow

1. The LCD displays the available parking slots.
2. An IR sensor detects a vehicle approaching the entrance.
3. If a parking slot is available, the servo motor opens the gate.
4. The vehicle enters the parking area.
5. The gate closes automatically.
6. Parking slot count is updated.
7. When a vehicle exits, the exit IR sensor detects it.
8. The gate opens and the available parking count increases automatically. :contentReference[oaicite:2]{index=2}

---

## 🏗 System Architecture

```
              Vehicle Entry
                     │
              IR Sensor (Entry)
                     │
                     ▼
              Arduino UNO
             ┌──────┼──────┐
             │      │      │
             ▼      ▼      ▼
         Servo     LCD   Slot Counter
         Motor    Display
             │
             ▼
      Parking Gate Opens

Vehicle Exit
     │
IR Sensor (Exit)
     │
     ▼
Arduino Updates Available Slots
```

---

## 📊 Project Results

- Successfully automates parking gate operation.
- Displays real-time parking availability.
- Reduces manual parking management.
- Prevents vehicles from entering when parking is full.
- Provides an efficient and low-cost parking management solution. :contentReference[oaicite:3]{index=3}

---

## 📂 Repository Structure

```
Smart-Car-Parking-System/
│
├── Arduino_Code/
│   └── SmartParking.ino
│
├── Proteus/
│   ├── Simulation.pdsprj
│   └── HEX File
│
├── Images/
│   ├── BlockDiagram.png
│   ├── CircuitDiagram.png
│   ├── Flowchart.png
│   ├── Simulation.png
│   └── Hardware.jpg
│
├── Documentation/
│   └── Project_Report.pdf
│
└── README.md
```

---

## 📸 Project Images

### Block Diagram

> Add your block diagram image here.

### Circuit Diagram

> Add your Proteus circuit screenshot here.

### Flowchart

> Add your system flowchart here.

### Simulation

> Add simulation screenshots here.

### Hardware Setup

> Add hardware implementation images here.

---

## 🚀 Future Improvements

- IoT-based remote parking monitoring
- Mobile application integration
- RFID/NFC vehicle authentication
- Online parking reservation
- Cloud database integration
- Camera-based number plate recognition
- Payment gateway integration

---

## 📚 Skills Demonstrated

- Embedded Systems
- Arduino Programming
- Arduino IDE
- Proteus Simulation
- Sensor Interfacing
- Servo Motor Control
- LCD Interfacing
- Embedded C/C++
- Electronics Prototyping
- Automation System Design

---

## 📄 License

This project was developed for educational and academic purposes.

---

## 👨‍💻 Author

**F. Atheef Ahmath**

🎓 Faculty of Engineering  
SLTC Research University

---

## ⭐ If you found this project useful, please consider giving it a star!
