# Abstract
  To address the bottlenecks of existing 3D perception technologies, such as high algorithm complexity, exorbitant hardware costs, and insufficient real-time performance, this paper innovatively proposes a lightweight 3D object property recognition method based on camera displacement. By employing a time-sliced focusing strategy and analyzing the objective laws of pixel changes during continuous camera displacement, combined with a dynamic region segmentation strategy along the vertical plumb line, the method achieves rapid identification and 3D modeling of high-convex, low-concave, and planar objects. Its core advantage lies in sharing camera data sources and computational cores with deep learning methods while supporting distributed collaborative operations. Unlike traditional deep learning-based approaches, the proposed method does not require pre-training of object attributes; instead, it determines 3D properties solely through the increasing, decreasing, or offset patterns of pixel differences, significantly reducing computational complexity. Experimental results demonstrate that the method reduces computational latency by approximately 60% while maintaining high recognition accuracy, making it effectively applicable to real-time scenarios such as blind navigation, mobile robotics, and autonomous driving. Additionally, the method can simultaneously resolve visual deception issues like mirror illusions and water reflections, providing a new technical pathway for intelligent perception systems while ensuring data credibility.
**Keywords:** computer vision; 3D reconstruction; pixel change analysis; real time perception; dynamic region segmentation.
# 1. Introduction
  With the rapid advancement of Artificial Intelligence (AI), environmental perception and 3D modeling have become core capabilities of intelligent systems, finding widespread applications in autonomous driving, robot navigation, and augmented reality. Traditional 3D perception technologies primarily rely on active ranging equipment, such as Light Detection and Ranging (LiDAR), structured light sensors, and Time-of-Flight (TOF) cameras. While these methods provide accurate depth information, they suffer from several critical limitations:
• Prohibitive Hardware Costs: LiDAR systems typically cost tens of thousands of dollars, severely limiting their deployment in consumer applications.
• Electromagnetic Radiation Concerns: Active emission of laser beams or infrared light constitutes electromagnetic radiation, which may pose potential health risks with prolonged exposure, particularly restricting applications in medical and domestic environments.
• Multi-Device Interference: In collaborative multi-device environments, intersecting laser beams or infrared signals can cause data conflicts, necessitating complex filtering and correction algorithms.Passive visual perception based on cameras has emerged as an attractive alternative due to advantages including low cost, absence of radiation, and high information density. However, existing vision-based 2 of 18 3D reconstruction methods predominantly rely on stereo vision[5], optical flow, or deep learning
models, which present the following limitations:
• Excessive Algorithmic Complexity: Depth estimation methods based on Convolutional Neural Networks (CNNs) require substantial training data and GPU resources, making real-time processing challenging on embedded devices.
• Dependency on Object Attribute Recognition: Traditional methods require pre-training on object categories and textures, resulting in poor generalization and significant performance degradation in novel scenes.
• Limited Dynamic Adaptability: Fixed region segmentation strategies cannot accommodate variations in camera pose (e.g., tilt, rotation), leading to loss of critical information.
To address these challenges, this paper proposes a dynamic 3D object Feature recognition method based on pixel change analysis. The method achieves rapid identification and 3D modeling of convex, concave, and planar objects through a time-sliced focusing strategy, analysis of pixel variation patterns during continuous camera displacement, and a dynamic region segmentation strategy aligned with the vertical plumb line.
# 2. Related Work 
## 2.1. Stereo Vision-Based Methods 
Stereo vision obtains disparity information via binocular or multi-view cameras to calculate object depth. Representative works include the SGM (Semi-Global Matching)[9] algorithm and deep learning-based stereo matching networks (e.g., PSMNet, GC-Net). However, these methods rely on accurate camera calibration and feature matching, tend to fail in texture-less or repeated-texture regions, and have high computational complexity. 
## 2.2. Optical Flow-Based Methods 
Optical flow[6] methods estimate scene structure by analyzing pixel motion between consecutive frames, such as the Lucas-Kanade algorithm and FlowNet series networks. Nevertheless, optical flow is sensitive to illumination variations and fast motion, and only provides relative motion information, making it difficult to directly infer 3D characteristics of objects (convex, concave, planar). 
## 2.3. Deep Learning-Based Monocular Depth Estimation 
In recent years, deep learning methods (e.g., Monodepth, DORN) have achieved remarkable progress in monocular depth estimation. Nonetheless, these methods heavily depend on large-scale labeled datasets, incur high training and inference costs, and have limited generalization ability for unseen object categories. 
## 2.4. Structure from Motion (SfM)-Based Methods 
SfM reconstructs 3D scenes by analyzing camera motion trajectories and feature point matching, such as ORB-SLAM, COLMAP, etc. Although SfM performs well in static scenes, its performance is limited in dynamic environments or scenes lacking distinct feature points, and it requires a long initialization time. In summary, existing methods struggle to achieve a balance among real-time performance, generalization ability, and hardware cost. The method proposed in this paper abandons dependence on object attribute recognition and deep learning models, directly employs the laws of pixel changes caused by camera displacement, and realizes rapid recognition of 3D object characteristics through lightweight computation. 
##2.5. Main Contributions 
1. A 3D object characteristic recognition method based on pixel variation is proposed, which requires no deep learning models or object attribute training, and directly judges the convex, concave, and planar properties of objects through the increasing/decreasing patterns of pixel differences;
2. A dynamic region segmentation strategy based on the plumb-line direction is designed, which adjusts the division ratios of the left, middle, and right regions in real time according to the camera pose (tilt angle), enhancing the dynamic adaptability of the method; 
3. A segmented focusing method is presented, which dynamically adjusts the focus point during continuous camera displacement to ensure the comparability of consecutive frames and improve the accuracy of pixel variation calculation; 
4. The pixel offset laws between different regions (left, middle, right) and different object characteristics (convex, concave, planar) are systematically analyzed, and a quantitative relationship between pixel variation and object distance is established; 
5. The method can simultaneously solve visual deception problems such as mirror illusions and water surface reflections, providing robust perception capability for unmanned navigation systems. 
# 3. System Architecture and Core Principles 
## 3.1. System Architecture Overview 
The proposed image acquisition and 3D perception system comprises two primary subsystems: 
hardware and algorithm. The overall architecture is illustrated in Figure 1: 
1 camera, 2 rotating motors, 3 firmware for dual degree of freedom rotating mechanism, 4 gravity 
sensor, 5 gyroscope, 6 fasteners, 7 integrated control center, 8 power supply

3.1.1. Hardware Subsystem 
The hardware subsystem consists of the following core components: 
1. Monocular Camera: Utilizes CMOS or CCD sensors with dynamic focusing capability. Specifications include 1920x1080 resolution, 30fps frame rate, and 90° Field of View (FOV); 
2. Two-Degree-of-Freedom (2-DOF) Rotation Mechanism: Comprises horizontal rotation motors (pan) and vertical rotation motors (tilt), with rotation ranges of ±180° and ±60° respectively, and angular resolution of 0.1°. Flexible camera adjustment is achieved through arc-shaped brackets and connecting rods;
3. Attitude Sensor Module: Integrates gravity sensors and gyroscopes for real-time detection of camera tilt angle and angular velocity, with 100Hz sampling frequency. Sensor data is transmitted to the main control unit via I²C bus; 
4. Main Control Unit: Employs ARM Cortex-A72 processor or NVIDIA Jetson Nano, integrating MCU/GPU for pixel difference analysis and real-time decision-making. Supports multi-threaded parallel processing to ensure algorithmic real-time performance; 
5. Platform Body: Equipped with battery, motor drive module, and communication interface, enabling integration into mobile robots, assistive navigation devices, or autonomous vehicles. 
3.1.2. Algorithm Subsystem 
The algorithm subsystem comprises the following modules: 
1. Image Acquisition and Preprocessing Module: Responsible for continuous frame acquisition and preprocessing operations including denoising and normalization; 
2. Dynamic Region Segmentation Module: Based on gravity sensor and gyroscope data, calculates the vertical plumb line direction in real-time, dividing the image into left, center, and right regions (Figure 2); 
Figure 2. Dynamic Region Segmentation Module. 
3. Pixel Change Calculation Module: Compares pixel differences between current and previous frames, extracting and stratifying color differences. 
4. Object Feature Recognition Module: Determines object properties (convex, concave, planar) based on pixel change patterns; 
5. 3D Modeling and Localization Module: Combines object properties and distance information to construct 3D spatial models and output object positions and contours.
## 3.2. Core Principles 
3.2.1. Pixel Change Pattern Analysis 
When a camera moves continuously along a straight trajectory, different object types exhibit specific geometric patterns in the image. Let C denote the camera’s initial position, C1 the position after movement, and S the displacement vector. For an object in 3D space, its projection on the image plane changes with camera displacement. 
1. Planar Objects: Vertical edges of planar objects undergo angular offset in consecutive frames. Specifically, vertical edges in the left region shift rightward, those in the right region shift leftward, and object height in the center region increases. The offset angle θ is inversely proportional to object distance S (Figure 3): 
2. High-Convex Objects: The apex of convex objects remains invariant along the vertical plumb line direction across consecutive frames, while edges undergo parallel offset. Convex objects in the left region offset leftward, those in the right region offset rightward, and object height in the center region decreases. The offset magnitude ∆ p relates to protrusion height h and distance S (Figure 4): 
3. Low-Concave Objects: Internal surfaces of concave objects expose new areas as the camera moves. The right edge of concave objects in the left region expands outward, the left edge in the right region expands outward, and object height in the center region increases with emerging internal details (Figure 5). 
3.2.2. Dynamic Region Segmentation Strategy 
Traditional image segmentation methods employ fixed grid divisions that cannot adapt to camera pose changes. The proposed dynamic region segmentation strategy uses the vertical plumb line detected by gravity sensors as a baseline to divide the image into three regions: 
• Center Region (R_center): Centered on the plumb line, extending left and right. The center region occupies a smaller width (typically 5%-10% of image width) and primarily captures depth changes of objects directly ahead. 
• Left Region (R_left) and Right Region (R_right): Located to the left and right of the center region, occupying the majority of image width. 
When the camera rotates around the Y-axis, its optical axis forms an angle a with the platform’s forward direction. According to projective geometry principles, the width proportions of left, center, and right regions should be dynamically adjusted (Figure 2):
• When a < 90◦C, the right region width increases while the left region width decreases: 
• When a > 90◦C, the left region width increases while the right region width decreases: 
3.2.3. Segmented Focusing Method 
During continuous camera displacement, objects at varying distances successively enter the 
focusing range. To ensure inter-frame comparability, this paper proposes a segmented focusing 
method (Figure 6): 
1. Environmental Feature Analysis: Based on current scene depth distribution, focusing distances are divided into three intervals: near-field (0-2m), mid-field (2-5m), and far-field (5m and beyond). 
2. Dynamic Focus Point Adjustment: Within each time segment t, the camera continuously focuses on a specific distance interval. When platform displacement exceeds threshold ∆S, focus switches to the next distance interval. 
3. Inter-Frame Association: Focus distance and platform position (x, y) are recorded for each frame to ensure compared frames focus on the same spatial area, avoiding errors from depth-of-field changes. 
# 4. 3D Object Feature Recognition Algorithm 
## 4.1. Algorithm Workflow 
The proposed 3D object feature recognition algorithm comprises the following steps (Figure 7):



