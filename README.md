# IITD-ACE
Autonomous 4WD mining rover powered by Raspberry Pi 5 &amp; Hailo-8L AI HAT. Features ROS 2 Humble navigation, real-time YOLOv8 hazard detection, and SLAM using RPLIDAR on a custom-designed aluminum chassis.

# 🚜 Sentinel-V: Autonomous Mining Rover (v5.0)

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-C51A4A)
![AI](https://img.shields.io/badge/AI-Hailo%208L-orange)
![License](https://img.shields.io/badge/License-MIT-green)

> **A next-generation Autonomous Ground Vehicle (AGV) engineered for SLAM, hazardous terrain analysis, and real-time object detection using Edge AI.**

---

## 📖 Overview

**Sentinel-V** is a custom-engineered 4WD rover designed to operate autonomously in unstructured environments (simulating mining caves). Unlike standard kits, Sentinel-V features a **custom aluminum chassis** designed in Fusion 360 and a distributed computing architecture.

At its core, it leverages the **Raspberry Pi 5** paired with the **Hailo-8L NPU (AI HAT+)** to run YOLOv8 object detection and ROS 2 navigation stacks locally without cloud dependency.

---

## 🌟 Key Features

* **Autonomous Navigation:** Full SLAM (Simultaneous Localization and Mapping) using **RPLIDAR A1**.
* **Edge AI Perception:** Real-time hazard detection (rocks, obstacles) running on the **Hailo-8L NPU** (13 TOPS).
* **Terrain Safety:** Downward-facing **VL53L0X Time-of-Flight (ToF)** sensors for cliff detection and ground clearance monitoring.
* **Rugged Mechanics:** Custom 3mm Aluminum chassis with offset wheel hubs for high clearance over debris.
* **Digital Twin:** Full CAD integration in **Fusion 360** for physical simulation and modular part design.

---

## 🛠️ Hardware Specifications

### 🧠 Compute & Logic
| Component | Specification | Role |
| :--- | :--- | :--- |
| **Main Computer** | Raspberry Pi 5 (8GB) | Runs ROS 2 Humble & High-level Logic |
| **AI Accelerator** | Raspberry Pi AI HAT+ | Accelerates YOLOv8 Inference (13 TOPS) |
| **Storage** | Samsung T7 Shield (1TB) | High-speed USB 3.2 Data Logging |
| **OS** | Ubuntu 24.04 LTS | Real-time Operating System |

### ⚙️ Drive System & Power
* **Motors:** 4x Johnson Geared Motors (12V, 300 RPM, High Torque).
* **Tires:** 150mm "Monster Truck" profile for traversing loose gravel.
* **Chassis:** Custom 200mm x 300mm Aluminum Plate (CAD designed).
* **Power:** 3S 5000mAh Hardcase LiPo Battery.

### 👁️ Sensors
* **Lidar:** RPLIDAR A1 (360° Laser Scan).
* **Depth:** VL53L0X ToF (Cliff Sensors).
* **Vision:** Wide-angle USB Camera (Front Mount).

---

## 📐 Mechanical Design (CAD)

The chassis was engineered from scratch using **Autodesk Fusion 360** to solve specific challenges found in off-the-shelf kits.

* **Modular "Brain Box":** A custom acrylic enclosure (17cm x 10cm) featuring active 40mm cooling to maintain optimal temps for the Pi 5 & AI HAT.
* **Offset Motor Mounts:** Motors are mounted internally with offset extrusions to maximize wheel track width, increasing stability on steep inclines.
* **Component Isolation:** High-interference motors are physically separated from sensitive logic boards to reduce EMF noise.

*(Place your Fusion 360 render/screenshot here)*

---

## 🧠 Software Architecture

The software is built on **ROS 2 Humble** using a modular node structure.

### 1. Perception Stack
* **Node:** `sentinel_vision`
* **Tech:** YOLOv8n running on HailoRT.
* **Function:** Identifies specific objects (e.g., "Human", "Rock", "Drill") and publishes bounding boxes to the costmap.

### 2. Navigation Stack
* **Node:** `sentinel_nav`
* **Tech:** Nav2 + SLAM Toolbox.
* **Function:** Fuses Lidar and Odometry data to build a 2D occupancy grid and plan paths around dynamic obstacles.

### 3. Safety Stack
* **Node:** `sentinel_guard`
* **Tech:** VL53L0X Drivers.
* **Function:** "Emergency Stop" interrupt if a cliff (>10cm drop) is detected.

---

## 🚀 Installation & Setup

### Prerequisites
* Ubuntu 24.04 (Server or Desktop) installed on Pi 5.
* ROS 2 Humble setup.

### 1. Clone the Repository
```bash
git clone [https://github.com/yourusername/Sentinel-V.git](https://github.com/yourusername/Sentinel-V.git)
cd Sentinel-V

2. Install Dependencies
Bash

# Install system dependencies via rosdep
sudo apt update
rosdep install --from-paths src --ignore-src -r -y

3. Build the Workspace
Bash

colcon build --symlink-install
source install/setup.bash

4. Hardware Permissions
Bash

# Grant access to USB ports for Lidar and Serial
sudo chmod 666 /dev/ttyUSB0

🎮 Usage

1. Launch the Robot (Drivers & Sensors)
Bash

ros2 launch sentinel_bringup robot.launch.py

2. Start Mapping Mode (SLAM)
Bash

ros2 launch sentinel_navigation slam.launch.py

3. Start Autonomous Navigation
Bash

ros2 launch sentinel_navigation nav2.launch.py

🔮 Future Roadmap

    [ ] 3D Mapping: Implement Octomap for 3D cave representation.

    [ ] Arm Integration: Mount 4-DOF arm for sample collection.

    [ ] Swarm Logic: Enable communication between multiple Sentinel units.

👥 The Team

    Adhvik - Lead Engineer & CAD Design

    [Teammate Name] - ROS 2 Navigation Lead

    [Teammate Name] - Electronics & Power Systems

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.


### 💡 Pro Tip for the "Images"
Since you have the CAD model open:
1.  **Take a nice render:** In Fusion 360, go to the "Render" workspace (top left dropdown). Click the "Teapot" icon to render a realistic image of your rover.
2.  **Save it:** Save it as `docs/rover_render.png` in your repo.
3.  **Link it:** Replace the text `*(Place your Fusion 360 render/screenshot here)*` with `![Sentinel Design](docs/rover_render.png)`.

This makes your repo look top-tier immediately.
