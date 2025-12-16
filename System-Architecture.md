<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Architecture</h1>
<h2>Overview</h2>
<p>The Driver Fatigue Detection System follows a modular architecture designed for real-time processing on edge computing platforms. The system pipeline consists of multiple stages: video acquisition, face detection, feature extraction, fatigue metric calculation, multi-modal fusion, and alert generation.</p>
<h2>High-Level Architecture</h2>
<pre><code>┌─────────────────┐
│  Video Input    │
│  (Camera Feed)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  MTCNN Face     │
│  Detection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Facial Landmark│
│  Extraction     │
└────────┬────────┘
         │
         ├──────────────┬─────────────┐
         ▼              ▼             ▼
┌──────────────┐ ┌──────────┐ ┌─────────────┐
│ Eye Analysis │ │  Mouth   │ │ Head Pose   │
│   Module     │ │ Analysis │ │  Estimation │
└──────┬───────┘ └────┬─────┘ └──────┬──────┘
       │              │              │
       └──────────────┴──────────────┘
                      │
                      ▼
           ┌──────────────────┐
           │  Multi-Modal     │
           │  Fusion Engine   │
           └─────────┬────────┘
                     │
                     ▼
           ┌──────────────────┐
           │  Fatigue Decision│
           │  &amp; Alert System  │
           └──────────────────┘
</code></pre>
<h2>System Components</h2>
<h3>1. Video Acquisition Layer</h3>
<p><strong>Component</strong>: Camera Interface Module</p>
<p><strong>Functionality</strong>:</p>
<ul>
<li>Captures real-time video stream from CSI camera or USB webcam</li>
<li>Handles frame buffering and synchronization</li>
<li>Performs initial frame preprocessing (resizing, color space conversion)</li>
</ul>
<p><strong>Implementation</strong>:</p>
<ul>
<li>OpenCV VideoCapture for camera interfacing</li>
<li>Frame rate: 30 FPS (configurable)</li>
<li>Resolution: 640x480 (optimized for Jetson Nano)</li>
</ul>
<hr>
<h3>2. Face Detection &amp; Landmark Extraction</h3>
<p><strong>Component</strong>: MTCNN Detection Module</p>
<p><strong>Functionality</strong>:</p>
<ul>
<li>Detects human faces in video frames with bounding boxes</li>
<li>Extracts 68 facial landmarks (eyes, nose, mouth, jaw contours)</li>
<li>Handles multiple face detection (focuses on driver's face)</li>
</ul>
<p><strong>Key Features</strong>:</p>
<ul>
<li>Three-stage cascaded CNN architecture (P-Net, R-Net, O-Net)</li>
<li>High accuracy even with head rotation (±30° yaw/pitch)</li>
<li>Real-time performance on embedded hardware</li>
</ul>
<p><strong>Output</strong>:</p>
<ul>
<li>Face bounding box coordinates</li>
<li>68 facial landmark points (x, y coordinates)</li>
</ul>
<hr>
<h3>3. Feature Extraction &amp; Analysis Modules</h3>
<h4>3.1 Eye Analysis Module</h4>
<p><strong>Sub-Components</strong>:</p>
<ol>
<li><strong>Eye Region Extractor</strong>: Crops left and right eye regions using landmarks</li>
<li><strong>CNN Eye State Classifier</strong>: Deep learning model classifying eye state (open/closed)</li>
<li><strong>EAR Calculator</strong>: Computes Eye Aspect Ratio from geometric landmarks</li>
<li><strong>PERCLOS Monitor</strong>: Tracks percentage of eye closure over sliding time window</li>
</ol>
<p><strong>Metrics Generated</strong>:</p>
<ul>
<li>Eye Aspect Ratio (EAR): Real-time eye openness metric</li>
<li>Eye Closure Rate (ECR): Blink frequency per minute</li>
<li>PERCLOS: Percentage of time eyes closed (30-second window)</li>
</ul>
<p><strong>Fatigue Indicators</strong>:</p>
<ul>
<li>EAR &lt; 0.2 for &gt;2 seconds → Prolonged closure</li>
<li>PERCLOS &gt; 15% → Driver drowsiness</li>
<li>ECR &gt; 30 blinks/min → Excessive blinking (fatigue)</li>
</ul>
<h4>3.2 Mouth Analysis Module</h4>
<p><strong>Sub-Components</strong>:</p>
<ol>
<li><strong>Mouth Region Extractor</strong>: Crops mouth region from facial landmarks</li>
<li><strong>CNN Yawn Classifier</strong>: Classifies mouth state (yawn/no-yawn)</li>
<li><strong>MAR Calculator</strong>: Computes Mouth Aspect Ratio from landmarks</li>
</ol>
<p><strong>Metrics Generated</strong>:</p>
<ul>
<li>Mouth Aspect Ratio (MAR): Mouth opening metric</li>
<li>Mouth Opening Rate (MOR): Yawn frequency</li>
<li>Yawn Duration: Time mouth remains open</li>
</ul>
<p><strong>Fatigue Indicators</strong>:</p>
<ul>
<li>MAR &gt; 0.6 for &gt;3 seconds → Yawn detected</li>
<li>MOR &gt; 3 yawns/minute → Fatigue</li>
</ul>
<h4>3.3 Head Pose Estimation Module</h4>
<p><strong>Sub-Components</strong>:</p>
<ol>
<li><strong>3D Facial Model</strong>: 68-point 3D face model</li>
<li><strong>PnP Solver</strong>: Estimates 6DOF head pose from 2D-3D correspondences</li>
<li><strong>Head Non-Positive Face Rate (HNFR) Monitor</strong>: Tracks head orientation over time</li>
</ol>
<p><strong>Metrics Generated</strong>:</p>
<ul>
<li>Pitch: Head nodding (up/down)</li>
<li>Yaw: Head turning (left/right)</li>
<li>Roll: Head tilting (side-to-side)</li>
<li>HNFR: Percentage of time head deviates from frontal view</li>
</ul>
<p><strong>Fatigue Indicators</strong>:</p>
<ul>
<li>Pitch &lt; -20° (head down) → Nodding off</li>
<li>HNFR &gt; 40% → Distracted/drowsy</li>
</ul>
<hr>
<h3>4. Multi-Modal Fusion Engine</h3>
<p><strong>Component</strong>: Rule-Based Decision System</p>
<p><strong>Functionality</strong>:</p>
<ul>
<li>Integrates multiple fatigue indicators into a single decision</li>
<li>Applies weighted rules to reduce false positives</li>
<li>Maintains temporal context for robust detection</li>
</ul>
<p><strong>Fusion Logic</strong>:</p>
<pre><code>IF (PERCLOS &gt; 15% OR EAR &lt; 0.2 for &gt;2s) THEN
    eye_fatigue = TRUE

IF (MAR &gt; 0.6 for &gt;3s OR MOR &gt; 3/min) THEN
    mouth_fatigue = TRUE

IF (Pitch &lt; -20° OR HNFR &gt; 40%) THEN
    head_fatigue = TRUE

IF (eye_fatigue AND (mouth_fatigue OR head_fatigue)) THEN
    ALERT: HIGH FATIGUE
ELSE IF (eye_fatigue OR (mouth_fatigue AND head_fatigue)) THEN
    ALERT: MODERATE FATIGUE
</code></pre>
<p><strong>Temporal Smoothing</strong>:</p>
<ul>
<li>Uses sliding window (5-30 seconds) for metric aggregation</li>
<li>Frame-by-frame counting for sustained events</li>
<li>Hysteresis to prevent alert flickering</li>
</ul>
<hr>
<h3>5. Alert Generation &amp; Visualization</h3>
<p><strong>Component</strong>: User Interface Module</p>
<p><strong>Functionality</strong>:</p>
<ul>
<li>Real-time visualization of detection results</li>
<li>Visual and audio alerts for fatigue states</li>
<li>Logging of detection events for analysis</li>
</ul>
<p><strong>Alert Levels</strong>:</p>
<ul>
<li><strong>Normal</strong>: Green indicator, no alert</li>
<li><strong>Warning</strong>: Yellow indicator, soft beep</li>
<li><strong>Critical</strong>: Red indicator, loud alarm</li>
</ul>
<p><strong>Visualization</strong>:</p>
<ul>
<li>Live video feed with overlays</li>
<li>Facial landmarks rendering</li>
<li>Real-time metric values (EAR, MAR, head pose)</li>
<li>Fatigue status indicator</li>
</ul>
<hr>
<h2>Data Flow</h2>
<h3>Frame Processing Pipeline</h3>
<ol>
<li><strong>Frame Capture</strong> (10ms) → Raw BGR image from camera</li>
<li><strong>Face Detection</strong> (30ms) → MTCNN processes frame, outputs face box + landmarks</li>
<li><strong>Feature Extraction</strong> (20ms) → Crop eye/mouth regions</li>
<li><strong>CNN Inference</strong> (15ms) → Eye state + Yawn classification</li>
<li><strong>Metric Calculation</strong> (5ms) → Compute EAR, MAR, PERCLOS, head pose</li>
<li><strong>Fusion &amp; Decision</strong> (5ms) → Multi-modal fusion logic</li>
<li><strong>Visualization</strong> (10ms) → Render results on frame</li>
<li><strong>Total Latency</strong>: ~95ms (≈10 FPS effective processing)</li>
</ol>
<hr>
<h2>Hardware Deployment Architecture</h2>
<h3>NVIDIA Jetson Nano Configuration</h3>
<p><strong>Processing Units</strong>:</p>
<ul>
<li><strong>CPU</strong>: Quad-core ARM Cortex-A57 @ 1.43 GHz (preprocessing, I/O)</li>
<li><strong>GPU</strong>: 128-core NVIDIA Maxwell (deep learning inference)</li>
<li><strong>Memory</strong>: 4GB LPDDR4 (shared between CPU/GPU)</li>
</ul>
<p><strong>Optimization Strategies</strong>:</p>
<ul>
<li><strong>TensorRT</strong>: Optimized inference for CNN models (2-3x speedup)</li>
<li><strong>CUDA</strong>: GPU-accelerated OpenCV operations</li>
<li><strong>Model Quantization</strong>: FP16 precision for faster inference</li>
<li><strong>Frame Skipping</strong>: Process every 2nd frame if latency exceeds threshold</li>
</ul>
<p><strong>Power Management</strong>:</p>
<ul>
<li>Default mode: 10W power budget</li>
<li>High-performance mode: 15W (all cores active)</li>
</ul>
<hr>
<h2>Software Stack</h2>
<h3>Technology Layers</h3>
<pre><code>┌─────────────────────────────────────┐
│     Application Layer               │
│  (Python Detection Scripts)         │
├─────────────────────────────────────┤
│     Framework Layer                 │
│  TensorFlow/Keras, OpenCV, dlib     │
├─────────────────────────────────────┤
│     Acceleration Layer              │
│  CUDA 10.2, cuDNN 8.0, TensorRT 7.1 │
├─────────────────────────────────────┤
│     Operating System                │
│  Ubuntu 18.04 (JetPack SDK 4.6)     │
├─────────────────────────────────────┤
│     Hardware Layer                  │
│  NVIDIA Jetson Nano (4GB)           │
└─────────────────────────────────────┘
</code></pre>
<h3>Key Dependencies</h3>
<ul>
<li><strong>Python</strong>: 3.6+</li>
<li><strong>TensorFlow</strong>: 2.x (GPU-enabled)</li>
<li><strong>OpenCV</strong>: 4.5+ (CUDA-enabled)</li>
<li><strong>NumPy</strong>: Array operations</li>
<li><strong>SciPy</strong>: Spatial calculations</li>
<li><strong>Matplotlib</strong>: Visualization (optional)</li>
</ul>
<hr>
<h2>Model Architecture Details</h2>
<h3>Eye State CNN</h3>
<pre><code>Input: 24x24 grayscale eye image
│
├─ Conv2D (32 filters, 3x3) + ReLU + MaxPool (2x2)
├─ Conv2D (64 filters, 3x3) + ReLU + MaxPool (2x2)
├─ Flatten
├─ Dense (128) + ReLU + Dropout (0.5)
└─ Dense (2) + Softmax → [Open, Closed]

Parameters: ~150K
Accuracy: 96.2% on validation set
</code></pre>
<h3>Yawn Detection CNN</h3>
<pre><code>Input: 48x48 grayscale mouth image
│
├─ Conv2D (32 filters, 3x3) + ReLU + MaxPool (2x2)
├─ Conv2D (64 filters, 3x3) + ReLU + MaxPool (2x2)
├─ Conv2D (128 filters, 3x3) + ReLU + MaxPool (2x2)
├─ Flatten
├─ Dense (256) + ReLU + Dropout (0.5)
└─ Dense (2) + Softmax → [Yawn, No-Yawn]

Parameters: ~450K
Accuracy: 93.8% on validation set
</code></pre>
<hr>
<h2>Performance Characteristics</h2>
<h3>Latency Breakdown (Jetson Nano)</h3>

Component | Time (ms) | % Total
-- | -- | --
Frame Capture | 10 | 10.5%
MTCNN Detection | 30 | 31.6%
Feature Extraction | 20 | 21.1%
CNN Inference | 15 | 15.8%
Metric Calculation | 5 | 5.3%
Fusion Logic | 5 | 5.3%
Visualization | 10 | 10.5%
Total | 95 | 100%


<h3>Resource Utilization</h3>
<ul>
<li><strong>CPU Usage</strong>: 60-70% (4 cores)</li>
<li><strong>GPU Usage</strong>: 80-90%</li>
<li><strong>Memory</strong>: 2.5-3GB</li>
<li><strong>Power</strong>: 8-10W (default mode)</li>
</ul>
<hr>
<h2>System Configuration Parameters</h2>
<h3>Detection Thresholds (Configurable)</h3>
<pre><code class="language-python"># Eye Analysis
EAR_THRESHOLD = 0.2          # Below this = eye closed
EYE_CLOSURE_FRAMES = 60      # 2 seconds at 30 FPS
PERCLOS_WINDOW = 900         # 30 second window
PERCLOS_THRESHOLD = 0.15     # 15% closure

# Mouth Analysis
MAR_THRESHOLD = 0.6          # Above this = yawn
YAWN_FRAMES = 90             # 3 seconds at 30 FPS
MOR_THRESHOLD = 3            # 3 yawns per minute

# Head Pose
HEAD_PITCH_THRESHOLD = -20   # Degrees (head down)
HNFR_THRESHOLD = 0.40        # 40% non-frontal time
</code></pre>
<hr>
<h2>Scalability &amp; Extensions</h2>
<h3>Current Limitations</h3>
<ul>
<li>Single driver monitoring</li>
<li>Requires visible light conditions</li>
<li>Fixed camera position</li>
<li>No speed-based threshold adjustment</li>
</ul>
<h3>Planned Enhancements</h3>
<ol>
<li><strong>Multi-Driver Support</strong>: Face recognition for driver identification</li>
<li><strong>Night Vision</strong>: Integration with IR/thermal cameras</li>
<li><strong>Vehicle Integration</strong>: CAN bus connection for speed data</li>
<li><strong>Cloud Analytics</strong>: Remote monitoring dashboard</li>
<li><strong>Adaptive Thresholds</strong>: Personalized fatigue profiles</li>
</ol>
<hr>
<h2>Security &amp; Privacy Considerations</h2>
<h3>Data Handling</h3>
<ul>
<li><strong>Processing</strong>: All detection performed locally on device</li>
<li><strong>Storage</strong>: No video recording; only metrics logged</li>
<li><strong>Transmission</strong>: Optional telemetry (configurable)</li>
</ul>
<h3>Privacy Safeguards</h3>
<ul>
<li>No facial recognition or identity storage</li>
<li>Anonymized metric logging</li>
<li>User consent for data collection</li>
</ul>
<hr>
<h2>References</h2>
<ol>
<li>Zhang, K., et al. "Joint face detection and alignment using multitask cascaded convolutional networks." IEEE Signal Processing Letters, 2016.</li>
<li>Soukupová, T., &amp; Čech, J. "Real-time eye blink detection using facial landmarks." 21st Computer Vision Winter Workshop, 2016.</li>
<li>Jia, H., Xiao, Z., &amp; Ji, P. "Fatigue driving detection based on deep learning and multi-index fusion." IEEE Access, 2021.</li>
</ol>
<hr>
<h2>Contact</h2>
<p>For technical inquiries about the system architecture:</p>
<ul>
<li><strong>Haida Asif</strong>: hasif.bee22seecs@seecs.edu.pk</li>
<li><strong>Aleesha Waqar</strong>: awaqar.bee22seecs@seecs.edu.pk</li>
<li><strong>Ayesha Nahman</strong>: anahman.bee22seecs@seecs.edu.pk</li>
</ul>
<p><strong>Course</strong>: CS-477 Computer Vision (Fall 2025)<br>
<strong>Instructor</strong>: Dr. Tauseef ur Rehman<br>
<strong>Institution</strong>: NUST SEECS</p>
<hr>
<p><em>Last Updated: December 2025</em></p></body></html><!--EndFragment-->
</body>
</html>