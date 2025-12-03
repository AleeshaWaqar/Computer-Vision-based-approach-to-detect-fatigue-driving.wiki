# Code Documentation

## Overview

This page provides detailed documentation for all Python scripts in the Driver Fatigue Detection System. Each script's purpose, functions, and implementation details are explained below.

---

## Table of Contents

1. [camera_test.py](#camera_testpy)
2. [fatigue_detector.py](#fatigue_detectorpy)
3. [test_keypoints.py](#test_keypointspy)
4. [train_yawn_model.py](#train_yawn_modelpy)
5. [blink_detector.py](#blink_detectorpy)

---

## camera_test.py

### Purpose
Simple camera test script to verify webcam connectivity and OpenCV functionality.

### Dependencies
```python
import cv2
```

### Implementation

```python
import cv2

# Try all Windows webcam backends
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)

print("Camera opened:", cap.isOpened())

while True:
    ret, frame = cap.read()
    print("Frame:", ret)

    if not ret:
        break

    cv2.imshow("TEST CAMERA - press Q to close", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### Key Features
- Uses `cv2.CAP_DSHOW` backend for Windows webcam access
- Prints camera status and frame capture status
- Displays live camera feed
- Press 'q' to quit

### Usage
```bash
python camera_test.py
```

---

## fatigue_detector.py

### Purpose
Main fatigue detection system combining eye closure detection and yawning detection using trained models.

### Dependencies
```python
import cv2
import numpy as np
from mtcnn import MTCNN
from tensorflow.keras.models import load_model
```

### Model Loading

```python
# Load models
eye_model = load_model(r"C:\Users\asus\Desktop\fatigue\models\eye_model.h5")
yawn_model = load_model(r"C:\Users\asus\Desktop\fatigue\models\mouth_model.h5")

detector = MTCNN()
```

### Functions

#### `crop_eye(frame, point, size=30)`

Extracts and preprocesses eye region from frame.

**Parameters:**
- `frame`: Input video frame
- `point`: Eye keypoint coordinates (x, y)
- `size`: Region size around eye (default: 30 pixels)

**Returns:**
- Preprocessed 24x24 grayscale eye region or `None`

**Implementation:**
```python
def crop_eye(frame, point, size=30):
    x, y = point
    h, w = frame.shape[:2]

    x1 = max(0, x - size)
    y1 = max(0, y - size)
    x2 = min(w, x + size)
    y2 = min(h, y + size)

    region = frame[y1:y2, x1:x2]

    if region.size == 0:
        return None

    region = cv2.resize(region, (24, 24))
    region = cv2.cvtColor(region, cv2.COLOR_BGR2GRAY)
    region = region.reshape(1, 24, 24, 1) / 255.0
    return region
```

#### `crop_mouth(frame, mouth_left, mouth_right)`

Extracts and preprocesses mouth region from frame for yawn detection.

**Parameters:**
- `frame`: Input video frame
- `mouth_left`: Left mouth corner coordinates
- `mouth_right`: Right mouth corner coordinates

**Returns:**
- Preprocessed 24x24 grayscale mouth region or `None`

**Implementation:**
```python
def crop_mouth(frame, mouth_left, mouth_right):
    x1, y1 = mouth_left
    x2, y2 = mouth_right

    # Expand region a bit
    x_min = min(x1, x2) - 20
    x_max = max(x1, x2) + 20
    y_min = min(y1, y2) - 10
    y_max = max(y1, y2) + 30

    h, w = frame.shape[:2]
    x_min = max(0, x_min)
    y_min = max(0, y_min)
    x_max = min(w, x_max)
    y_max = min(h, y_max)

    mouth = frame[y_min:y_max, x_min:x_max]

    if mouth.size == 0:
        return None

    mouth = cv2.resize(mouth, (24, 24))
    mouth = cv2.cvtColor(mouth, cv2.COLOR_BGR2GRAY)
    mouth = mouth.astype("float32") / 255.0
    mouth = mouth.reshape(1, 24, 24, 1)
    return mouth
```

### Main Detection Loop

```python
print("Webcam opened. Starting fatigue + yawn detector...")

cap = cv2.VideoCapture(0)
eye_closed_frames = 0

while True:
    ret, frame = cap.read()
    if not ret:
        break

    faces = detector.detect_faces(frame)

    for face in faces:
        key = face['keypoints']

        # ----- EYE DETECTION -----
        left_eye = crop_eye(frame, key['left_eye'])
        right_eye = crop_eye(frame, key['right_eye'])

        if left_eye is not None and right_eye is not None:
            left_pred = np.argmax(eye_model.predict(left_eye)[0])
            right_pred = np.argmax(eye_model.predict(right_eye)[0])

            if left_pred == 0 and right_pred == 0:
                eye_closed_frames += 1
                cv2.putText(frame, "Eyes CLOSED", (30, 40),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 2)
            else:
                eye_closed_frames = 0
                cv2.putText(frame, "Eyes OPEN", (30, 40),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)

        # ----- MOUTH / YAWN DETECTION -----
        mouth = crop_mouth(frame, key['mouth_left'], key['mouth_right'])

        if mouth is not None:
            prob = float(yawn_model.predict(mouth)[0][0])

            if prob > 0.5:
                cv2.putText(frame, "YAWNING", (30, 80),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 2)
            else:
                cv2.putText(frame, "Mouth closed", (30, 80),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 255), 2)

        # ----- DROWSINESS CONDITION -----
        if eye_closed_frames > 15:
            cv2.putText(frame, "DROWSY!", (30, 120),
                        cv2.FONT_HERSHEY_SIMPLEX, 1.3, (0, 0, 255), 3)

    cv2.imshow("Fatigue Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### Detection Logic

**Eye State Detection:**
- Prediction `0` = Eyes Closed
- Prediction `1` = Eyes Open
- Both eyes must be closed to increment counter
- Counter resets when eyes open

**Drowsiness Alert:**
- Triggers when `eye_closed_frames > 15`
- Displays "DROWSY!" warning in red

**Yawning Detection:**
- Uses sigmoid activation (probability output)
- Threshold: `prob > 0.5` indicates yawning

### Usage
```bash
python fatigue_detector.py
```

---

## test_keypoints.py

### Purpose
Debug script to verify MTCNN facial keypoint detection.

### Dependencies
```python
from mtcnn import MTCNN
import cv2
```

### Implementation

```python
from mtcnn import MTCNN
import cv2

detector = MTCNN()
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break
    
    faces = detector.detect_faces(frame)
    for face in faces:
        print(face['keypoints'])  # PRINT ALL KEYPOINTS

    cv2.imshow("Test", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### Output
Prints keypoint dictionary containing:
- `left_eye`: (x, y) coordinates
- `right_eye`: (x, y) coordinates
- `nose`: (x, y) coordinates
- `mouth_left`: (x, y) coordinates
- `mouth_right`: (x, y) coordinates

### Usage
```bash
python test_keypoints.py
```

---

## train_yawn_model.py

### Purpose
Training script for the yawn detection model using custom dataset.

### Dependencies
```python
import os
import cv2
import numpy as np
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense
from sklearn.model_selection import train_test_split
```

### Configuration

```python
# Correct dataset paths
YAWN_DIR = r"C:\Users\asus\Documents\mouth\yawn"
NOYAWN_DIR = r"C:\Users\asus\Documents\mouth\no yawn"

MODEL_PATH = r"C:\Users\asus\Desktop\fatigue\models\mouth_model.h5"

IMG_SIZE = 24  # <<< IMPORTANT: 24x24 GRAYSCALE
```

### Functions

#### `load(folder, label)`

Loads and preprocesses images from a directory.

**Parameters:**
- `folder`: Path to image directory
- `label`: Class label (0 or 1)

**Returns:**
- `X`: List of preprocessed images
- `y`: List of labels

**Implementation:**
```python
def load(folder, label):
    X, y = [], []
    for file in os.listdir(folder):
        path = os.path.join(folder, file)
        img = cv2.imread(path)
        if img is None:
            continue

        img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
        img = cv2.resize(img, (IMG_SIZE, IMG_SIZE))
        img = img.reshape(IMG_SIZE, IMG_SIZE, 1)

        X.append(img)
        y.append(label)
    return X, y
```

### Data Loading

```python
print("Loading images...")

X1, y1 = load(YAWN_DIR, 1)
X0, y0 = load(NOYAWN_DIR, 0)

X = np.array(X1 + X0, dtype="float32") / 255.0
y = np.array(y1 + y0)

print("Total images:", X.shape[0])

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, shuffle=True
)
```

### Model Architecture

```python
model = Sequential([
    Conv2D(32, (3,3), activation="relu", input_shape=(IMG_SIZE, IMG_SIZE, 1)),
    MaxPooling2D(2,2),
    Conv2D(64, (3,3), activation="relu"),
    MaxPooling2D(2,2),
    Flatten(),
    Dense(64, activation="relu"),
    Dense(1, activation="sigmoid")
])

model.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"])
```

**Architecture Details:**
- Input: 24x24x1 grayscale images
- Conv2D layer: 32 filters, 3x3 kernel
- MaxPooling2D: 2x2
- Conv2D layer: 64 filters, 3x3 kernel
- MaxPooling2D: 2x2
- Flatten layer
- Dense layer: 64 units, ReLU activation
- Output layer: 1 unit, Sigmoid activation (binary classification)

### Training

```python
print("Training...")
model.fit(X_train, y_train, epochs=8, validation_split=0.2, batch_size=32)

print("Evaluating...")
loss, acc = model.evaluate(X_test, y_test, verbose=0)
print(f"Test accuracy: {acc:.4f}")

print("Saving...")
model.save(MODEL_PATH)
print("Saved new mouth model at:", MODEL_PATH)
```

**Training Parameters:**
- Epochs: 8
- Validation split: 20%
- Batch size: 32
- Optimizer: Adam
- Loss function: Binary crossentropy

### Usage
```bash
python train_yawn_model.py
```

---

## blink_detector.py

### Purpose
Simplified eye blink and drowsiness detection using MTCNN and trained eye model.

### Dependencies
```python
import os
import cv2
import numpy as np
from mtcnn import MTCNN
from tensorflow.keras.models import load_model
```

### Initialization

```python
print("SCRIPT STARTED")

# NOTE: blink_detector.py is inside the 'code' folder
# and eye_model.h5 is inside the 'models' folder at the SAME LEVEL as 'code'
# so we go one level up: ../models/eye_model.h5
model = load_model("models/eye_model.h5")
print("MODEL LOADED")

detector = MTCNN()
print("MTCNN LOADED")
```

### Functions

#### `crop_eye(frame, point)`

Extracts and preprocesses eye region from frame.

**Parameters:**
- `frame`: Input video frame
- `point`: Eye keypoint coordinates (x, y)

**Returns:**
- Preprocessed 24x24 grayscale eye region or `None`

**Implementation:**
```python
def crop_eye(frame, point):
    x, y = point
    h, w = frame.shape[:2]
    size = 30

    x1, y1 = max(0, x - size), max(0, y - size)
    x2, y2 = min(w, x + size), min(h, y + size)

    eye = frame[y1:y2, x1:x2]
    if eye is None or eye.size == 0:
        return None

    eye = cv2.resize(eye, (24, 24))
    eye = cv2.cvtColor(eye, cv2.COLOR_BGR2GRAY)
    eye = eye.reshape(1, 24, 24, 1) / 255.0
    return eye
```

### Main Detection Loop

```python
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("ERROR: Cannot open webcam")
    exit()

print("WEBCAM OPENED")
closed_frames = 0

while True:
    ret, frame = cap.read()
    if not ret:
        print("ERROR: Cannot read frame")
        break

    rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    faces = detector.detect_faces(rgb)

    if faces:
        kp = faces[0]['keypoints']
        left_eye_pt = kp['left_eye']
        right_eye_pt = kp['right_eye']

        left_eye = crop_eye(frame, left_eye_pt)
        right_eye = crop_eye(frame, right_eye_pt)

        if left_eye is not None and right_eye is not None:
            left_pred = np.argmax(model.predict(left_eye)[0])
            right_pred = np.argmax(model.predict(right_eye)[0])

            if left_pred == 0 and right_pred == 0:
                closed_frames += 1
                cv2.putText(frame, "EYES CLOSED", (30, 40),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 2)
            else:
                closed_frames = 0
                cv2.putText(frame, "EYES OPEN", (30, 40),
                            cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)

            if closed_frames > 15:
                cv2.putText(frame, "DROWSY!", (30, 80),
                            cv2.FONT_HERSHEY_SIMPLEX, 1.2, (0, 0, 255), 3)

    cv2.imshow("Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
print("SCRIPT ENDED")
```

### Detection Logic

**Eye State Classification:**
- Class 0 = Eyes Closed
- Class 1 = Eyes Open
- Uses `np.argmax()` for classification

**Drowsiness Detection:**
- Tracks consecutive closed frames
- Alert triggers when `closed_frames > 15`

**Frame Processing:**
- Converts BGR to RGB for MTCNN
- Processes only first detected face
- Error handling for webcam failures

### Usage
```bash
python blink_detector.py
```

---

## Common Parameters and Constants

### Image Preprocessing
- **Input size:** 24x24 pixels
- **Color space:** Grayscale (1 channel)
- **Normalization:** Pixel values divided by 255.0
- **Data type:** float32

### Detection Thresholds
- **Eye closure threshold:** 15 consecutive frames
- **Yawn probability threshold:** 0.5

### Model Predictions
- **Eye model:** Binary classification (0 = closed, 1 = open)
- **Yawn model:** Binary classification with sigmoid output (0-1 probability)

### Webcam Settings
- **Camera index:** 0 (default camera)
- **Backend (Windows):** cv2.CAP_DSHOW
- **Exit key:** 'q'

---

## File Structure

```
fatigue/
├── models/
│   ├── eye_model.h5
│   └── mouth_model.h5
├── code/
│   ├── camera_test.py
│   ├── fatigue_detector.py
│   ├── test_keypoints.py
│   ├── train_yawn_model.py
│   └── blink_detector.py
└── dataset/
    └── mouth/
        ├── yawn/
        └── no yawn/
```

---

## Related Wiki Pages

- [[Home]] - Project overview
- [[System Architecture]] - System design and components
- [[Installation Guide]] - Setup instructions
- [[Literature Review]] - Research background
- [[Model Training]] - Training procedures and datasets
- [[Results & Analysis]] - Performance evaluation

---
 