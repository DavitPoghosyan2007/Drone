# 🚁 Drone Detection using YOLO11n

<p align="center">
  <b>Deep Learning | Computer Vision | Object Detection</b>
</p>

<p align="center">
  A Deep Learning project focused on detecting drones in images using the YOLO11n object detection model.
</p>

---

## 📌 About The Project

This project implements an automated drone detection system using **YOLO11n**, a lightweight object detection model.

The main goal is to train a model capable of detecting drones in different environments with high accuracy.

The project covers the complete Machine Learning workflow, including dataset analysis, data preprocessing, model training, evaluation, and prediction.

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO11-111F68?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
</p>

## 📂 Dataset Overview

The dataset contains drone images with YOLO-format annotations.

| Dataset Information | Value |
|:---|---:|
| Total Images | 4,014 |
| Total Annotations | 3,342 |
| Images with Drones | 2,865 |
| Images without Drones | 1,145 |
| Number of Classes | 1 |
| Class Name | Drone |

### Dataset Split

| Dataset | Images |
|:---|---:|
| Training | 3,208 |
| Validation | 401 |
| Testing | 401 |

## 🧠 Model Architecture

**Model:** YOLO11n (You Only Look Once)

YOLO11n was selected because of its lightweight architecture and efficient object detection capabilities.

### Training Configuration

| Parameter | Value |
|:---|:---|
| Model | YOLO11n |
| Epochs | 100 |
| Image Size | 640 × 640 |
| Batch Size | 4 |
| Device | Apple Silicon MPS |
| Classes | 1 |

## 📊 Model Performance

The model was evaluated on the test dataset.

| Evaluation Metric | Score |
|:---|---:|
| Precision | 89.5% |
| Recall | 85.6% |
| mAP@50 | 91.5% |
| mAP@50-95 | 49.2% |

### Performance Summary

- **Precision:** 89.5%
- **Recall:** 85.6%
- **mAP@50:** 91.5%

The model achieved a 91.5% mAP@50 score, demonstrating its ability to detect drones in the test dataset.

## 🔍 Object Detection

The trained model can be used to detect drones in new images.

```python
from ultralytics import YOLO

model = YOLO("best.pt")

results = model.predict(
    source="test_image.jpg",
    conf=0.25,
    imgsz=640,
    save=True
)
```

## 📁 Project Structure

```text
Drone-Detection-YOLO11/
│
├── dataset/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   │
│   └── labels/
│       ├── train/
│       ├── val/
│       └── test/
│
├── runs/
│   └── detect/
│
├── best.pt
├── data.yaml
├── requirements.txt
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/DavitPoghosyan2007/Drone-Detection-YOLO11.git
```

Navigate to the project directory:

```bash
cd Drone-Detection-YOLO11
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 🚀 Future Improvements

- Real-time drone detection using video streams.
- Improve model performance on complex backgrounds.
- Test detection on different drone types and distances.
- Optimize the model for real-time applications.
- Explore deployment on edge devices.

---

## 👨‍💻 Author

**Davit Poghosyan**

Machine Learning & Computer Vision Enthusiast

[GitHub](https://github.com/DavitPoghosyan2007)

---

<p align="center">
  <b>Built with Python, Deep Learning and YOLO11n.</b>
</p>
