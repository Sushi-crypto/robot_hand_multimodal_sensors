# Multimodal Sensor Integration for Humanoid Hand Kinematics 🤖🖐️

This repository contains the complete hardware design and technical documentation for a highly integrated, multimodal sensor system designed for a robotic hand. This project is developed for the humanoid hand kinematics of the RoboCup@Home team at TH Nürnberg in cooperation with isento GmbH.

The architecture focuses on a modular, decentralized I2C layout to optimize signal integrity and minimize wiring complexity in the highly constrained spaces of robotic joints and fingertips.

## 📐 System Architecture

The system is divided into a central I2C hub (Palm) and modular sensor boards for the fingers. This enables rapid maintenance and hot-swapping of defective mechanical parts during competitions.

*   **Central Hub (Palm):** Powered by an `ESP32-S3-MINI-1`, acting as the main controller. It utilizes a `TCA9548A` 8-channel I2C multiplexer to prevent address conflicts and provide isolated downstream channels with optimized 2.2 kΩ pull-up resistors for each finger. Features native USB-C with complete ESD protection and an LDO for power management.
*   **Fingertip Module:** An ultra-compact board (approx. 12x19 mm) combining:
    *   **Tactile Force:** `BMP388` Barometric pressure sensor (embedded in elastomer).
    *   **Thermal Material Classification:** 4x `TMP118` temperature sensors array.
    *   **Slip Detection:** `LSM6DSOX` 6-axis IMU with hardware Machine Learning Core (MLC).
    *   **Pre-Grasp / Proximity:** `VL53L1X` Time-of-Flight sensor with programmable ROI.
*   **Joint Kinematics:** A miniature board featuring the `TLV493D-A1B6` 3D magnetic Hall sensor to accurately measure joint angles.

## 📂 Repository Structure

*   `/Hardware`: Contains all **KiCad 8.0** projects (Schematics, PCB Layouts, and Gerber files).
    *   `/Central_I2C_Hub`
    *   `/Fingertip_Sensor`
    *   `/Joint_Hall_Sensor`
*   `/3D_Models`: Exported `.step` files of all PCBs for seamless integration into mechanical CAD assemblies.
*   `/Docs`: Contains the comprehensive project documentation (written in LaTeX), explaining component choices, high-frequency routing considerations, and I2C pull-up math.

## ⚙️ Key Hardware Features

*   **Decentralized Pull-Up Strategy:** No pull-up resistors on the small finger boards. Perfect 2.2 kΩ termination is centralized on the Hub for clean 400 kHz fast-mode I2C signals over flexing cables.
*   **High-Density Routing:** Makes use of neck-down routing, careful ground plane management (no copper islanding), and dog-bone routing to prevent via-in-pad solder wicking on PicoStar packages.
*   **Thermal Management:** The ESP32-S3 utilizes an array of thermal vias to dissipate heat directly into the bottom ground plane.
*   **Robust Connectivity:** Uses 4-Pin Molex PicoBlade connectors for the sensors and a Hybrid-THT 16-Pin USB-C port for strong mechanical anchoring.

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone [https://github.com/Sushi-crypto/robot_hand_multimodal_sensors.git](https://github.com/Sushi-crypto/robot_hand_multimodal_sensors.git)
   ```
2. Open the respective `.pro` files in **KiCad**.
3. To view the documentation, compile the LaTeX file located in `/Docs/LaTeX/`.

---
*Designed for advanced robotic kinematics and grasping research.*