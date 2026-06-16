# Vision-Based Autonomous Robot Parking System using AprilTags and OpenCV

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge\&logo=opencv\&logoColor=white)](https://opencv.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge\&logo=numpy\&logoColor=white)](https://numpy.org/)
[![PySerial](https://img.shields.io/badge/PySerial-3776AB?style=for-the-badge)](https://pyserial.readthedocs.io/)
[![AprilTag](https://img.shields.io/badge/AprilTag-FF6F00?style=for-the-badge)](https://apriltag.readthedocs.io/)
[![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge\&logo=espressif\&logoColor=white)](https://www.espressif.com/)

---

## Overview

A real-time autonomous robot parking and navigation system built using **Computer Vision, AprilTag detection, pose estimation, and serial communication**.

This project detects AprilTags attached to a robot and parking location, estimates **6DoF (Position + Orientation)** using **Perspective-n-Point (PnP)**, computes robot movement, and autonomously aligns the robot to reach the target parking position.

Movement instructions are transmitted to an ESP32 controller using serial communication.

---

## Features

* Real-time AprilTag Detection
* 6DoF Pose Estimation
* Position Extraction (X, Y, Z)
* Roll, Pitch, Yaw Estimation
* Robot Boundary Visualization
* Target Path Generation
* Autonomous Rotation Alignment
* Distance-Based Translation
* ESP32 Serial Communication
* Live Camera Processing
* FPS Monitoring

---

## System Architecture

```text
Camera Feed
     ↓
AprilTag Detection
     ↓
Corner Extraction
     ↓
Pose Estimation (SolvePnP)
     ↓
Position + Orientation
     ↓
Target Angle Calculation
     ↓
Robot Alignment
     ↓
Forward Movement
     ↓
Autonomous Parking
```

---

## Technologies Used

* Python
* OpenCV
* NumPy
* AprilTags
* Serial Communication
* Camera Calibration
* Pose Estimation

---

## Folder Structure

```plaintext
project/
│
├── calibration/
│   ├── camera_matrix.npy
│   └── dist_coeffs.npy
│
├── src/
│   └── main.py
│
├── requirements.txt
├── README.md
└── assets/
```

---

## Installation

Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/apriltag-autonomous-parking-system.git
```

Install dependencies

```bash
pip install opencv-python
pip install numpy
pip install pyserial
pip install pupil-apriltags
```

Run

```bash
python main.py
```

---

## Controls

| Key | Action              |
| --- | ------------------- |
| D   | Toggle Path Drawing |
| R   | Toggle Rotation     |
| T   | Toggle Translation  |
| Q   | Quit                |

---

## Concepts Used

* Camera Calibration
* SolvePnP
* Rotation Matrix
* Rodrigues Transformation
* Coordinate Transformation
* Euclidean Distance
* Orientation Estimation
* Real-Time Computer Vision

---

## Future Improvements

* PID Controller
* Kalman Filtering
* Obstacle Avoidance
* Dynamic Path Planning
* ROS Integration

---

## Author

**Abhivridh**
B.Tech Computer Science Engineering

⭐ Star this repository if you found it useful.
