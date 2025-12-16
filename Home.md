Welcome to the Computer-Vision-based-approach-to-detect-fatigue-driving wiki!
# Driver Fatigue Detection System
## Computer Vision-based Real-Time Detection on NVIDIA Jetson Nano


---

## 🎯 Project Overview

This project implements a real-time driver fatigue detection system using deep learning and computer vision techniques. The system monitors driver alertness through facial feature analysis and is optimized for deployment on NVIDIA Jetson Nano edge computing platform.

### Key Highlights
- **Real-time Detection**: Processes video streams with low latency
- **Multi-Index Fusion**: Combines eye closure, yawning, and head pose analysis
- **Edge Computing**: Optimized for NVIDIA Jetson Nano
- **Non-Invasive**: Uses standard camera input
 

---

## 🏛️ Academic Information

**Course**: CS-477 Computer Vision (Fall 2025)  
**Institution**: National University of Sciences and Technology (NUST)  
**School**: Electrical Engineering and Computer Science (SEECS)  
**Instructor**: Dr. Tauseef ur Rehman

### 👥 Team Members

| Name | Role | Email |
|------|------|-------|
| Haida Asif | Simulation & Algorithms | hasif.bee22seecs@seecs.edu.pk |
| Aleesha Waqar | Research & Development | awaqar.bee22seecs@seecs.edu.pk |
| Ayesha Nahman | Embedded Systems | anahman.bee22seecs@seecs.edu.pk |

---

## 📚 Wiki Contents

### Technical Documentation
- **[System Architecture](System-Architecture)** - Overview of system components and design
- **[Installation Guide](Installation-Guide)** - Complete setup instructions
- **[Code Documentation](Code-Documentation)** - Detailed code explanations
- **[Model Training](Model-Training)** - Training procedures and datasets

### Research & Theory
- **[Literature Review](Literature-Review)** - Comprehensive review of related work
- **[Methodology](Methodology)** - Detection algorithms and techniques
- **[Results & Analysis](Results-and-Analysis)** - Performance metrics and evaluation

### Deployment
- **[Jetson Nano Setup](Jetson-Nano-Setup)** - Platform-specific configuration
- **[Testing Guide](Testing-Guide)** - How to test the system
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions


---

## 🔬 Core Technologies

- **Face Detection**: MTCNN (Multi-Task Cascaded CNN)
- **Platform**: NVIDIA Jetson Nano
- **Framework**: TensorFlow/Keras
- **Language**: Python 3.6+

---

## 📊 Detection Features

### Core Detection Modules

#### Eye Analysis
- **Eye Aspect Ratio (EAR)**: Geometric measurement for blink detection
- **PERCLOS**: Percentage of time eyes are closed over a period (primary fatigue indicator)
- **Eye State CNN**: Binary classifier (open/closed) using cropped eye regions
- **Eye Closure Rate (ECR)**: Derived from above metrics to track blink patterns

#### Mouth Analysis  
- **Mouth Aspect Ratio (MAR)**: Geometric measurement for mouth opening
- **Yawn Detection CNN**: Classifies mouth regions as yawn/no-yawn
- **Mouth Opening Rate (MOR)**: Tracks yawning frequency and duration

#### Head Pose Analysis
- **Head Pose Estimation (PnP)**: Calculates pitch, yaw, roll from facial landmarks
- **Head Non-Positive Face Rate (HNFR)**: Monitors deviations from frontal view

### Supporting Infrastructure
- **MTCNN**: Real-time face and landmark detection
- **Temporal Thresholding**: Frame counting for sustained events
- **Rule-Based Fusion**: Combines all metrics for final fatigue decision
- **OpenCV Pipeline**: Real-time video processing and visualization 

---

## 📖 References

1. Ramzan, M., Khan, H. U., et al. "A survey on state-of-the-art drowsiness detection techniques." IEEE Access, 2019.
2. Jia, H., Xiao, Z., & Ji, P. "Fatigue driving detection based on deep learning and multi-index fusion." IEEE Access, 2021.
3. Sikander, G., & Anwar, S. "Driver fatigue detection systems: a review." IEEE Trans. on ITS, 2018.

---

## 📞 Contact

For project inquiries:
- **Haida Asif**: hasif.bee22seecs@seecs.edu.pk
- **Aleesha Waqar**: awaqar.bee22seecs@seecs.edu.pk
- **Ayesha Nahman**: anahman.bee22seecs@seecs.edu.pk

---

## 📄 License

This project is developed for academic purposes at NUST SEECS.

---

*Last Updated: December 2025*