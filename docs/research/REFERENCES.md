# Research References & Prior Art

A curated collection of academic papers, existing projects, and resources relevant to building a laundry folding robot.

---

## 📄 Academic Papers

### Cloth Manipulation & Folding

#### SpeedFolding: Learning Efficient Bimanual Folding of Garments
- **arXiv**: [2208.10552](https://arxiv.org/abs/2208.10552)
- **Key Insights**:
  - Bimanual (two-arm) approach for efficient folding
  - Uses neural network to predict grasp and fold points
  - Achieves 93% success rate on unseen garments
  - Important for our dual-arm design

#### SSFold: Learning to Fold Arbitrary Crumpled Cloth Using Graph Dynamics
- **arXiv**: [2411.02608](https://arxiv.org/abs/2411.02608)
- **Key Insights**:
  - Handles crumpled/messy cloth states
  - Graph neural network for cloth state estimation
  - Learns from human demonstrations
  - Adaptable to various cloth types

#### Foldsformer: Learning Sequential Multi-step Cloth Manipulation
- **arXiv**: [2301.03003](https://arxiv.org/abs/2301.03003)
- **Key Insights**:
  - Space-time attention for sequential manipulation
  - Handles complex multi-step folding sequences
  - Generalizes to different garment types

#### ClothFold: A Dataset for Multi-step Cloth Manipulation
- **arXiv**: [2104.05177](https://arxiv.org/abs/2104.05177)
- **Key Insights**:
  - Benchmark dataset for cloth folding
  - Useful for training and evaluation
  - Includes various garment types

#### Learning to Manipulate Deformable Objects
- **Key Topics**:
  - Deformable object manipulation challenges
  - Simulation to real-world transfer
  - Force feedback and compliance

### Robot Grasping & Manipulation

#### Dex-Net: Deep Learning for Robot Grasping
- **Berkeley AI Research**
- **Key Insights**:
  - Grasp quality prediction from depth images
  - Generalizes to novel objects
  - Applicable to fabric grasp point selection

#### GraspNet: A Large-Scale Benchmark for General Object Grasping
- **Key Insights**:
  - Modern grasp detection approaches
  - Point cloud based methods

---

## 🤖 Existing Robot Projects

### Commercial Laundry Robots

#### 7XR Laundry Folding Robot
- **Website**: [7xr.tech](https://7xr.tech/)
- **Features**:
  - Fully autonomous operation
  - Dual robot arms with 750mm reach
  - Jetson Nano based vision
  - Handles shirts, pants, towels
- **Relevance**: Best reference for system architecture

#### FoldiMate (Discontinued)
- **Status**: Company shut down, but valuable learnings
- **Approach**: Mechanical folding boards + vision
- **Lesson**: Pure mechanical approach has limitations

#### Laundroid (Seven Dreamers - Discontinued)
- **Status**: Company bankrupt in 2019
- **Approach**: AI-powered, very complex
- **Lesson**: Complexity and cost led to failure

### Open Source Robots

#### Foldie - James Braza
- **Website**: [jamesbraza.com/projects/foldie](https://jamesbraza.com/projects/foldie/)
- **Type**: Senior design project
- **Features**:
  - Folds shirts, pants, towels
  - Electromechanical mechanisms
  - Good documentation
- **Relevance**: Excellent starting reference for mechanisms

#### InMoov
- **Website**: [inmoov.fr](http://www.inmoov.fr/)
- **Type**: Open-source humanoid robot
- **Features**:
  - 3D printable design
  - Arduino controlled
  - Excellent hand/arm designs
- **Relevance**: Reference for arm and gripper design

#### Salvius
- **Website**: [salvius.org](https://salvius.org/)
- **Type**: Open-source domestic robot
- **Features**:
  - Uses recycled components
  - Designed for household tasks
- **Relevance**: Cost-effective design principles

#### BCN3D Moveo
- **GitHub**: [BCN3D/BCN3D-Moveo](https://github.com/BCN3D/BCN3D-Moveo)
- **Type**: Open-source robot arm
- **Features**:
  - 5-axis, fully 3D printed
  - NEMA 17 motors
  - Well documented
- **Relevance**: Potential arm base design

#### AR4 Robot Arm
- **Website**: [anninrobotics.com](https://www.anninrobotics.com/)
- **Type**: Industrial-style open source arm
- **Features**:
  - 6-DOF, high precision
  - Stepper motor driven
  - ROS compatible
- **Relevance**: Higher precision arm option

---

## 🛠️ Instructables & DIY Projects

### Smartble - The Folding Robot
- **Link**: [instructables.com/Smartble-the-Folding-Robot](https://www.instructables.com/Smartble-the-Folding-Robot/)
- **Approach**: Servo-actuated folding platform
- **Relevance**: Simple folding mechanism design

### Cardboard Robot Laundry Folder
- **Link**: [instructables.com](https://www.instructables.com/)
- **Approach**: Low-cost prototype concept
- **Relevance**: Rapid prototyping ideas

---

## 💻 Software & Frameworks

### ROS2 (Robot Operating System 2)
- **Website**: [ros.org](https://www.ros.org/)
- **Use**: Robot control framework
- **Packages**:
  - MoveIt2 - Motion planning
  - Nav2 - Navigation (if mobile)
  - ros2_control - Hardware abstraction

### OpenCV
- **Website**: [opencv.org](https://opencv.org/)
- **Use**: Computer vision
- **Features**:
  - Image processing
  - Object detection
  - Camera calibration

### PyTorch / TensorFlow
- **Use**: Machine learning models
- **Features**:
  - Cloth segmentation
  - Garment classification
  - Grasp point prediction

### Open3D
- **Website**: [open3d.org](http://www.open3d.org/)
- **Use**: 3D point cloud processing
- **Features**:
  - Depth image processing
  - 3D reconstruction

### Isaac Sim (NVIDIA)
- **Website**: [developer.nvidia.com/isaac-sim](https://developer.nvidia.com/isaac-sim)
- **Use**: Robot simulation
- **Features**:
  - Physics simulation
  - Synthetic data generation
  - Sim-to-real transfer

---

## 📊 Datasets

### Cloth Manipulation Datasets
- **ClothFold** - Multi-step folding sequences
- **Deformable Object Dataset** - Various deformable objects
- **Garment Classification** - Clothing type datasets

### General Robotics Datasets
- **YCB Object Dataset** - Grasping benchmarks
- **COCO** - Object detection (clothing categories)

---

## 📖 Books & Courses

### Robotics
- **"Robotics, Vision and Control"** - Peter Corke
- **"Modern Robotics"** - Kevin Lynch & Frank Park
- **"Planning Algorithms"** - Steven LaValle

### Machine Learning for Robotics
- **CS231n** - Stanford Convolutional Neural Networks
- **CS287** - Berkeley Advanced Robotics

### Mechanical Design
- **"The Design of Everyday Things"** - Don Norman
- **"Shigley's Mechanical Engineering Design"**

---

## 🔗 Useful Links

### Communities
- [ROS Discourse](https://discourse.ros.org/)
- [r/robotics](https://reddit.com/r/robotics)
- [Hackaday.io](https://hackaday.io/)

### CAD Resources
- [GrabCAD](https://grabcad.com/)
- [Thingiverse](https://www.thingiverse.com/)
- [Printables](https://www.printables.com/)

### Component Sourcing
- [JLCPCB](https://jlcpcb.com/) - PCB manufacturing
- [PCBWay](https://www.pcbway.com/) - PCB + assembly
- [SendCutSend](https://sendcutsend.com/) - Metal cutting

---

## 📝 Notes for Implementation

### Key Challenges Identified from Research:
1. **Cloth State Estimation** - Knowing how cloth is currently positioned
2. **Grasp Point Selection** - Where to grab fabric for best results
3. **Bi-manual Coordination** - Synchronizing two arms
4. **Fabric Variability** - Different materials behave differently
5. **Occlusion Handling** - Parts of cloth hidden during manipulation

### Recommended Approach:
1. Start with simple towel folding (most studied, easiest)
2. Progress to t-shirts (well-documented in literature)
3. Tackle pants and complex items last
4. Use simulation heavily before real-world testing

