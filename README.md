# Two-Wheeled Self-Stabilizing Transport Platform

![Project Prototype](https://via.placeholder.com/800x400?text=Insert+Image+of+Your+Robot+Here)
*(Note: Replace the URL above with a link to an image of your robot, like the one from your presentation!)*

## 📝 Overview
[cite_start]This project focuses on the design and development of a two-wheeled self-stabilizing transport platform based on the inverted pendulum principle[cite: 23]. [cite_start]The system maintains balance using real-time feedback from an inertial measurement unit (MPU6050) and a closed-loop PID control algorithm[cite: 24]. 

[cite_start]Built with cost-optimization and accessibility in mind [cite: 121][cite_start], it serves as an educational prototype demonstrating feedback control, sensor fusion, and embedded electromechanical integration[cite: 26, 34]. [cite_start]It also features full steering and movement capabilities controlled wirelessly via a Bluetooth mobile app[cite: 128].

## ✨ Key Features
* [cite_start]**Efficient PID Stabilization:** Uses a fine-tuned Proportional-Integral-Derivative (PID) loop to continuously correct posture and maintain balance[cite: 131].
* [cite_start]**Wireless Remote Control:** Integrated HC-05 Bluetooth module allows real-time forward, backward, and steering control via a smartphone[cite: 128].
* [cite_start]**Simplified Mechanical Design:** Lightweight, replicable chassis made from PVC materials[cite: 125].
* **Custom Motor Drive Logic:** Includes a custom drive function to handle smooth turning, deadzones, and dual-motor mixing without hardware constraints.

## 🛠️ Hardware Requirements
* [cite_start]**Microcontroller:** Arduino Nano [cite: 122]
* [cite_start]**IMU Sensor:** MPU6050 (6-Axis Accelerometer and Gyroscope) [cite: 56]
* [cite_start]**Motor Driver:** L298N Dual H-Bridge [cite: 56]
* [cite_start]**Motors:** 2x DC Gear Motors [cite: 143]
* [cite_start]**Wireless Module:** HC-05 Bluetooth Module [cite: 128]
* [cite_start]**Power Supply:** 12V 1000mAh Lithium Battery (Max Output 12.8V) [cite: 106, 107, 108]
* [cite_start]**Chassis:** Custom PVC frame with wheels [cite: 125]

## 🔌 Circuit & Pin Configuration

| Component | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **MPU6050** | A4 (SDA), A5 (SCL) | Standard I2C. Interrupt connects to D2. |
| **HC-05 RX** | D10 | Defined via SoftwareSerial |
| **HC-05 TX** | D11 | Defined via SoftwareSerial |
| **L298N ENA** | D3 | Left Motor PWM |
| **L298N IN1** | D4 | Left Motor Direction 1 |
| **L298N IN2** | D5 | Left Motor Direction 2 |
| **L298N ENB** | D6 | Right Motor PWM |
| **L298N IN3** | D7 | Right Motor Direction 1 |
| **L298N IN4** | D8 | Right Motor Direction 2 |

## 💻 Software Setup

### Required Libraries
You will need to install the following libraries in your Arduino IDE to compile the code:
1. `PID_v1.h` - For the balancing algorithm.
2. `I2Cdev.h` & `MPU6050_6Axis_MotionApps20.h` - For interfacing with the IMU and utilizing the DMP (Digital Motion Processor).
3. `SoftwareSerial.h` - Built into Arduino IDE, used for Bluetooth communication.
4. `LMotorController.h` - For base motor definitions (though customized drive functions are used in the loop).

### Tuning Parameters (Current State)
The robot is currently tuned with the following parameters (found in the source code):
* **Target Setpoint:** `177.5` (The mechanical "sweet spot" for perfect balance).
* **Kp:** `45`
* **Ki:** `270`
* **Kd:** `2.4`

*Note: If you rebuild the chassis or change battery weight, you may need to adjust these values!*

## 📱 Bluetooth Commands
The robot listens for specific characters over serial Bluetooth at a `9600` baud rate. You can use any standard Bluetooth Serial App to send these commands:

* `F` - Move Forward
* `B` - Move Backward
* `L` - Spin Left
* `R` - Spin Right
* `G` - Forward Left
* `I` - Forward Right
* `S` - Stop / Stand Upright

## 🚀 Future Improvements
* [cite_start]Implementation of more advanced control algorithms like Linear Quadratic Regulator (LQR)[cite: 249].
* [cite_start]Integration of Wi-Fi for extended range telemetry[cite: 250].
* [cite_start]Upgrading to a motor driver with higher efficiency than the L298N to reduce power loss[cite: 170].
* [cite_start]Adding a Battery Management System (BMS) for enhanced safety and longevity[cite: 174].

## 👥 Team Members (Group A2)
* **Md. [cite_start]Nazmus Sakib** (Team Lead, Structure, Electrical) [cite: 10, 215]
* **Mohammad Nurul Wara Rahat** (Control, Assembly, Safety) [cite: 5, 211]
* **Md. [cite_start]Shahriar Suried** (Documentation, Reporting) [cite: 7, 212]
* [cite_start]**Abdullah Atif** (Electrical, Software, Procurement) [cite: 8, 213]
* [cite_start]**Khondoker Asif Zaman** (Software, Structure) [cite: 9, 214]

[cite_start]**Institution:** Bangladesh University of Engineering and Technology (BUET) [cite: 11]  
[cite_start]**Department:** Electrical and Electronic Engineering (EEE) [cite: 11]
