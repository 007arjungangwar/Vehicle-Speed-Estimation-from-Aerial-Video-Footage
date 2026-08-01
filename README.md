# 🚁 YOLO-Based Vehicle Speed Estimation from Aerial Video Footage

An automated, real-time vehicle detection, tracking, and speed estimation pipeline for aerial drone surveillance using **YOLOv8**, **DeepSORT**, and **Computer Vision** techniques.

---

## 📌 Project Overview

Traditional vehicle speed monitoring systems such as radar guns and fixed-speed cameras provide limited coverage and require dedicated infrastructure. This project overcomes these limitations by utilizing **Unmanned Aerial Vehicle (UAV)** video footage to detect, track, and estimate vehicle speeds in real time across wide road networks.

The system combines:

- 🚘 YOLOv8 for vehicle detection
- 🎯 DeepSORT for multi-object tracking
- ⚡ Real-time speed estimation using pixel displacement
- 📊 Automatic dataset conversion from VisDrone annotations to YOLO format

---

## ✨ Key Features

- 🚗 **Custom Vehicle Detection**
  - Fine-tuned **YOLOv8** model trained on the **VisDrone** dataset.
  - Detects multiple transportation classes including:
    - Car
    - Van
    - Truck
    - Bus
    - Motorcycle
    - Bicycle
    - Pedestrian
    - Tricycle
    - Awning-Tricycle
    - Others

- 🎯 **Multi-Object Tracking**
  - DeepSORT tracking algorithm
  - Kalman Filter prediction
  - Hungarian Algorithm for optimal assignment
  - Appearance-based Re-identification

- ⚡ **Vehicle Speed Estimation**
  - Computes real-world speed (km/h)
  - Converts pixel displacement into physical distance
  - Supports real-time monitoring

- 🔄 **Dataset Processing**
  - Converts VisDrone annotations into YOLO format
  - Automatically normalizes bounding boxes
  - Ready-to-train dataset generation

---

# 🧮 Methodology

## 1. Dataset Preparation

The VisDrone dataset provides annotations in the following format:

```text
x, y, width, height, ignore, class_id, truncated, occluded
```

YOLO requires normalized annotations:

```text
class_id
x_center
y_center
width
height
```

where all coordinates are normalized between **0 and 1** relative to the image dimensions.

The conversion pipeline automatically:

- Reads VisDrone annotations
- Converts bounding boxes
- Normalizes coordinates
- Generates YOLO labels

---

## 2. YOLOv8 Training

The project uses **Ultralytics YOLOv8** with transfer learning.

### Training Workflow

```
Pretrained YOLOv8
        │
        ▼
Load VisDrone Dataset
        │
        ▼
Fine-Tuning
        │
        ▼
Best Model (.pt)
```

### Training Details

- Transfer Learning
- CSPDarknet Backbone
- PANet Neck
- CIoU Loss
- Multi-scale Detection

Typical training duration:

- **5–50 epochs**
- GPU recommended

---

## 3. Vehicle Tracking

After detection, each vehicle is assigned a unique tracking ID using **DeepSORT**.

DeepSORT consists of:

### Kalman Filter

Predicts:

- Position
- Velocity
- Future movement

### Hungarian Algorithm

Matches:

- Current detections
- Predicted tracks

using optimal assignment.

### Appearance Embeddings

Deep visual features help maintain identities even during:

- Occlusion
- Temporary disappearance
- Vehicle crossing

---

## 4. Speed Estimation

Vehicle speed is estimated from consecutive frame movements.

### Formula

```text
Speed (km/h)
=
(Pixel Movement × Scale Factor × 3.6)
/
Time per Frame
```

Where:

- Pixel Movement = Distance traveled in pixels
- Scale Factor = Meter per pixel
- 3.6 = m/s to km/h conversion
- Time per Frame = 1/FPS

The scale factor is calibrated using:

- Drone altitude
- Camera parameters
- Road markings
- Known object dimensions

---

# 📊 Results

## Detection Output

The model produces:

- Bounding Boxes
- Class Labels
- Confidence Scores

Example:

```
Car
Confidence: 0.94

Truck
Confidence: 0.89
```

---

## Tracking Output

Each detected vehicle receives a persistent ID.

Example:

```
Car ID: 12

Truck ID: 7

Bus ID: 19
```

---

## Speed Output

Example:

```
Vehicle ID: 12

Speed: 54 km/h
```

Displayed directly on the output video.

---

# 📈 Performance

| Metric | Value |
|---------|--------|
| Detection Accuracy (mAP@0.5) | **0.45–0.55** |
| Tracking Accuracy (MOTA) | **85–90%** |
| GPU Speed | **25–30 FPS** |
| CPU Speed | **5–8 FPS** |
| Vehicle Classes | **10** |

---

# 🛠 Tech Stack

| Category | Tools |
|----------|------|
| Language | Python 3.11+ |
| Deep Learning | PyTorch |
| Detection | Ultralytics YOLOv8 |
| Computer Vision | OpenCV |
| Tracking | DeepSORT |
| Numerical Computing | NumPy |
| Data Processing | Pandas |
| Configuration | PyYAML |

---

# 📂 Repository Structure

```text
.
├── VisDrone.yaml              # Dataset configuration
├── data_conversion.py         # Convert VisDrone annotations to YOLO format
├── train.py                   # YOLOv8 training script
├── track_and_estimate.py      # Detection + Tracking + Speed Estimation
├── yolov8_model.pt            # Trained model weights
├── LICENSE
└── README.md
```

---

# 🚀 Getting Started

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/vehicle-speed-estimation.git

cd vehicle-speed-estimation
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Convert Dataset

```bash
python data_conversion.py
```

---

## 4. Train YOLOv8

```bash
python train.py
```

---

## 5. Run Speed Estimation

```bash
python track_and_estimate.py
```

---

# 📌 Applications

- 🚁 UAV Traffic Monitoring
- 🚦 Smart Transportation Systems
- 🚓 Traffic Law Enforcement
- 🛣 Highway Monitoring
- 🏙 Smart City Surveillance
- 🚗 Intelligent Transportation Systems (ITS)

---

# 🔮 Future Improvements

- 📍 Automatic scale factor estimation using GPS metadata
- 🚁 Multi-drone collaborative tracking
- ⚡ Edge AI deployment on embedded devices
- 🎥 Live video streaming integration
- 📡 Cloud-based monitoring dashboard
- 🤖 Improved tracking under heavy occlusion
- 🧠 Transformer-based object tracking

---

# 📄 License

This project is licensed under the **MIT License**.

See the **LICENSE** file for more details.

---

# 👨‍💻 Author

**Arjun Singh Gangwar**

- 🎓 M.Tech in Data Science
- 💻 AI • Machine Learning • Computer Vision • Data Engineering
- 🚀 Research Interests: UAV Analytics, Explainable AI, Deep Learning, PINNs

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.

It motivates further development and open-source contributions.

---

**Last Updated:** November 2024

**Version:** 3.2.0
