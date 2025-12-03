# Model Training

Complete guide for training CNN models for eye and mouth state detection.

## Training Overview

We train two separate CNN models:
1. **Eye State Model** - Classifies eyes as open or closed
2. **Mouth State Model** - Classifies mouth as open (yawning) or closed

---

## Training Script: Eye Model

### Consult `train_eye_model.py` in src in github repo
   
**Run training:**
```bash
cd ~/Computer-Vision-based Approach to Detect Fatigue Driving
python3 train_eye_model.py
```

## Training Script: Mouth Model

### Consult `train_mouth_model.py`in src in github repo
 
**Run training:**
```bash
python3 train_mouth_model.py
```

 