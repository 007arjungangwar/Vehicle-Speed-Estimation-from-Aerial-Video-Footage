# YOLO-Based Vehicle Speed Estimation from Aerial Video Footage 🚁🚘

An automated, real-time vehicle detection, tracking, and speed estimation pipeline built for aerial drone surveillance video footage.

---

## 📌 Project Overview
Traditional speed monitoring tools (fixed speed cameras, radar guns) suffer from limited coverage and lack adaptability across wide road networks. This project leverages Unmanned Aerial Vehicle (UAV) video streams coupled with modern Computer Vision techniques to provide continuous, wide-area vehicle tracking and real-time speed monitoring.

---

## 💡 Features
* **Custom Object Detection:** Fine-tuned YOLOv8 model trained on VisDrone and UAV datasets to detect multi-class vehicles (cars, trucks, motorbikes, buses, etc.).
* **Robust Multi-Object Tracking:** Integrated DeepSORT tracker using Kalman Filters for state prediction and Hungarian algorithm matching.
* **Speed Calculation Engine:** Converts frame-by-frame pixel movement into real-world speed $(\text{km/h})$ using dynamic distance scale factors.
* **Data Processing Pipeline:** Automated conversion scripts to transform VisDrone bounding box formats to normalized YOLO annotations.

---

## 🧮 Mathematical Model

Speed is calculated using frame displacement combined with a pixel-to-meter scale factor ($S_f$):

$$\text{Speed (km/h)} = \frac{\text{Pixel Movement} \times \text{Scale Factor} \times 3.6}{\text{Time per frame}}$$

* *Note: Scale factor is calibrated based on drone altitude and camera resolution (e.g., $1 \text{ pixel} \approx 0.15 \text{ meters}$).*

---

## 🛠️ Tech Stack & Requirements

* **Language:** Python 3.11+
* **Frameworks & Libraries:** 
  * `ultralytics` (YOLOv8)
  * `PyTorch` (CUDA enabled)
  * `OpenCV`
  * `NumPy` & `Pandas`
  * `PyYAML`

---

## 📁 Repository Structure

* ├── VisDrone.yaml              # Dataset configuration file
* ├── data_conversion.py         # VisDrone to YOLO label conversion script
* ├── train.py                   # YOLOv8 model training notebook/script
* ├── track_and_estimate.py     # Main vehicle tracking and speed estimation pipeline
* └── README.md                  # Project documentation

The dataset is configured for 10 distinct transportation classes:
pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor

# Future Improvements
    * Automated scale factor estimation using ground control points or camera metadata.
    * Enhanced tracking resilience during severe vehicle occlusion or abrupt drone movements.
    * Optimization for edge computing deployment on drone hardware.
