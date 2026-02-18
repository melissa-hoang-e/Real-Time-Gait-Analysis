# Real-time Gait Analysis & Rehabilitation System

### 3D Augmented Reality Body Tracking with Azure Kinect

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Platform](https://img.shields.io/badge/Hardware-Azure_Kinect_DK-0078D4)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Research_Complete-success)

## 📄 [Read the Full Technical Report (PDF)](./Gait-Analysis-Report.pdf)

---

## Project Overview

Gait analysis is a critical tool in clinical rehabilitation, particularly for assessing functional limitations following stroke, injury, or surgery. Traditional methods often require expensive, marker-based suits in controlled laboratory settings.

This project develops a **markerless, real-time gait analysis system** using **Microsoft Azure Kinect** depth sensors. By leveraging 3D Augmented Reality (AR) body tracking and machine learning, the system automates gait phase classification to provide personalized, immediate feedback during treadmill training sessions.

### System Interface

![Real-time Gait Analysis Dashboard](./images/GaitAnalysisUI.png)

> **Figure 1:** The real-time feedback dashboard showing 3D skeleton tracking and live gait phase classification.

### Key Features

- **Real-time Tracking:** Captures 3D skeletal data (Joint positions for Hips, Knees, Ankles) at high frame rates.
- **Automated Classification:** Identifies gait phases (e.g., _Initial Swing_, _Mid-Stance_) using ML classifiers.
- **Biofeedback:** Provides visual guidance to patients to correct posture and step patterns instantly.

---

## Tech Stack & Hardware

- **Hardware:** 2x Microsoft Azure Kinect DK Cameras (Depth & RGB).
- **Language:** Python.
- **Machine Learning:** Scikit-learn (KNN, Random Forest, Decision Tree).
- **Data Processing:** Pandas, NumPy (Vector Geometry).
- **Visualization:** OpenCV / Matplotlib.

---

## Methodology

### 1. Data Collection & Preprocessing

Data was collected from healthy adult participants walking on a treadmill using a dual-camera setup to minimize occlusion.

- **Synchronization:** Aligned timestamped data from multiple sensors.
- **Feature Engineering:** Calculated **Joint Angles** (Hip, Knee, Ankle) using vector geometry (dot products of limb vectors) rather than raw Cartesian coordinates to ensure invariance to camera position.

### 2. Model Architecture

We benchmarked three supervised learning algorithms to classify the gait cycle into distinct phases:

1.  **K-Nearest Neighbors (KNN)**
2.  **Random Forest**
3.  **Decision Tree**

Feature selection was performed using `SelectKBest` to isolate the most predictive kinematic features (specifically lower-body joint angles) and reduce noise from upper-body sway.

---

## Results & Performance

The **K-Nearest Neighbors (KNN)** model achieved the highest accuracy, making it the optimal choice for the real-time feedback loop due to its balance of performance and inference speed.

### Accuracy Comparison

| Model                   | Test Accuracy | Notes                                            |
| :---------------------- | :------------ | :----------------------------------------------- |
| **K-Nearest Neighbors** | **91%**       | Best performance on unseen test data.            |
| Random Forest           | 90%           | Strong robustness but slightly slower inference. |
| Decision Tree           | 86%           | High interpretability, but lower accuracy.       |

### Key Findings

- **Joint Tracking:** The system successfully tracked hip, knee, and ankle angles across a full gait cycle, identifying range-of-motion deficits.
- **Real-Time Latency:** The KNN classifier processed frames within the Azure Kinect's native frame rate, enabling immediate visual feedback for the patient.

### Kinematic Analysis Results

The system successfully captures high-fidelity joint angle data throughout the gait cycle. The graphs below illustrate the flexion/extension angles for the Left Hip, Knee, and Ankle, demonstrating the system's ability to detect subtle range-of-motion deficits.

![Joint Angle Analysis](./images/JointAngles.png)

> **Figure 2:** Kinematic profiles of the Hip, Knee, and Ankle during a single gait cycle (0-100%).

---

## Future Improvements

- **Multi-Person Tracking:** Enhancing the ID tracking algorithm to handle crowded rehabilitation centers.
- **Force Plate Integration:** Combining kinematic data (movement) with kinetic data (force) for a complete biomechanical profile.
- **VR Integration:** Porting the feedback system to a Virtual Reality headset for immersive patient guidance.

---

## Citation

This project was conducted as part of undergraduate research at the **Chinese University of Hong Kong (CUHK)**. Please refer to the [Technical Report](./Gait-Analysis-Report.pdf) for detailed mathematical formulations and experimental setups.
