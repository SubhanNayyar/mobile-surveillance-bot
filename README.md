# Mobile Surveillance & Fire Detection Prototype
### B.S. Artificial Intelligence | Robotics Project

This project involved the development of a custom-built mobile surveillance unit designed to detect environmental hazards (fire/flame) and provide remote monitoring capabilities.

## 🚀 Concept & Hardware
Instead of a traditional humanoid form factor, this unit was designed as a **Modular Box Chassis** to prioritize stability and internal component protection.
* **Chassis:** 4-wheeled mobile platform.
* **Control:** Remote teleoperation via a custom smartphone interface.
* **Vision System:** Mounted smartphone acting as the primary optical sensor and processing unit.

## 🧠 AI & Computer Vision
The core "intelligence" of the bot is a **Fire Detection Model**. 
* **Model Training:** The model was trained using a dataset of fire and flame imagery to distinguish between ambient light and hazardous fire sources.
* **Logic:** When the camera detects a flame signature (e.g., a lighter), the system triggers an integrated audio siren as a real-time alert.

## 🛠️ Tech Stack
* **AI Framework:** Image Classification / Object Detection (Transfer Learning).
* **Connectivity:** Bluetooth/Wi-Fi for remote mobile control.
* **Alert System:** Programmed audio triggers based on vision confidence thresholds.

## 📋 Lessons Learned
This project focused on **Rapid Prototyping** and **Resource Optimization**—using existing mobile hardware to achieve sophisticated Computer Vision results without high-cost industrial sensors.
