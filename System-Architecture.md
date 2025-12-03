# System Architecture

## Overview
The system implements a multi-stage pipeline for real-time driver fatigue detection, optimized for embedded deployment on NVIDIA Jetson Nano.

## Pipeline Architecture
```
┌─────────────┐
│ Camera Feed │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│  MTCNN Face         │
│  Detection          │
│  & Landmarks        │
└──────┬──────────────┘
       │
       ├─────────────┬──────────────┬─────────────┐
       ▼             ▼              ▼             ▼
   ┌───────┐    ┌────────┐    ┌────────┐    ┌──────────┐
   │ Eyes  │    │ Mouth  │    │ Head   │    │ CNN      │
   │ ROI   │    │ ROI    │    │ Pose   │    │ Feature  │
   └───┬───┘    └───┬────┘    └───┬────┘    │ Extract  │
       │            │             │          └─────┬────┘
       ▼            ▼             ▼                │
   ┌────────────────────────────────────────────┐ │
   │         CNN Classification                 │◄┘
   │  (Eye State / Mouth State Detection)       │
   └──────────────────┬─────────────────────────┘
                      │
                      ▼
            ┌──────────────────┐
            │  Multi-Index     │
            │  Fusion          │
            │  (ECR/MOR/HNFR)  │
            └────────┬─────────┘
                     │
                     ▼
            ┌─────────────────┐
            │ Fatigue Decision│
            │ & Alert System  │
            └─────────────────┘
```

## Component Details

### 1. Face Detection Module (MTCNN)

**Multi-Task Cascaded Convolutional Neural Network** performs three tasks:
- Face detection in video frames
- Facial landmark localization  
- Face alignment and bounding box regression

**Architecture:**
- **P-Net (Proposal Network):** Generates candidate face regions
- **R-Net (Refine Network):** Filters false positives
- **O-Net (Output Network):** Final face detection with landmarks

**Key Features:**
- Handles varying face scales and orientations
- Robust to different lighting conditions
- Real-time processing capability

### 2. Feature Extraction Module

#### Eye Region Processing
- Extracts eye landmarks from MTCNN output
- Calculates Eye Aspect Ratio (EAR)
- Feeds to CNN for eye state classification

#### Mouth Region Processing
- Extracts mouth landmarks
- Calculates Mouth Aspect Ratio (MAR)
- CNN classification for open/closed state

#### Head Pose Estimation
- Uses facial landmarks for 3D pose estimation
- Calculates pitch, yaw, and roll angles
- Detects abnormal head positions

### 3. CNN Classification Module

**Convolutional Neural Network** for feature state recognition:

**Architecture:**
```
Input (Eye/Mouth ROI) → Conv2D → MaxPooling → Conv2D → MaxPooling 
→ Flatten → Dense → Dropout → Output (Open/Closed)
```

**Specifications:**
- Input: 24x24 grayscale images
- Filters: 32 → 64
- Activation: ReLU
- Output: Sigmoid (binary classification)
- Loss: Binary Crossentropy
- Optimizer: Adam

### 4. Multi-Index Fusion Module

Combines three fatigue indicators:

#### Eye Closure Rate (ECR)
```
ECR = (Number of frames with closed eyes) / (Total frames in time window)
 
```

#### Mouth Opening Rate (MOR)
```
MOR = (Number of frames with open mouth) / (Total frames in time window)
 
```

#### Head Non-Positive Face Rate (HNFR)
```
HNFR = (Frames with abnormal head pose) / (Total frames)
 
```
 

## Hardware Architecture

### NVIDIA Jetson Nano Specifications
- **GPU:** 128-core Maxwell
- **CPU:** Quad-core ARM A57 @ 1.43 GHz
- **Memory:** 4GB LPDDR4
- **Performance:** 472 GFLOPS
- **Power:** 5W - 10W
- **CUDA Cores:** 128
- **TensorRT Support:** Yes

### System Integration
```
┌──────────────────────────────────────┐
│      NVIDIA Jetson Nano              │
│  ┌────────────────────────────────┐  │
│  │  Ubuntu 18.04 + JetPack 4.6   │  │
│  └────────────────────────────────┘  │
│  ┌────────────┐  ┌───────────────┐  │
│  │   CUDA     │  │  TensorRT     │  │
│  │   10.2     │  │   7.1         │  │
│  └────────────┘  └───────────────┘  │
│  ┌─────────────────────────────────┐ │
│  │   Python 3.6 + OpenCV          │ │
│  └─────────────────────────────────┘ │
└──────────────┬───────────────────────┘
               │
         ┌─────┴─────┐
         ▼           ▼
    ┌────────┐  ┌────────┐
    │  CSI   │  │  USB   │
    │ Camera │  │ Camera │
    └────────┘  └────────┘
```

## Software Stack
```
Application Layer:     Python Scripts (fatigue_detector.py)
                              ↓
Framework Layer:       TensorFlow / Keras / OpenCV
                              ↓
Acceleration Layer:    CUDA / cuDNN / TensorRT
                              ↓
Hardware Layer:        Jetson Nano GPU/CPU
```
 

## Model Optimization Techniques

1. **Quantization:** FP32 → FP16 precision
2. **TensorRT Optimization:** Model graph optimization
3. **Batch Processing:** Efficient GPU utilization
4. **ROI-based Processing:** Process only face regions

## Real-Time Processing Flow
```
Frame Capture   → Buffer → MTCNN   → CNN  
→ Fusion   → Decision   →  

 
```

## Next Steps
- [[Installation Guide]]: Setup instructions
- [[Model Training]]: Training procedures
- [[Testing & Results]]: Evaluation metrics