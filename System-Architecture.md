### System Architecture Page

**Path:** `System-Architecture`

**Content:**
```markdown
# System Architecture

## Overview
The fatigue detection system consists of three main components:

### 1. Face Detection Module (MTCNN)
- **Purpose:** Detects faces and facial landmarks in real-time
- **Technology:** Multi-Task Cascaded Convolutional Neural Networks
- **Output:** Facial bounding boxes and 5 key points  

### 2. Feature Classification Module (CNN)
- **Purpose:** Classifies eye and mouth states
- **Architecture:** Custom Convolutional Neural Networks
- **Features:**
  - Lightweight design for real-time processing
  - Separate models for eye and mouth detection
  - Optimized for embedded deployment

### 3. Multi-Index Fusion Module
- **Purpose:** Combines multiple fatigue indicators
- **Metrics:**
  - **Eye Closure Detection:** Monitors sustained eye closure  
  - **Yawn Detection:** Detects mouth opening patterns  
  - **Combined Assessment:** Integrates both indicators for accurate fatigue detection

## Data Flow
```
Camera Input → MTCNN (Face Detection) → Feature Extraction → CNN Classification → Fatigue Assessment → Alert System
```

## Model Details

### Eye Detection Model
- **Input:** 24x24 grayscale image
- **Architecture:** CNN with Conv2D and MaxPooling layers
- **Output:** Binary classification (open/closed)
- **File:** `eye_model.h5`

### Yawn Detection Model
- **Input:** 24x24 grayscale mouth region
- **Architecture:** CNN with sigmoid activation
- **Output:** Probability of yawning (threshold: 0.5)
- **File:** `mouth_model.h5`

## Performance Metrics
- Real-time processing capability
- Eye closure detection for drowsiness
- Yawn detection  
```