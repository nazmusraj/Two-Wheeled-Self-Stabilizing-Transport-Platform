# Two-Wheeled Self-Stabilizing Transport Platform

[![YouTube Video](https://img.shields.io/badge/YouTube-Watch_Video-FF0000?style=for-the-badge&logo=youtube)](https://youtu.be/HDQBVCZjlgQ)

## Table of Contents
1. [Abstract](#abstract)
2. [System Architecture](#system-architecture)
3. [Control Algorithm & PID](#control-algorithm--pid)
4. [Hardware & Bill of Materials](#hardware--bill-of-materials)
5. [Software Implementation](#software-implementation)
6. [Usage & User Manual](#usage--user-manual)
7. [Experimental Results](#experimental-results)
8. [Future Work](#future-work)
9. [Team Members](#team-members)

---

## Abstract
This project focuses on the design and implementation of a dynamic balancing system using control system principles. The system consists of a two-wheeled platform that maintains upright stability using real-time feedback from sensors and a control algorithm. By continuously processing data from an Inertial Measurement Unit (IMU) and adjusting motor speeds via a PID controller, the platform mimics an inverted pendulum, correcting its position to prevent falling. 

Additionally, the system incorporates wireless Bluetooth control, allowing real-time user interaction and directional movement without compromising its self-balancing nature.

---

## System Architecture

The robot operates as a real-time closed-loop control system:
1. **Sensor Measurement:** An MPU6050 IMU measures the tilt angle (pitch) and angular velocity. The built-in Digital Motion Processor (DMP) processes this data at high speed (400 kHz).
2. **Error Calculation:** The system calculates the error between the desired upright angle (setpoint = $171^{\circ}$) and the measured angle.
3. **Control Output:** A PID controller computes the required corrective force.
4. **Actuation:** An L298N motor driver sends PWM signals to two DC gear motors to drive the wheels in the direction of the fall, keeping the robot under its center of gravity.

---

## Control Algorithm & PID

The core of the self-stabilization is a Proportional-Integral-Derivative (PID) controller. Through experimental tuning and iterative real-world testing, the following optimal parameters were established:

* **Proportional ($K_p = 45$):** Reacts to the current error for fast responsiveness.
* **Integral ($K_i = 270$):** Eliminates steady-state error to maintain a perfect vertical stance.
* **Derivative ($K_d = 2.4$):** Predicts future error to dampen oscillations and prevent overshooting.

### Differential Motor Control
To achieve turning motion without losing balance, a differential control strategy is used. 
* **Straight Motion:** Both motors receive the same PID output.
* **Turning:** A `turnSpeed` offset is added to one motor and subtracted from the other. Motor imbalance is compensated using a scaling factor of `0.6` for both the left and right motors.

---

## Hardware & Bill of Materials

The hardware was designed to be low-cost, compact, and energy-efficient. 

| Component | Quantity | Cost (BDT) |
| :--- | :---: | :---: |
| Arduino Nano | 1 | 580 |
| MPU6050 IMU | 1 | 360 |
| L298N Motor Driver | 1 | 185 |
| Bluetooth Module (HC-05/06) | 1 | 450 |
| DC Gear Motor | 2 | 1700 |
| Wheel | 2 | 600 |
| 12V 3000mAh LiPo Battery | 1 | 1745 |
| LiPo Battery Charger | 1 | 500 |
| PVC Board (Chassis) | 1 | 220 |
| Miscellaneous (Wires, Screws) | - | 700 |
| **Total** | | **7040 BDT** |

---

## Software Implementation

### Real-Time Execution
The firmware relies on interrupt-driven sensor updates. The control loop continuously executes, updating motor outputs every 10ms. When the MPU6050's FIFO buffer is ready, orientation variables are immediately refreshed.

### Safety Mechanism
A critical software-based safety feature is implemented to prevent hardware damage and uncontrolled motion. If the platform tilts beyond a safe operational threshold (**$\pm19^{\circ}$ from the vertical setpoint**), the motors are immediately shut down.

---

## Usage & User Manual

### Initialization
1. Place the robot on a flat, even surface.
2. Hold the robot in an upright, vertical position.
3. Power on the system.
4. Release it slowly; the PID controller will engage and the robot will balance automatically.

### Bluetooth Controls
Connect to the Bluetooth module using a standard serial terminal app on your smartphone (Baud Rate: 9600). Send the following character commands to drive the robot:

* **`F`** : Move Forward (Increases setpoint to tilt forward)
* **`B`** : Move Backward (Decreases setpoint to tilt backward)
* **`L`** : Turn Left (Applies differential negative speed)
* **`R`** : Turn Right (Applies differential positive speed)
* **`S`** : Stop (Resets setpoint to original upright angle and zeroes turn speed)

---

## Experimental Results
Initial testing without tuned parameters resulted in significant oscillations. After systematic tuning of the PID values, the system demonstrated:
* Smooth forward and backward motion.
* Fast response to external disturbances (e.g., manual pushes).
* Minimized steady-state error and stable hovering.
* Reliable execution of the automatic safety shutdown under extreme tilt conditions.

---

## Future Work
While the current prototype successfully demonstrates self-balancing, future iterations could include:
* Implementation of advanced control algorithms, such as **Linear Quadratic Regulator (LQR)** or fuzzy logic control.
* Integration of ultrasonic or LiDAR sensors for obstacle detection and autonomous navigation.
* Upgrading to higher precision sensors, brushless DC motors, and a more robust chassis for higher payload capacities.

---

## Team Members
This project was developed for **EEE 318: Control System I Laboratory (July 2025)** at the Bangladesh University of Engineering and Technology (BUET) by **Section A2, Group 02**:

* **Md. Nazmus Sakib** (Team Lead, Electrical System, Component Selection) - *Student ID: 2106061*
* **Mohammad Nurul Wara Rahat** (Safety, Assembly, Control) - *Student ID: 2106035*
* **Md. Shahriar Suried** (Documentation, Project Report) - *Student ID: 2106038*
* **Abdullah Atif** (Electrical & Software) - *Student ID: 2106046*
* **Khondoker Asif Zaman** (Software, Structure) - *Student ID: 2106060*
