# Dataset Information

Comprehensive guide to datasets used for training and testing the driver fatigue detection system.

## Overview

The system requires two primary datasets:
1. **Eye State Dataset** - For eye open/closed classification
2. **Mouth State Dataset** - For yawning detection

---

## Eye State Dataset

### Dataset 1: Closed vs Open Eyes Dataset

**Source:** [Kaggle - Closed vs Open Eyes](https://www.kaggle.com/datasets/kondapuramabhiteja/closed-vs-open-eyes)

**Description:**
- Binary classification dataset for eye state detection
- Contains grayscale eye region images
- Pre-cropped and aligned eye images

Image Format: PNG/JPG
Image Size: Variable (will be resized to 24x24)
Color: Grayscale
```

**Directory Structure:**
```
Data/eyes_dataset/
├── closed/
│   ├── img_001.png
│   ├── img_002.png
│   └── ...
└── open/
    ├── img_001.png
    ├── img_002.png
    └── ...
```

**Download Instructions:**
```bash
# Method 1: Using Kaggle API
cd ~/YOUR_REPO_NAME/Data
kaggle datasets download -d kondapuramabhiteja/closed-vs-open-eyes
unzip closed-vs-open-eyes.zip -d eyes_dataset/

# Method 2: Manual Download
# 1. Visit: https://www.kaggle.com/datasets/kondapuramabhiteja/closed-vs-open-eyes
# 2. Click "Download"
# 3. Extract to Data/eyes_dataset/
```

**Sample Images:**

| Closed Eyes | Open Eyes |
|-------------|-----------|
| ![Closed](closed_example.png) | ![Open](open_example.png) |

---

## Mouth State Dataset

### Dataset 2: Yawn Dataset

**Source:** [Kaggle - Yawn Dataset](https://www.kaggle.com/datasets/davidvazquezcic/yawn-dataset)

**Description:**
- Binary classification for yawning/non-yawning
- Contains facial images focusing on mouth region
- Real-world driving scenarios included

Image Format: PNG/JPG
Image Size: Variable (will be resized to 24x24)
Color: RGB (converted to Grayscale)
```

**Directory Structure:**
```
Data/mouth_dataset/
├── closed/
│   ├── mouth_closed_001.jpg
│   ├── mouth_closed_002.jpg
│   └── ...
└── open/
    ├── mouth_open_001.jpg
    ├── mouth_open_002.jpg
    └── ...
```

**Download Instructions:**
```bash
# Method 1: Using Kaggle API
cd ~/YOUR_REPO_NAME/Data
kaggle datasets download -d davidvazquezcic/yawn-dataset
unzip yawn-dataset.zip -d mouth_dataset/

# Method 2: Manual Download
# 1. Visit: https://www.kaggle.com/datasets/davidvazquezcic/yawn-dataset
# 2. Click "Download"
# 3. Extract to Data/mouth_dataset/
```

---

## Additional Dataset Options

### Alternative Eye Datasets
1. **CEW Dataset** - Closed Eyes in the Wild
2. **MRL Eye Dataset** - Media Research Lab Eye Dataset

### Alternative Mouth/Yawn Datasets
1. **YawDD** - Yawning Detection Dataset
2. **NTHU-DDD** - Driver Drowsiness Detection Dataset

---

## Dataset Preprocessing

### Step 1: Organize Dataset Structure
```bash
# Create proper directory structure
cd ~/YOUR_REPO_NAME/Data

# For eye dataset
mkdir -p eyes_dataset/closed
mkdir -p eyes_dataset/open

# For mouth dataset
mkdir -p mouth_dataset/closed
mkdir -p mouth_dataset/open
```

### Step 2: Data Preprocessing Script

Create `preprocess_data.py`:
```python
import cv2
import os
import numpy as np
from pathlib import Path

def preprocess_images(input_dir, output_dir, target_size=(24, 24)):
    """
    Preprocess images: resize, convert to grayscale, normalize
    """
    Path(output_dir).mkdir(parents=True, exist_ok=True)
    
    image_files = [f for f in os.listdir(input_dir) 
                   if f.endswith(('.jpg', '.jpeg', '.png'))]
    
    print(f"Processing {len(image_files)} images from {input_dir}")
    
    for idx, img_file in enumerate(image_files):
        try:
            # Read image
            img_path = os.path.join(input_dir, img_file)
            img = cv2.imread(img_path)
            
            # Convert to grayscale
            if len(img.shape) == 3:
                img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
            
            # Resize
            img = cv2.resize(img, target_size)
            
            # Normalize
            img = img / 255.0
            
            # Save
            output_path = os.path.join(output_dir, f"processed_{idx:04d}.png")
            cv2.imwrite(output_path, (img * 255).astype(np.uint8))
            
        except Exception as e:
            print(f"Error processing {img_file}: {e}")
    
    print(f"Preprocessing complete! Saved to {output_dir}")

# Preprocess eye dataset
preprocess_images('Data/eyes_dataset/closed', 'Data/processed/eyes/closed')
preprocess_images('Data/eyes_dataset/open', 'Data/processed/eyes/open')

# Preprocess mouth dataset
preprocess_images('Data/mouth_dataset/closed', 'Data/processed/mouth/closed')
preprocess_images('Data/mouth_dataset/open', 'Data/processed/mouth/open')
```

**Run preprocessing:**
```bash
python3 preprocess_data.py
```

---

## Data Augmentation

### Augmentation Techniques Applied
```python
from tensorflow.keras.preprocessing.image import ImageDataGenerator
 

# Example usage during training
train_generator = datagen.flow_from_directory(
    'Data/processed/eyes/',
    target_size=(24, 24),
    batch_size=32,
    class_mode='binary',
    color_mode='grayscale'
)
```

**Augmentation Benefits:**
- Increases dataset size by 3-5x
- Improves model generalization
- Reduces overfitting
- Handles varying lighting conditions

---

## Dataset Statistics

### Eye Dataset Statistics
```python
import numpy as np
import matplotlib.pyplot as plt

# After preprocessing
closed_eyes = len(os.listdir('Data/processed/eyes/closed'))
open_eyes = len(os.listdir('Data/processed/eyes/open'))

print(f"Closed Eyes: {closed_eyes}")
print(f"Open Eyes: {open_eyes}")
print(f"Total: {closed_eyes + open_eyes}")
print(f"Balance Ratio: {closed_eyes/open_eyes:.2f}")
```

### Mouth Dataset Statistics
```python
mouth_closed = len(os.listdir('Data/processed/mouth/closed'))
mouth_open = len(os.listdir('Data/processed/mouth/open'))

print(f"Mouth Closed: {mouth_closed}")
print(f"Mouth Open (Yawning): {mouth_open}")
print(f"Total: {mouth_closed + mouth_open}")
print(f"Balance Ratio: {mouth_closed/mouth_open:.2f}")
```

---

## Train/Validation/Test Split

### Recommended Split Ratio
```
Training Set:   70% (for model learning)
Validation Set: 15% (for hyperparameter tuning)
Test Set:       15% (for final evaluation)
```

### Split Script
```python
import shutil
import random
from pathlib import Path

def split_dataset(source_dir, train_ratio=0.7, val_ratio=0.15):
    """
    Split dataset into train/val/test sets
    """
    # Get all image files
    images = list(Path(source_dir).glob('*.png'))
    random.shuffle(images)
    
    # Calculate split indices
    train_split = int(len(images) * train_ratio)
    val_split = int(len(images) * (train_ratio + val_ratio))
    
    # Split
    train_images = images[:train_split]
    val_images = images[train_split:val_split]
    test_images = images[val_split:]
    
    # Create directories
    splits = {
        'train': train_images,
        'val': val_images,
        'test': test_images
    }
    
    for split_name, image_list in splits.items():
        split_dir = Path(source_dir).parent / split_name / Path(source_dir).name
        split_dir.mkdir(parents=True, exist_ok=True)
        
        for img in image_list:
            shutil.copy(img, split_dir / img.name)
    
    print(f"Split complete: Train={len(train_images)}, Val={len(val_images)}, Test={len(test_images)}")

# Split eye dataset
split_dataset('Data/processed/eyes/closed')
split_dataset('Data/processed/eyes/open')

# Split mouth dataset
split_dataset('Data/processed/mouth/closed')
split_dataset('Data/processed/mouth/open')
```

---

## Data Validation

### Check Dataset Integrity
```python
import cv2
import os

def validate_dataset(dataset_path):
    """
    Check for corrupted or invalid images
    """
    corrupted = []
    valid = 0
    
    for root, dirs, files in os.walk(dataset_path):
        for file in files:
            if file.endswith(('.png', '.jpg', '.jpeg')):
                img_path = os.path.join(root, file)
                try:
                    img = cv2.imread(img_path)
                    if img is None:
                        corrupted.append(img_path)
                    else:
                        valid += 1
                except:
                    corrupted.append(img_path)
    
    print(f"Valid images: {valid}")
    print(f"Corrupted images: {len(corrupted)}")
    
    if corrupted:
        print("Corrupted files:")
        for f in corrupted:
            print(f"  - {f}")
    
    return corrupted

# Validate datasets
print("Validating Eye Dataset...")
validate_dataset('Data/processed/eyes/')

print("\nValidating Mouth Dataset...")
validate_dataset('Data/processed/mouth/')
```

---

## Custom Dataset Creation (Optional)

### Collecting Your Own Data

## Dataset Best Practices

### Quality Guidelines

✅ **Good Dataset Characteristics:**
- Balanced class distribution (50/50 ratio)
- Diverse lighting conditions
- Multiple subjects (different ages, genders, ethnicities)
- Various head poses and angles
- Clear, focused images
- Consistent image quality

❌ **Avoid:**
- Heavily imbalanced datasets
- Blurry or low-resolution images
- Only single subject/lighting condition
- Duplicate images
- Corrupted files

## Next Steps

After preparing your datasets:
1. Proceed to [[Model Training]] to train CNN models
2. Use prepared data for training and validation
3. Evaluate on test set in [[Testing & Results]]

---

## Troubleshooting Dataset Issues

### Issue: Dataset download fails
```bash
# Check internet connection
ping google.com

# Try manual download from Kaggle website
# Ensure Kaggle API credentials are configured
ls ~/.kaggle/kaggle.json
```

### Issue: Insufficient storage
```bash
# Check available space
df -h

# Clean unnecessary files
sudo apt-get clean
sudo apt-get autoremove
```

### Issue: Imbalanced dataset
```python
# Use class weights during training
from sklearn.utils import class_weight

class_weights = class_weight.compute_class_weight(
    'balanced',
    classes=np.unique(y_train),
    y=y_train
)
```

---

## References

- [Kaggle Closed vs Open Eyes Dataset](https://www.kaggle.com/datasets/kondapuramabhiteja/closed-vs-open-eyes)
- [Kaggle Yawn Dataset](https://www.kaggle.com/datasets/davidvazquezcic/yawn-dataset)