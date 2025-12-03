# Installation Guide

Complete step-by-step guide for setting up the driver fatigue detection system on NVIDIA Jetson Nano.

## Prerequisites Checklist

- [ ] NVIDIA Jetson Nano (4GB model recommended)
- [ ] 128GB microSD card (Class 10, UHS-1)
- [ ] 5V 4A power supply with barrel jack
- [ ] USB keyboard and mouse
- [ ] HDMI monitor
- [ ] CSI camera module OR USB webcam
- [ ] Ethernet cable or WiFi adapter
- [ ] Host computer for initial setup

---

## Part 1: Jetson Nano Setup

### Step 1: Flash JetPack to microSD Card

**On your host computer:**

1. Download **Jetson Nano Developer Kit SD Card Image**:
```
   https://developer.nvidia.com/jetson-nano-sd-card-image
```
   Version: JetPack 4.6 (recommended)

2. Download and install **balenaEtcher**:
```
   https://www.balena.io/etcher/
```

3. Flash the image:
   - Insert microSD card into host computer
   - Open balenaEtcher
   - Select downloaded `.zip` file
   - Select your microSD card
   - Click "Flash!"
   - Wait for completion (~15 minutes)

### Step 2: First Boot Setup

1. Insert flashed microSD card into Jetson Nano
2. Connect monitor, keyboard, mouse
3. Connect power supply
4. Follow on-screen setup:
   - Accept NVIDIA license
   - Select language
   - Choose timezone
   - Create user account (remember credentials)
   - Select APP partition size (recommended: maximum)
   - Select nvpmodel mode: **MAXN** (maximum performance)

### Step 3: Initial Configuration

Open terminal (Ctrl+Alt+T) and run:
```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install essential tools
sudo apt-get install -y nano git wget curl

# Check CUDA installation
nvcc --version
# Should show: CUDA 10.2

# Check Python version
python3 --version
# Should show: Python 3.6.x

# Set Python3 as default
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 1
```

---

## Part 2: Install System Dependencies

### Step 1: Install Development Tools
```bash
# Install build essentials
sudo apt-get install -y build-essential cmake pkg-config

# Install image/video libraries
sudo apt-get install -y libjpeg-dev libpng-dev libtiff-dev
sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install -y libxvidcore-dev libx264-dev

# Install GTK for GUI
sudo apt-get install -y libgtk-3-dev

# Install optimization libraries
sudo apt-get install -y libatlas-base-dev gfortran

# Install HDF5 for model saving
sudo apt-get install -y libhdf5-serial-dev hdf5-tools
```

### Step 2: Install Python Development Tools
```bash
# Install pip
sudo apt-get install -y python3-pip python3-dev

# Upgrade pip
python3 -m pip install --upgrade pip

# Install virtualenv (optional but recommended)
sudo pip3 install virtualenv
```

---

## Part 3: Install OpenCV with CUDA

### Option A: Install Pre-built OpenCV (Faster)
```bash
# Install OpenCV from repository
sudo apt-get install -y python3-opencv

# Verify installation
python3 -c "import cv2; print(cv2.__version__)"
# Should show: 4.1.1 or higher
```

### Option B: Build OpenCV from Source (Better Performance)

**Warning:** This takes 3-4 hours on Jetson Nano
```bash
# Install dependencies
sudo apt-get install -y libopencv-dev

# Download OpenCV source
cd ~
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.5.0.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.5.0.zip

# Extract
unzip opencv.zip
unzip opencv_contrib.zip

# Build
cd opencv-4.5.0
mkdir build && cd build

cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-4.5.0/modules \
    -D WITH_CUDA=ON \
    -D WITH_CUDNN=ON \
    -D WITH_TRT=ON \
    -D CUDA_ARCH_BIN=5.3 \
    -D BUILD_opencv_python3=ON ..

# Compile (takes 3-4 hours)
make -j4
sudo make install
```

---

## Part 4: Install Python Libraries

### Step 1: Install TensorFlow
```bash
# Install TensorFlow for Jetson
sudo pip3 install --pre --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v46 tensorflow

# Verify
python3 -c "import tensorflow as tf; print(tf.__version__)"
```

### Step 2: Install Deep Learning Libraries
```bash
# Install Keras
sudo pip3 install keras==2.4.3

# Install PyTorch (optional)
wget https://nvidia.box.com/shared/static/p57jwntv436lfrd78inwl7iml6p13fzh.whl -O torch-1.8.0-cp36-cp36m-linux_aarch64.whl
sudo pip3 install torch-1.8.0-cp36-cp36m-linux_aarch64.whl

# Install torchvision
sudo pip3 install torchvision
```

### Step 3: Install MTCNN
```bash
# Install MTCNN for face detection
sudo pip3 install mtcnn

# Verify
python3 -c "from mtcnn import MTCNN; print('MTCNN installed successfully')"
```

### Step 4: Install Additional Libraries
```bash
# Install required packages
sudo pip3 install numpy scipy matplotlib
sudo pip3 install pillow scikit-learn scikit-image
sudo pip3 install imutils dlib

# Install Dlib (may take 20-30 minutes)
sudo pip3 install dlib

# Install other utilities
sudo pip3 install tqdm
```

---

## Part 5: Clone Project Repository
```bash
# Navigate to home directory
cd ~

# Clone the repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Navigate to project
cd YOUR_REPO_NAME

# Create directories if they don't exist
mkdir -p Data/mouth_closed_1
mkdir -p Data/mouth_closed_2
mkdir -p Data/mouth_open_1
mkdir -p Data/mouth_open_2
mkdir -p Results
mkdir -p Src/models
```

---

## Part 6: Camera Setup

### For CSI Camera
```bash
# Test CSI camera
gst-launch-1.0 nvarguscamerasrc ! 'video/x-raw(memory:NVMM),width=1280,height=720,framerate=30/1' ! nvoverlaysink

# If working, press Ctrl+C to stop
```

### For USB Webcam
```bash
# List video devices
ls /dev/video*

# Test USB camera
python3 Src/code/camera_test.py
```

**Camera Test Script** (`Src/code/camera_test.py`):
```python
import cv2

# For USB camera
cap = cv2.VideoCapture(0)

# For CSI camera, use:
# cap = cv2.VideoCapture("nvarguscamerasrc ! video/x-raw(memory:NVMM), width=1280, height=720, format=(string)NV12, framerate=(fraction)30/1 ! nvvidconv ! video/x-raw, format=(string)BGRx ! videoconvert ! video/x-raw, format=(string)BGR ! appsink", cv2.CAP_GSTREAMER)

while True:
    ret, frame = cap.read()
    if not ret:
        break
    cv2.imshow('Camera Test', frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
print("Camera test successful!")
```

---

## Part 7: Download Datasets
```bash
# Navigate to Data directory
cd ~/YOUR_REPO_NAME/Data

# Create dataset directories
mkdir -p eyes_dataset/closed
mkdir -p eyes_dataset/open
mkdir -p mouth_dataset/closed
mkdir -p mouth_dataset/open

# Download using kaggle API (optional)
# First install kaggle
pip3 install kaggle

# Setup Kaggle credentials (get from kaggle.com/account)
mkdir ~/.kaggle
# Upload kaggle.json to ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json

# Download eye dataset
kaggle datasets download -d kondapuramabhiteja/closed-vs-open-eyes
unzip closed-vs-open-eyes.zip -d eyes_dataset/

# Download mouth/yawn dataset
kaggle datasets download -d davidvazquezcic/yawn-dataset
unzip yawn-dataset.zip -d mouth_dataset/
```

---

## Part 8: Verify Installation

Create verification script:
```bash
nano ~/test_installation.py
```

Add this code:
```python
import sys

print("Testing installation...\n")

# Test Python
print(f"Python version: {sys.version}")

# Test NumPy
try:
    import numpy as np
    print(f"✓ NumPy {np.__version__}")
except:
    print("✗ NumPy not installed")

# Test OpenCV
try:
    import cv2
    print(f"✓ OpenCV {cv2.__version__}")
except:
    print("✗ OpenCV not installed")

# Test TensorFlow
try:
    import tensorflow as tf
    print(f"✓ TensorFlow {tf.__version__}")
except:
    print("✗ TensorFlow not installed")

# Test Keras
try:
    import keras
    print(f"✓ Keras {keras.__version__}")
except:
    print("✗ Keras not installed")

# Test MTCNN
try:
    from mtcnn import MTCNN
    print("✓ MTCNN installed")
except:
    print("✗ MTCNN not installed")

# Test Dlib
try:
    import dlib
    print("✓ Dlib installed")
except:
    print("✗ Dlib not installed")

# Test CUDA
try:
    print(f"✓ CUDA available: {tf.test.is_gpu_available()}")
except:
    print("✗ CUDA test failed")

print("\nInstallation check complete!")
```

Run verification:
```bash
python3 ~/test_installation.py
```

---

## Troubleshooting Installation Issues

### Issue: TensorFlow installation fails
```bash
# Try alternate method
sudo pip3 install tensorflow==2.4.1+nv21.6 --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v46
```

### Issue: Out of memory during compilation
```bash
# Increase swap space
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### Issue: Camera not detected
```bash
# Check permissions
sudo usermod -a -G video $USER
# Reboot required
sudo reboot
```

### Issue: CUDA not working
```bash
# Check CUDA path
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}

# Add to .bashrc
echo 'export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}' >> ~/.bashrc
```

---

## Next Steps

After successful installation:
1. Proceed to [[Dataset Information]] to prepare your data
2. Follow [[Model Training]] to train the models
3. Test the system using [[Testing & Results]]

---

## Support

If you encounter issues:
- Check [[Troubleshooting]] page
- Contact team members (see [[Home]])