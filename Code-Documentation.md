# Code Documentation

## Overview

This page provides detailed documentation for all code modules in the Driver Fatigue Detection System. The codebase is organized into training scripts, detection modules, and utility programs for testing and validation.

---

## Project Structure

```
Src/
├── code/
│   ├── fatigue_detector.py          # Main detection system
│   ├── fatigue_detector_full.py     # Full system with GPIO & logging
│   ├── train_yawn_model.py          # CNN training for yawn detection
│   ├── blink_detector.py            # EAR-based blink detection
│   ├── camera_test.py               # Webcam connectivity test
│   ├── test_env.py                  # Environment validation
│   └── test_keypoints.py            # MTCNN keypoints verification
│
└── models/
    ├── yawn_cnn.h5                  # Trained yawn detection model
    └── shape_predictor_68_face_landmarks.dat
```

---

## Core Detection Modules

### 1. fatigue_detector.py

**Purpose**: Main real-time fatigue detection system combining EAR, PERCLOS, MAR, CNN yawn detection, and head pose estimation.

#### Key Components

**Import Dependencies**
```python
import cv2                    # OpenCV for video processing
import numpy as np            # Numerical operations
import mediapipe as mp        # Face mesh and landmark detection
from tensorflow.keras.models import load_model  # Load trained CNN
from collections import deque # Sliding window for PERCLOS
```

**Configuration Constants**
```python
EAR_THRESH = 0.20             # Eye closure threshold
EAR_CONSEC_FRAMES = 3         # Frames to confirm blink
PERCLOS_WINDOW_SEC = 30       # 30-second sliding window
PERCLOS_THRESH = 0.40         # 40% threshold for drowsiness
MAR_THRESH = 0.60             # Mouth opening threshold
YAWN_PROB_THRESH = 0.60       # CNN confidence threshold
YAWN_MIN_SEC = 2.0            # Minimum duration for yawn
HEAD_PITCH_DOWN_THRESH = 15.0 # Head down angle threshold
```

**MediaPipe Face Mesh Landmarks**
```python
# Eye landmarks (6 points per eye for EAR calculation)
LEFT_EYE = [33, 160, 158, 133, 153, 144]
RIGHT_EYE = [362, 385, 387, 263, 373, 380]

# Mouth landmarks (outer lips)
MOUTH_LEFT = 61
MOUTH_RIGHT = 291
MOUTH_TOP = 13
MOUTH_BOTTOM = 14

# Head pose 2D points
PNP_POINTS = {
    "nose_tip": 1,
    "chin": 152,
    "left_eye_outer": 33,
    "right_eye_outer": 263,
    "left_mouth": 61,
    "right_mouth": 291
}
```

**3D Face Model for PnP**
```python
# Generic 3D face model coordinates (millimeters)
MODEL_3D = np.array([
    (0.0, 0.0, 0.0),        # Nose tip
    (0.0, -63.6, -12.5),    # Chin
    (-43.3, 32.7, -26.0),   # Left eye outer
    (43.3, 32.7, -26.0),    # Right eye outer
    (-28.9, -28.9, -24.1),  # Left mouth
    (28.9, -28.9, -24.1),   # Right mouth
], dtype=np.float64)
```

#### Core Functions

**Eye Aspect Ratio (EAR) Calculation**
```python
def ear_from_landmarks(pts):
    """
    Calculate Eye Aspect Ratio from 6 landmark points
    
    Formula: EAR = (||p2-p6|| + ||p3-p5||) / (2 * ||p1-p4||)
    
    Args:
        pts: List of 6 (x,y) coordinates [p1,p2,p3,p4,p5,p6]
    
    Returns:
        float: EAR value (typically 0.2-0.4 when open, <0.2 when closed)
    """
    p1, p2, p3, p4, p5, p6 = pts
    A = euclid(p2, p6)  # Vertical distance (upper-lower)
    B = euclid(p3, p5)  # Vertical distance (upper-lower)
    C = euclid(p1, p4)  # Horizontal distance (left-right)
    
    if C == 0:
        return 0.0
    return (A + B) / (2.0 * C)
```

**Mouth Aspect Ratio (MAR) Calculation**
```python
def mar_from_landmarks(m_left, m_right, m_top, m_bottom):
    """
    Calculate Mouth Aspect Ratio
    
    Formula: MAR = vertical_distance / horizontal_distance
    
    Args:
        m_left, m_right: (x,y) mouth corner coordinates
        m_top, m_bottom: (x,y) mouth vertical coordinates
    
    Returns:
        float: MAR value (>0.6 typically indicates mouth open/yawn)
    """
    horiz = euclid(m_left, m_right)
    vert = euclid(m_top, m_bottom)
    
    if horiz == 0:
        return 0.0
    return vert / horiz
```

**Head Pose Estimation (PnP)**
```python
def head_pose_pnp(face_landmarks, w, h, camera_matrix, dist_coeffs):
    """
    Estimate head orientation using Perspective-n-Point algorithm
    
    Args:
        face_landmarks: MediaPipe face mesh landmarks
        w, h: Frame width and height
        camera_matrix: Camera intrinsic matrix
        dist_coeffs: Distortion coefficients
    
    Returns:
        tuple: (pitch, yaw, roll) in degrees or None if failed
    """
    # Extract 2D image points
    image_points = []
    for k in ["nose_tip","chin","left_eye_outer",
              "right_eye_outer","left_mouth","right_mouth"]:
        idx = PNP_POINTS[k]
        lm = face_landmarks.landmark[idx]
        x, y = landmark_to_xy(lm, w, h)
        image_points.append((x, y))
    
    image_points = np.array(image_points, dtype=np.float64)
    
    # Solve PnP
    ok, rvec, tvec = cv2.solvePnP(
        MODEL_3D, image_points,
        camera_matrix, dist_coeffs,
        flags=cv2.SOLVEPNP_ITERATIVE
    )
    
    if not ok:
        return None
    
    # Convert rotation vector to Euler angles
    pitch, yaw, roll = rotation_vector_to_euler(rvec)
    return pitch, yaw, roll
```

**Mouth Region Extraction for CNN**
```python
def crop_mouth_gray(frame, m_left, m_right, m_top, m_bottom, pad=25):
    """
    Extract and preprocess mouth region for CNN inference
    
    Args:
        frame: BGR video frame
        m_left, m_right, m_top, m_bottom: Mouth landmark coordinates
        pad: Padding around mouth region
    
    Returns:
        np.array: Preprocessed grayscale image (1, 64, 64, 1) or None
    """
    h, w = frame.shape[:2]
    
    # Calculate bounding box
    xs = [m_left[0], m_right[0], m_top[0], m_bottom[0]]
    ys = [m_left[1], m_right[1], m_top[1], m_bottom[1]]
    x1 = max(0, int(min(xs) - pad))
    y1 = max(0, int(min(ys) - pad))
    x2 = min(w, int(max(xs) + pad))
    y2 = min(h, int(max(ys) + pad))
    
    # Crop and preprocess
    crop = frame[y1:y2, x1:x2]
    if crop.size == 0:
        return None
    
    gray = cv2.cvtColor(crop, cv2.COLOR_BGR2GRAY)
    gray = cv2.resize(gray, (IMG_SIZE, IMG_SIZE), 
                      interpolation=cv2.INTER_AREA)
    gray = gray.astype(np.float32) / 255.0
    gray = gray.reshape(1, IMG_SIZE, IMG_SIZE, 1)
    
    return gray
```

#### Main Detection Loop

**Initialization**
```python
# Load trained yawn detection model
yawn_model = load_model(str(YAWN_MODEL_PATH))

# Initialize webcam with DirectShow backend (Windows)
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)

# Get frame dimensions
w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH) or 640)
h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT) or 480)

# Calculate PERCLOS window length in frames
fps = cap.get(cv2.CAP_PROP_FPS) or 30.0
win_len = int(PERCLOS_WINDOW_SEC * fps)

# Initialize sliding window for eye closure
closed_queue = deque(maxlen=win_len)

# Initialize camera calibration matrix
focal_length = w
center = (w / 2, h / 2)
camera_matrix = np.array([
    [focal_length, 0, center[0]],
    [0, focal_length, center[1]],
    [0, 0, 1]
], dtype=np.float64)
```

**Frame Processing Pipeline**
```python
with mp_face.FaceMesh(
    static_image_mode=False,
    refine_landmarks=True,
    max_num_faces=1,
    min_detection_confidence=0.5,
    min_tracking_confidence=0.5
) as face_mesh:
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        # Convert to RGB for MediaPipe
        frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        result = face_mesh.process(frame_rgb)
        
        if result.multi_face_landmarks:
            fl = result.multi_face_landmarks[0]
            
            # 1. Calculate EAR
            # 2. Update PERCLOS sliding window
            # 3. Calculate MAR
            # 4. Run CNN yawn detection
            # 5. Estimate head pose
            # 6. Apply fusion rule
            # 7. Log data
            # 8. Display results
```

**Fusion Logic**
```python
# Determine eye closure
eyes_closed = ear < EAR_THRESH

# Update sliding window
if eyes_closed:
    eye_closed_streak += 1
    closed_queue.append(1)
else:
    eye_closed_streak = 0
    closed_queue.append(0)

# Calculate PERCLOS
perclos = float(sum(closed_queue)) / float(len(closed_queue))

# Detect mouth opening
mouth_open = (yawn_prob >= YAWN_PROB_THRESH) or (mar >= MAR_THRESH)

# Track yawn duration
if mouth_open:
    yawn_open_streak += 1
else:
    yawn_open_streak = 0

# Yawn event if mouth open for sufficient duration
yawn_event = (yawn_open_streak >= int(YAWN_MIN_SEC * fps))

# Head pose check
head_down = pitch > HEAD_PITCH_DOWN_THRESH

# Final drowsiness decision
drowsy = (perclos >= PERCLOS_THRESH) and (yawn_event or head_down)
```

---

### 2. fatigue_detector_full.py

**Purpose**: Extended version with GPIO alert support, comprehensive logging, and additional metrics (blink rate, mouth opening rate).

#### Additional Features

**GPIO Integration (Jetson Nano)**
```python
# GPIO setup for Jetson Nano
GPIO_AVAILABLE = False
try:
    import Jetson.GPIO as GPIO
    GPIO_AVAILABLE = True
except Exception:
    GPIO_AVAILABLE = False

def setup_gpio():
    """Initialize GPIO for alert output"""
    if not GPIO_AVAILABLE:
        return
    try:
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(GPIO_PIN, GPIO.OUT, initial=GPIO.LOW)
        GPIO_SET = True
    except Exception:
        GPIO_SET = False

def gpio_alert(on: bool):
    """Trigger GPIO alert pin"""
    if not GPIO_AVAILABLE or not GPIO_SET:
        return
    GPIO.output(GPIO_PIN, GPIO.HIGH if on else GPIO.LOW)
```

**Enhanced Metrics**

**Blink Detection**
```python
# Track blink events (eye state transitions)
if (not prev_eye_closed) and eyes_closed:
    # Eye started closing
    prev_eye_closed = True
elif prev_eye_closed and (not eyes_closed):
    # Eye reopened -> blink detected
    prev_eye_closed = False
    blink_count_times.append(now)

# Calculate blinks per minute
prune_times(blink_count_times, now, 60.0)
blink_per_min = len(blink_count_times)
```

**Mouth Opening Rate (MOR)**
```python
def rate_from_states(dq):
    """
    Calculate percentage of frames with mouth open
    
    Args:
        dq: Deque of (timestamp, bool) tuples
    
    Returns:
        float: Proportion of frames with mouth open (0.0-1.0)
    """
    if not dq:
        return 0.0
    opened = sum(1 for _, v in dq if v)
    return opened / len(dq)
```

**Temporal Hold Logic**
```python
# Prevent false alerts with hold duration
if fatigue_flag:
    if fatigue_start is None:
        fatigue_start = now
    if (now - fatigue_start) >= FATIGUE_HOLD_SEC:
        alert_on = True
else:
    fatigue_start = None
    alert_on = False

# Trigger GPIO alert
gpio_alert(alert_on)
```

**Comprehensive CSV Logging**
```python
def write_log_header():
    """Create CSV log with all metrics"""
    with open(LOG_PATH, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow([
            "timestamp",
            "ear", "mar",
            "eyes_closed", "mouth_open",
            "perclos", "mor",
            "blink_per_min",
            "yawn_active", "yawn_seconds",
            "pitch", "yaw", "roll",
            "fatigue_flag"
        ])

def append_log(row):
    """Append real-time data to CSV"""
    with open(LOG_PATH, "a", newline="", encoding="utf-8") as f:
        csv.writer(f).writerow(row)
```

---

## Training Module

### 3. train_yawn_model.py

**Purpose**: Train the CNN model for binary yawn classification using labeled mouth images.

#### Configuration

```python
# Dataset paths
YAWN_DIR = r"C:\Users\asus\Documents\mouth\yawn"
NO_YAWN_DIR = r"C:\Users\asus\Documents\mouth\no yawn"

# Training parameters
IMG_SIZE = 64          # Input image size
EPOCHS = 12            # Training epochs
BATCH_SIZE = 32        # Batch size
VAL_SPLIT = 0.2        # Validation split ratio
SEED = 42              # Random seed for reproducibility
```

#### Data Loading

```python
def load_images(folder, label):
    """
    Load and preprocess images from directory
    
    Args:
        folder: Path to image directory
        label: Class label (0 or 1)
    
    Returns:
        tuple: (X, y) arrays of images and labels
    """
    X, y = [], []
    folder = Path(folder)
    
    # Supported image formats
    exts = {".jpg", ".jpeg", ".png", ".bmp", ".webp"}
    files = [p for p in folder.rglob("*") if p.suffix.lower() in exts]
    
    for p in files:
        img = cv2.imread(str(p))
        if img is None:
            continue
        
        # Convert to grayscale
        img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
        
        # Resize to standard size
        img = cv2.resize(img, (IMG_SIZE, IMG_SIZE), 
                        interpolation=cv2.INTER_AREA)
        
        X.append(img)
        y.append(label)
    
    # Normalize to [0, 1] range
    X = np.array(X, dtype=np.float32) / 255.0
    X = X[..., np.newaxis]  # Add channel dimension (N, H, W, 1)
    y = np.array(y, dtype=np.int32)
    
    return X, y
```

#### Model Architecture

```python
def build_model():
    """
    Build CNN architecture for yawn detection
    
    Architecture:
        - Conv2D (16 filters, 3x3) + ReLU + MaxPool
        - Conv2D (32 filters, 3x3) + ReLU + MaxPool
        - Conv2D (64 filters, 3x3) + ReLU + MaxPool
        - Flatten
        - Dense (64) + ReLU + Dropout (0.3)
        - Dense (1) + Sigmoid (binary classification)
    
    Returns:
        Compiled Keras model
    """
    model = models.Sequential([
        layers.Input(shape=(IMG_SIZE, IMG_SIZE, 1)),
        layers.Conv2D(16, 3, activation="relu"),
        layers.MaxPool2D(),
        layers.Conv2D(32, 3, activation="relu"),
        layers.MaxPool2D(),
        layers.Conv2D(64, 3, activation="relu"),
        layers.MaxPool2D(),
        layers.Flatten(),
        layers.Dense(64, activation="relu"),
        layers.Dropout(0.3),
        layers.Dense(1, activation="sigmoid")  # Binary output
    ])
    
    model.compile(
        optimizer=tf.keras.optimizers.Adam(1e-3),
        loss="binary_crossentropy",
        metrics=["accuracy"]
    )
    
    return model
```

#### Training Process

```python
def main():
    # Load datasets
    X1, y1 = load_images(YAWN_DIR, 1)      # Yawn images (label=1)
    X0, y0 = load_images(NO_YAWN_DIR, 0)  # No-yawn images (label=0)
    
    # Combine and shuffle
    X = np.concatenate([X1, X0], axis=0)
    y = np.concatenate([y1, y0], axis=0)
    
    rng = np.random.default_rng(SEED)
    idx = np.arange(len(X))
    rng.shuffle(idx)
    X, y = X[idx], y[idx]
    
    # Split train/validation
    n_val = int(len(X) * VAL_SPLIT)
    X_val, y_val = X[:n_val], y[:n_val]
    X_train, y_train = X[n_val:], y[n_val:]
    
    # Build and train model
    model = build_model()
    model.summary()
    
    history = model.fit(
        X_train, y_train,
        validation_data=(X_val, y_val),
        epochs=EPOCHS,
        batch_size=BATCH_SIZE,
        verbose=1
    )
    
    # Save model
    model.save(str(OUT_MODEL))
    
    # Evaluate
    loss, acc = model.evaluate(X_val, y_val, verbose=0)
    print("Validation accuracy:", round(float(acc), 4))
```

---

## Utility Modules

### 4. blink_detector.py

**Purpose**: Standalone EAR-based blink detection for testing and validation.

#### Implementation

```python
def main():
    cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
    
    blink_count = 0
    closed_streak = 0
    
    with mp_face.FaceMesh(refine_landmarks=True, 
                          max_num_faces=1) as face_mesh:
        
        while True:
            ret, frame = cap.read()
            if not ret:
                break
            
            # Process frame
            h, w = frame.shape[:2]
            rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
            res = face_mesh.process(rgb)
            
            ear = 0.0
            if res.multi_face_landmarks:
                fl = res.multi_face_landmarks[0]
                
                # Calculate EAR
                left_pts = [landmark_to_xy(fl.landmark[i], w, h) 
                           for i in LEFT_EYE]
                right_pts = [landmark_to_xy(fl.landmark[i], w, h) 
                            for i in RIGHT_EYE]
                ear = (ear_from_landmarks(left_pts) + 
                       ear_from_landmarks(right_pts)) / 2.0
                
                # Detect blink
                if ear < EAR_THRESH:
                    closed_streak += 1
                else:
                    if closed_streak >= EAR_CONSEC_FRAMES:
                        blink_count += 1
                    closed_streak = 0
                
                # Display results
                cv2.putText(frame, f"EAR: {ear:.3f}", (20, 30), 
                           cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,255,0), 2)
                cv2.putText(frame, f"Blinks: {blink_count}", (20, 60), 
                           cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0,255,0), 2)
            
            cv2.imshow("Blink Detector", frame)
            if (cv2.waitKey(1) & 0xFF) == ord('q'):
                break
```

---

### 5. camera_test.py

**Purpose**: Verify webcam connectivity and frame capture.

```python
import cv2

# Test DirectShow backend (Windows)
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)

print("Camera opened:", cap.isOpened())

while True:
    ret, frame = cap.read()
    print("Frame received:", ret)
    
    if not ret:
        break
    
    cv2.imshow("Camera Test - Press Q to quit", frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

### 6. test_env.py

**Purpose**: Validate installation of required dependencies.

```python
import tensorflow as tf
import numpy as np
import cv2
from mtcnn import MTCNN

print("TensorFlow:", tf.__version__)
print("NumPy:", np.__version__)
print("OpenCV:", cv2.__version__)
print("MTCNN: OK")
```

---

### 7. test_keypoints.py

**Purpose**: Verify MTCNN keypoint detection functionality.

```python
from mtcnn import MTCNN
import cv2

detector = MTCNN()
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break
    
    # Detect faces and extract keypoints
    faces = detector.detect_faces(frame)
    for face in faces:
        print(face['keypoints'])  # Print all detected keypoints
    
    cv2.imshow("Keypoint Test", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## Key Algorithms Implementation

### PERCLOS Calculation

```python
# Sliding window implementation using deque
closed_queue = deque(maxlen=win_len)

# For each frame
if eyes_closed:
    closed_queue.append(1)
else:
    closed_queue.append(0)

# Calculate PERCLOS as percentage
perclos = float(sum(closed_queue)) / float(len(closed_queue))

# Trigger if threshold exceeded
if perclos >= PERCLOS_THRESH:
    drowsy = True
```

### Temporal Thresholding

```python
# Track consecutive frames
if eyes_closed:
    eye_closed_streak += 1
else:
    eye_closed_streak = 0

# Confirm sustained closure
if eye_closed_streak >= EAR_CONSEC_FRAMES:
    # Eyes definitively closed (not a blink)
    pass
```

### Multi-Modal Fusion Rule

```python
# Collect all indicators
high_perclos = (perclos >= PERCLOS_THRESH)
yawn_detected = (yawn_open_streak >= int(YAWN_MIN_SEC * fps))
head_down = (pitch > HEAD_PITCH_DOWN_THRESH)

# Fusion decision (adjustable logic)
drowsy = high_perclos and (yawn_detected or head_down)

# With hold time (reduce false positives)
if drowsy:
    if fatigue_start is None:
        fatigue_start = time.time()
    if (time.time() - fatigue_start) >= FATIGUE_HOLD_SEC:
        alert_on = True
else:
    fatigue_start = None
    alert_on = False
```

---

## Usage Instructions

### Running the Main Detector

```bash
# Basic detection (EAR + MAR + CNN + PnP)
python code/fatigue_detector.py

# Full system with GPIO and extended logging
python code/fatigue_detector_full.py
```

### Training the Yawn Model

```bash
# Ensure dataset directories are populated
# YAWN_DIR: images of yawning mouths
# NO_YAWN_DIR: images of closed/normal mouths

python code/train_yawn_model.py
```

### Testing Individual Components

```bash
# Test camera connection
python code/camera_test.py

# Test environment setup
python code/test_env.py

# Test blink detection only
python code/blink_detector.py

# Verify MTCNN keypoints
python code/test_keypoints.py
```

---

## Configuration and Tuning

### Threshold Adjustment Guidelines

**EAR Threshold**
- Default: 0.20
- Increase (0.22-0.25) for stricter detection
- Decrease (0.18-0.20) for more sensitive detection
- Test with different lighting conditions

**PERCLOS Settings**
- Window: 30 seconds (standard)
- Threshold: 0.40 (40% eye closure)
- Adjust based on driver baseline behavior

**MAR Threshold**
- Default: 0.60
- Camera distance and angle dependent
- Calibrate per deployment setup

**Head Pose Threshold**
- Pitch down: 15.0 degrees
- Adjust for different seating positions
- Consider vehicle type (truck vs sedan)

### Performance Optimization

**Frame Rate Management**
```python
# Reduce processing load
cap.set(cv2.CAP_PROP_FPS, 20)  # Lower FPS
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
```

**Model Inference Optimization**
```python
# TensorRT optimization (Jetson Nano)
# Use quantized models for faster inference
# Batch processing for multiple detections
```

---

## Error Handling

### Common Issues and Solutions

**Camera Not Opening**
```python
# Try different backends
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)  # Windows
cap = cv2.VideoCapture(0, cv2.CAP_V4L2)   # Linux
cap = cv2.VideoCapture(0)                  # Default

# Check if camera is in use by another application
# Close Zoom, Teams, Skype, etc.
```

**Model Not Found**
```python
# Verify model path
if not YAWN_MODEL_PATH.exists():
    print(f"ERROR: Model not found at {YAWN_MODEL_PATH}")
    print("Train model first: python code/train_yawn_model.py")
    return
```

**No Face Detected**
```python
# Improve lighting conditions
# Adjust MediaPipe confidence thresholds
mp_face_mesh.FaceMesh(
    min_detection_confidence=0.4,  # Lower for difficult conditions
    min_tracking_confidence=0.4
)
```

---

## Logging and Data Analysis

### CSV Log Format

```csv
time,EAR,MAR,PERCLOS,yawn_prob,yawn_event,pitch,yaw,roll,drowsy
1702831234.56,0.28,0.45,0.15,0.23,0,5.2,-2.1,1.3,0
1702831234.60,0.26,0.48,0.16,0.31,0,5.5,-2.0,1.2,0
```

### Log Analysis

```python
import pandas as pd

# Load session logs
df = pd.read_csv("logs/session_20251217_143000.csv")

# Analyze fatigue patterns
drowsy_duration = df[df['drowsy'] == 1].shape[0] / fps
avg_perclos = df['PERCLOS'].mean()
total_yawns = df['yawn_event'].sum()

print(f"Drowsy time: {drowsy_duration:.1f} seconds")
print(f"Average PERCLOS: {avg_perclos:.2f}")
print(f"Total yawns: {total_yawns}")
```

---

## Dependencies

### Required Packages

```
tensorflow>=2.10.0
opencv-python>=4.7.0
mediapipe>=0.10.0
numpy>=1.23.0
Jetson.GPIO  # Jetson Nano only
```

### Installation

```bash
pip install -r requirements.txt
```

---

## Performance Considerations

### Jetson Nano Optimization

- Use TensorRT for model optimization
- Enable GPU acceleration for TensorFlow
- Monitor thermal throttling
- Use power mode: `sudo nvpmodel -m 0` (MAXN)
- Increase swap space for stability

### Real-Time Processing

- Target frame rate: 20-30 FPS
- Inference time per frame: <50ms
- Total pipeline latency: <100ms
- CPU usage: <60% (optimized)

---

**For Installation Instructions**: See [[Installation Guide](https://claude.ai/chat/Installation-Guide)](Installation-Guide)  
**For [System Architecture](https://claude.ai/chat/System-Architecture)**: See [System Architecture](System-Architecture)  
**For Deployment**: See [Jetson Nano