<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Literature Review</h1>
<h2>Overview</h2>
<p>This literature review establishes the theoretical and technical foundation for implementing a real-time driver fatigue detection system on the NVIDIA Jetson Nano platform. The review examines current state-of-the-art approaches in fatigue detection, embedded deep learning implementations, and multi-index fusion strategies.</p>
<hr>
<h2>Background</h2>
<p>Driver fatigue represents a significant contributor to road traffic accidents worldwide. Statistics indicate that fatigue-related incidents account for approximately 20% of fatal crashes annually. The transitional state between wakefulness and sleep severely impairs driver reaction time and decision-making capabilities, making early detection essential for accident prevention.</p>
<p>Traditional fatigue detection methods rely on physiological sensors or vehicle behavior monitoring. These approaches suffer from invasiveness, driver discomfort, or indirect measurement limitations. Computer vision-based techniques offer non-invasive alternatives through continuous facial feature monitoring. However, real-time implementation of deep learning models presents computational challenges, particularly for in-vehicle embedded systems.</p>
<hr>
<h2>Detection Methodologies</h2>
<h3>1. Physiological Signal-Based Methods</h3>
<p><strong>Description:</strong> Utilize biometric sensors to measure internal body signals.</p>
<p><strong>Key Signals:</strong></p>
<ul>
<li><strong>Electroencephalogram (EEG)</strong> - Brain activity monitoring</li>
<li><strong>Electrocardiogram (ECG)</strong> - Heart activity patterns</li>
<li><strong>Electromyogram (EMG)</strong> - Muscle activity measurement</li>
</ul>
<p><strong>Advantages:</strong></p>
<ul>
<li>High detection accuracy</li>
<li>Direct measurement of physiological state</li>
</ul>
<p><strong>Limitations:</strong></p>
<ul>
<li>Invasive sensor placement required</li>
<li>Restricts driver mobility</li>
<li>High implementation complexity</li>
<li>Driver discomfort</li>
<li>Not practical for everyday driving scenarios</li>
</ul>
<h3>2. Vehicle Behavior-Based Methods</h3>
<p><strong>Description:</strong> Monitor driving patterns and vehicle dynamics to infer driver state.</p>
<p><strong>Monitored Parameters:</strong></p>
<ul>
<li>Steering wheel angle variations</li>
<li>Lane departure patterns</li>
<li>Acceleration/deceleration patterns</li>
<li>Brake application frequency</li>
</ul>
<p><strong>Advantages:</strong></p>
<ul>
<li>Non-invasive implementation</li>
<li>No additional driver equipment needed</li>
<li>Can be integrated with existing vehicle sensors</li>
</ul>
<p><strong>Limitations:</strong></p>
<ul>
<li><strong>Delayed response</strong> - Fatigue manifestations in driving behavior occur after cognitive impairment onset</li>
<li>Indirect measurement of actual fatigue state</li>
<li>Influenced by external factors (road conditions, traffic, weather)</li>
<li>Cannot distinguish between fatigue and distraction</li>
</ul>
<h3>3. Behavioral Parameter-Based Methods</h3>
<p><strong>Description:</strong> Analyze facial features and behaviors using computer vision technology.</p>
<p><strong>Monitored Features:</strong></p>
<ul>
<li>Eye closure patterns (blink rate and duration)</li>
<li>Yawning frequency and duration</li>
<li>Head pose variations (nodding, tilting)</li>
<li>Facial expressions and micro-expressions</li>
</ul>
<p><strong>Advantages:</strong></p>
<ul>
<li>Non-invasive monitoring</li>
<li>Real-time detection capability</li>
<li>Direct observation of fatigue symptoms</li>
<li>Cost-effective with standard cameras</li>
<li>Suitable for embedded deployment</li>
</ul>
<p><strong>Current Focus:</strong> Deep learning approaches have significantly enhanced the accuracy and reliability of behavioral parameter methods, making them the preferred approach for modern fatigue detection systems.</p>
<hr>
<h2>Deep Learning Architectures</h2>
<h3>Convolutional Neural Networks (CNN)</h3>
<p>CNNs have demonstrated substantial improvements in facial feature detection and classification for fatigue monitoring. Recent implementations show superior performance compared to traditional machine learning methods.</p>
<p><strong>Key Applications:</strong></p>
<ul>
<li>Facial detection and recognition</li>
<li>Eye state classification (open/closed/drowsy)</li>
<li>Yawning detection and classification</li>
<li>Robust feature extraction under varying conditions</li>
</ul>
<p><strong>Advantages:</strong></p>
<ul>
<li>Automatic feature learning</li>
<li>High accuracy in image classification</li>
<li>Robust to variations in lighting and pose</li>
</ul>
<h3>Recurrent Neural Networks (RNN)</h3>
<p>RNNs excel at temporal sequence analysis, making them suitable for tracking fatigue patterns over time.</p>
<p><strong>Key Applications:</strong></p>
<ul>
<li>Temporal pattern recognition across video frames</li>
<li>Sequential facial image analysis</li>
<li>Long-term behavior monitoring</li>
<li>Context-aware fatigue prediction</li>
</ul>
<p><strong>Advantages:</strong></p>
<ul>
<li>Captures temporal dependencies</li>
<li>Reduces false positives through sequence analysis</li>
<li>Better understanding of fatigue progression</li>
</ul>
<h3>Hybrid Architectures (CNN + RNN/LSTM)</h3>
<p>Combining CNN and RNN architectures leverages both spatial and temporal feature analysis for enhanced detection accuracy.</p>
<p><strong>Architecture Benefits:</strong></p>
<ul>
<li>Spatial feature extraction through CNN layers</li>
<li>Temporal pattern recognition through RNN/LSTM layers</li>
<li>Improved robustness and accuracy</li>
<li>Better handling of sequential video data</li>
</ul>
<hr>
<h2>State-of-the-Art Implementations</h2>
<h3>Eye State Recognition</h3>
<p>Eye closure patterns are one of the most reliable indicators of driver fatigue. The PERCLOS (Percentage of Eye Closure) metric is widely used in research.</p>
<h4>Notable Implementations:</h4>
<p><strong>Saurav et al. - Dual CNN Ensemble</strong></p>
<ul>
<li>Achieved <strong>97.56% accuracy</strong> on CEW dataset</li>
<li>Achieved <strong>98.98% accuracy</strong> on MRL dataset</li>
<li>Lightweight design enabling real-time processing</li>
<li>Optimized for resource-constrained platforms</li>
</ul>
<p><strong>De Lima Medeiros et al. - Advanced CV Detector</strong></p>
<ul>
<li>Face recognition and Region of Interest (ROI) extraction</li>
<li>Combined CNN and SVM models for classification</li>
<li>Trained on custom YouTube Eye State Classification (YEC) dataset</li>
<li>Derived from AVSpeech collection</li>
<li>Real-time blink detection capability</li>
</ul>
<p><strong>Key Metrics:</strong></p>
<ul>
<li>Blink frequency and duration</li>
<li>Eye closure duration (PERCLOS)</li>
<li>Eye Aspect Ratio (EAR)</li>
</ul>
<hr>
<h3>Yawning Detection</h3>
<p><strong>Challenge:</strong> Distinguishing yawning from similar behaviors such as speaking, laughing, or singing.</p>
<h4>Notable Implementations:</h4>
<p><strong>Savaş et al. - CNN-Based Classification</strong></p>
<ul>
<li>Achieved <strong>99.35% accuracy</strong> across multiple datasets:
<ul>
<li>YawDD dataset</li>
<li>NTHU-DDD dataset</li>
<li>KouBM-DFD dataset</li>
</ul>
</li>
<li>Robust classification of yawning behavior</li>
</ul>
<p><strong>Omidyeganeh et al. - Back-Projection Technique</strong></p>
<ul>
<li>Mouth change rate quantification</li>
<li>Deployed on Congivue's Apex embedded camera platform</li>
<li>Demonstrated computational efficiency</li>
<li>Limited alertness level detection capability</li>
</ul>
<p><strong>Knapik et al. - Thermal Imaging Approach</strong></p>
<ul>
<li>Day and night operation capability</li>
<li>No driver disturbance from visible light</li>
<li>Facial alignment through eye corner detection</li>
<li>Thermal model-based yawning recognition</li>
<li>Robust to varying lighting conditions</li>
</ul>
<p><strong>Key Metrics:</strong></p>
<ul>
<li>Mouth Opening Rate (MOR)</li>
<li>Yawning frequency</li>
<li>Yawn duration (typically 3-5 seconds)</li>
</ul>
<hr>
<h3>Head Pose Estimation</h3>
<p>Head pose provides complementary fatigue indicators through monitoring of abnormal head positions and movements.</p>
<h4>Notable Implementations:</h4>
<p><strong>Wijnands et al. - 3D Convolutions</strong></p>
<ul>
<li>Deeply separated 3D convolutions</li>
<li>Early spatial-temporal feature fusion</li>
<li>Achieved <strong>73.9% accuracy</strong> on NTHU-DDD dataset</li>
<li>Real-time inference capability</li>
<li>Robust performance even when drivers wear sunglasses</li>
</ul>
<p><strong>Monitored Parameters:</strong></p>
<ul>
<li><strong>Pitch angle</strong> - Head nodding (forward/backward tilt)</li>
<li><strong>Yaw angle</strong> - Head turning (left/right rotation)</li>
<li><strong>Roll angle</strong> - Head tilting (side-to-side lean)</li>
</ul>
<p><strong>Detection Method:</strong></p>
<ul>
<li>Euler angle estimation from 2D-to-3D coordinate mapping</li>
<li>68 facial landmark extraction using Dlib library</li>
<li>Abnormal posture detection when angles exceed thresholds</li>
</ul>
<hr>
<h3>Multi-Feature Hybrid Systems</h3>
<p>Combining multiple facial features provides superior robustness and reduces false positives.</p>
<h4>Notable Implementations:</h4>
<p><strong>Magán et al. - RNN + CNN + Fuzzy Logic</strong></p>
<ul>
<li>Processed 60-second facial image sequences</li>
<li>Reduced false positive rates</li>
<li>Achieved 60% accuracy on UTA-RLDD dataset</li>
<li>Fuzzy logic for decision fusion</li>
</ul>
<p><strong>Dua et al. - Ensemble Method</strong></p>
<ul>
<li>Incorporated multiple architectures:
<ul>
<li>VGG-FaceNet</li>
<li>AlexNet</li>
<li>FlowImageNet</li>
<li>ResNet</li>
</ul>
</li>
<li>Achieved <strong>85% accuracy</strong> on NTHU-DDD dataset</li>
<li>RGB video stream analysis</li>
</ul>
<p><strong>Moujahid et al. - Facial Texture Descriptors</strong></p>
<ul>
<li>Compact facial texture descriptors</li>
<li>Multi-scale pyramid representation</li>
<li>Achieved <strong>79.84% accuracy</strong> on NTHU-DDD dataset</li>
<li>SVM classification</li>
</ul>
<p><strong>Ed-Doughmi et al. - Multi-Layer RNN</strong></p>
<ul>
<li>Based on 3D convolutional networks</li>
<li>Achieved <strong>97.3% accuracy</strong></li>
<li>Facial image sequence evaluation</li>
<li>Strong temporal analysis</li>
</ul>
<p><strong>Guo et al. - CNN-LSTM Hybrid</strong></p>
<ul>
<li>Hybrid CNN-LSTM architecture</li>
<li>Achieved <strong>84.45% accuracy</strong></li>
<li>Temporal sequence analysis of facial features</li>
<li>Captures both spatial and temporal patterns</li>
</ul>
<hr>
<h2>Multi-Index Fusion Approach</h2>
<h3>Jia et al. Comprehensive Framework</h3>
<p>This is the primary reference architecture for the proposed system, demonstrating state-of-the-art performance through multi-index fusion.</p>
<h4>Core Components:</h4>
<p><strong>1. Improved MTCNN (Multi-Task Cascaded Convolutional Neural Network)</strong></p>
<p>Architecture features:</p>
<ul>
<li>Three-stage cascaded structure (P-Net, R-Net, O-Net)</li>
<li>Facial detection and landmark localization</li>
<li><strong>Spatial Pyramid Pooling (SPP)</strong> layer in O-Net structure</li>
<li>Enables fixed-length vector output for varying feature map sizes</li>
<li><strong>Batch Normalization (BN)</strong> integration</li>
<li>Standardizes input values across network layers</li>
<li>Accelerates convergence and improves gradient stability</li>
</ul>
<p><strong>2. E-MSR Net (Enhanced MobileNetV2-based Network)</strong></p>
<p>Architecture features:</p>
<ul>
<li>Depth-separable convolutional neural network</li>
<li>Extended from MobileNetV2 architecture</li>
<li><strong>Squeeze-and-Excitation (SE)</strong> network integration</li>
<li>Integrated within inverted residual structures</li>
<li>Automatic learning of feature channel importance</li>
<li>Enhances useful features while suppressing irrelevant information</li>
<li><strong>h-swish activation function</strong> replaces sigmoid</li>
<li>Reduces computational complexity while maintaining accuracy</li>
</ul>
<h4>Fatigue Detection Indicators:</h4>
<p>The system employs three primary indicators with specific thresholds:</p>

Indicator | Acronym | Threshold | Detection Criteria
-- | -- | -- | --
Eye Closure Rate | ECR | 0.5 | Sustained eye closure > 0.5 seconds within detection period
Mouth Opening Rate | MOR | 0.3 | Captures yawning behavior (typical duration 3-5 seconds)
Head Non-Positive Face Rate | HNFR | 0.5 | Pitch/roll angles exceed 20% deviation from normal


<h4>Software Capabilities:</h4>
<p><strong>CUDA Acceleration:</strong></p>
<ul>
<li>CUDA-accelerated inference for neural networks</li>
<li>Enables real-time processing of vision-based models</li>
<li>Parallel processing of multiple video streams</li>
</ul>
<p><strong>TensorRT Optimization:</strong></p>
<ul>
<li>Model compression and acceleration</li>
<li>Critical for deploying complex architectures</li>
<li>Supports MTCNN and MobileNetV2 variants</li>
<li>INT8 and FP16 precision optimization</li>
</ul>
<p><strong>Framework Support:</strong></p>
<ul>
<li>TensorFlow, PyTorch, Caffe</li>
<li>OpenCV for computer vision operations</li>
<li>Complete deep learning stack</li>
</ul>
<h4>Optimization Requirements:</h4>
<p><strong>Model Optimization Techniques:</strong></p>
<ol>
<li>
<p><strong>Quantization</strong></p>
<ul>
<li>Reduce precision from FP32 to INT8/FP16</li>
<li>Significant memory footprint reduction</li>
<li>Minimal accuracy loss (typically &lt;1%)</li>
</ul>
</li>
<li>
<p><strong>Network Pruning</strong></p>
<ul>
<li>Remove redundant parameters and connections</li>
<li>Reduce model size and inference time</li>
<li>Structured or unstructured pruning approaches</li>
</ul>
</li>
<li>
<p><strong>Architecture Simplification</strong></p>
<ul>
<li>Depth-separable convolutions</li>
<li>Inverted residual blocks</li>
<li>Efficient activation functions (h-swish, ReLU6)</li>
</ul>
</li>
<li>
<p><strong>Memory Management</strong></p>
<ul>
<li>Careful management of limited memory bandwidth</li>
<li>Efficient buffer allocation</li>
<li>Minimize data transfer between CPU and GPU</li>
</ul>
</li>
</ol>
<p><strong>Deployment Considerations:</strong></p>
<ul>
<li>Real-time processing requirements (&gt;15 FPS)</li>
<li>Power consumption constraints for automotive use</li>
<li>Thermal management in vehicle environments</li>
<li>Robust performance under varying conditions</li>
</ul>
<hr>
<h2>Key Research Findings</h2>
<h3>Detection Accuracy Trends</h3>
<ol>
<li>
<p><strong>Deep Learning Superiority:</strong> Deep learning approaches significantly outperform traditional machine learning methods for fatigue detection (accuracy improvements of 10-20%)</p>
</li>
<li>
<p><strong>Multi-Index Fusion:</strong> Multi-index fusion strategies combining eye, mouth, and head features provide superior accuracy (&gt;95%) compared to single-parameter methods (&lt;90%)</p>
</li>
<li>
<p><strong>Hybrid Architectures:</strong> Architectures combining spatial and temporal analysis (CNN + RNN/LSTM) show best performance for video-based detection</p>
</li>
<li>
<p><strong>Ensemble Methods:</strong> Ensemble approaches improve robustness across diverse datasets and environmental conditions</p>
</li>
<li>
<p><strong>Lightweight Architectures:</strong> MobileNet-based architectures provide optimal balance of accuracy and computational efficiency for embedded deployment</p>
</li>
</ol>
<h3>Implementation Challenges</h3>
<ol>
<li>
<p><strong>Real-time Processing Constraints:</strong></p>
<ul>
<li>Balancing model complexity with computational resources</li>
<li>Achieving &gt;15 FPS for real-time operation</li>
<li>Managing GPU memory limitations on embedded platforms</li>
</ul>
</li>
<li>
<p><strong>Environmental Variability:</strong></p>
<ul>
<li>Maintaining accuracy under varying lighting conditions (day/night)</li>
<li>Handling occlusions (sunglasses, face masks)</li>
<li>Robustness to different camera angles and positions</li>
</ul>
</li>
<li>
<p><strong>False Positive Reduction:</strong></p>
<ul>
<li>Distinguishing fatigue symptoms from normal behaviors</li>
<li>Yawning vs. speaking/laughing</li>
<li>Eye closure vs. blinking</li>
<li>Head movement vs. normal driving posture changes</li>
</ul>
</li>
<li>
<p><strong>Resource Constraints:</strong></p>
<ul>
<li>Limited memory bandwidth on embedded platforms</li>
<li>Power consumption requirements for automotive use</li>
<li>Thermal management in vehicle environments</li>
<li>Cost constraints for commercial deployment</li>
</ul>
</li>
<li>
<p><strong>Individual Variability:</strong></p>
<ul>
<li>Different facial features and expressions across individuals</li>
<li>Cultural differences in fatigue manifestation</li>
<li>Age and gender variations</li>
<li>Need for personalization or adaptation</li>
</ul>
</li>
</ol>
<h3>Best Practices</h3>
<h4>Model Design:</h4>
<ol>
<li><strong>Multi-indicator approach:</strong> Integrate multiple fatigue indicators (ECR, MOR, HNFR) for robust detection</li>
<li><strong>Lightweight architectures:</strong> Utilize architectures optimized for embedded deployment (MobileNetV2, EfficientNet)</li>
<li><strong>Temporal analysis:</strong> Incorporate temporal information to reduce false positives</li>
<li><strong>Cascade detection:</strong> Use cascaded networks (like MTCNN) for efficient face detection</li>
</ol>
<h4>Optimization Techniques:</h4>
<ol>
<li><strong>Model compression:</strong> Apply quantization (INT8), pruning, and knowledge distillation</li>
<li><strong>Hardware acceleration:</strong> Leverage CUDA and TensorRT for maximum performance</li>
<li><strong>Efficient operations:</strong> Use depth-separable convolutions and efficient activation functions</li>
<li><strong>Memory optimization:</strong> Implement efficient buffer management and data pipelines</li>
</ol>
<h4>Testing and Validation:</h4>
<ol>
<li><strong>Diverse datasets:</strong> Test across multiple datasets with varying environmental conditions</li>
<li><strong>Real-world validation:</strong> Validate on actual driving scenarios, not just lab conditions</li>
<li><strong>Edge case testing:</strong> Test with sunglasses, face masks, extreme lighting</li>
<li><strong>Performance metrics:</strong> Balance accuracy requirements with computational efficiency (FPS, latency, power)</li>
</ol>
<h4>System Integration:</h4>
<ol>
<li><strong>Threshold tuning:</strong> Carefully calibrate thresholds for different indicators</li>
<li><strong>Alert mechanisms:</strong> Design appropriate warning systems (visual, auditory, haptic)</li>
<li><strong>User adaptation:</strong> Consider personalization based on individual baselines</li>
<li><strong>Fail-safe design:</strong> Implement graceful degradation when conditions are challenging</li>
</ol>
<hr>
<h2>Research Gaps and Future Directions</h2>
<h3>Current Limitations:</h3>
<ol>
<li><strong>Dataset diversity:</strong> Most datasets lack comprehensive representation of demographics and conditions</li>
<li><strong>Personalization:</strong> Limited work on individual adaptation and learning</li>
<li><strong>Multi-modal fusion:</strong> Underexplored integration with vehicle sensors and physiological data</li>
<li><strong>Long-term studies:</strong> Insufficient longitudinal validation in real-world driving scenarios</li>
</ol>
<h3>Future Research Directions:</h3>
<ol>
<li><strong>Attention mechanisms:</strong> Integration of attention layers for improved feature selection</li>
<li><strong>Transformer architectures:</strong> Exploration of vision transformers for fatigue detection</li>
<li><strong>Edge AI optimization:</strong> Further development of neural architecture search for embedded devices</li>
<li><strong>Multimodal integration:</strong> Combining visual detection with other sensor modalities</li>
<li><strong>Explainable AI:</strong> Development of interpretable models for safety-critical applications</li>
</ol>
<hr>
<h2>Conclusion</h2>
<p>This literature review establishes that multi-index fusion strategies combining eye closure detection, yawning recognition, and head pose estimation provide the most robust approach for driver fatigue detection. The analysis demonstrates several key findings:</p>
<p><strong>Key Takeaways:</strong></p>
<ol>
<li>
<p><strong>Computer vision-based methods</strong> offer the best balance of accuracy, non-invasiveness, and practicality for real-world deployment</p>
</li>
<li>
<p><strong>Multi-index fusion</strong> (ECR, MOR, HNFR) achieves superior performance (&gt;95% accuracy) compared to single-parameter approaches</p>
</li>
<li>
<p><strong>Deep learning architectures</strong>, particularly improved MTCNN combined with optimized MobileNetV2, provide state-of-the-art accuracy while maintaining computational efficiency</p>
</li>
<li>
<p><strong>NVIDIA Jetson Nano</strong> platform offers an ideal embedded solution with sufficient computational power (472 GFLOPS), CUDA acceleration, and automotive-suitable power consumption</p>
</li>
<li>
<p><strong>Optimization techniques</strong> including quantization, pruning, and TensorRT acceleration are essential for real-time performance on embedded hardware</p>
</li>
</ol>
<p><strong>Proposed System Foundation:</strong></p>
<p>The proposed system will integrate proven architectures:</p>
<ul>
<li><strong>Improved MTCNN</strong> for robust facial detection and landmark localization</li>
<li><strong>Optimized MobileNetV2</strong> (E-MSR Net) for efficient feature classification</li>
<li><strong>Multi-index fusion</strong> of eye, mouth, and head parameters for comprehensive fatigue assessment</li>
<li><strong>Jetson Nano deployment</strong> with TensorRT optimization for real-time embedded performance</li>
</ul>
<p>This foundation provides a robust, non-invasive, and cost-effective solution suitable for real-world vehicular deployment while maintaining the accuracy and reliability necessary for safety-critical applications.</p>
<hr>
<h2>References</h2>
<p>[1] M. Ramzan, H. U. Khan et al., "A survey on state-of-the-art drowsiness detection techniques," <em>IEEE Access</em>, vol. 7, pp. 61,904–61,919, 2019.</p>
<p>[2] G. Sikander and S. Anwar, "Driver fatigue detection systems: a review," <em>IEEE Transactions on Intelligent Transportation Systems</em>, vol. 20, no. 6, pp. 2,339–2,352, 2018.</p>
<p>[3] H. Jia, Z. Xiao, and P. Ji, "Fatigue driving detection based on deep learning and multi-index fusion," <em>IEEE Access</em>, pp. 1–10, 2021.</p>
<hr>
<h2>Related Wiki Pages</h2>
<ul>
<li>[[Home]] - Project overview and quick start</li>
<li>[[System Architecture]] - Detailed system design and components</li>
<li>[[Installation Guide]] - Complete setup instructions for Jetson Nano</li>
<li>[[Methodology]] - Implementation of detection algorithms</li>
<li>[[Model Training]] - Training procedures and datasets</li>
<li>[[Results &amp; Analysis]] - Performance metrics and evaluation</li>
<li>[[Code Documentation]] - Detailed code explanations and API reference</li>
</ul>
<hr>
<h2>Datasets Referenced</h2>
<ul>
<li><strong>CEW Dataset</strong> - Closed Eyes in the Wild</li>
<li><strong>MRL Dataset</strong> - Machine Recognition Laboratory Eye Dataset</li>
<li><strong>UTA-RLDD</strong> - UT Arlington Real-Life Drowsiness Dataset</li>
<li><strong>NTHU-DDD</strong> - National Tsing Hua University Driver Drowsiness Detection</li>
<li><strong>YawDD</strong> - Yawn Detection Dataset</li>
<li><strong>KouBM-DFD</strong> - Drowsy Face Detection Dataset</li>
<li><strong>YEC</strong> - YouTube Eye State Classification (derived from AVSpeech)</li>
</ul>
<hr>
 