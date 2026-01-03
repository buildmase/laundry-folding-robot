# 🤖 Open Source Laundry Folding Robot

> Because folding clothes is for machines.

An ambitious open-source project to build an autonomous laundry folding robot. This project aims to create an affordable, replicable system that can identify, pick up, and fold various types of clothing.

![Status](https://img.shields.io/badge/status-early%20development-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

## 🎯 Project Goals

- **Autonomous Operation**: Minimal human intervention after loading clothes
- **Multi-Garment Support**: T-shirts, pants, towels, and more
- **Affordable**: Target BOM cost under $2,500
- **Open Source**: All designs, code, and documentation freely available
- **Reproducible**: Clear documentation for others to build their own

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    LAUNDRY FOLDING ROBOT                     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   VISION    │  │   CONTROL   │  │    MANIPULATION     │  │
│  │   SYSTEM    │  │   SYSTEM    │  │       SYSTEM        │  │
│  │             │  │             │  │                     │  │
│  │ • RGB-D Cam │  │ • Jetson    │  │ • Dual Robot Arms   │  │
│  │ • OpenCV    │  │ • ROS2      │  │ • Soft Grippers     │  │
│  │ • ML Models │  │ • Planning  │  │ • Folding Platform  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    FOLDING PLATFORM                      ││
│  │  • Flat surface with fold guides                        ││
│  │  • Conveyor/positioning system                          ││
│  │  • Clothing input hopper                                ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

## 📁 Repository Structure

```
laundry-folding-robot/
├── hardware/
│   ├── cad/              # 3D models and mechanical designs
│   ├── electronics/      # PCB designs and schematics
│   └── bom/              # Bill of materials
├── software/
│   ├── vision/           # Computer vision and ML models
│   ├── control/          # Motion planning and control
│   └── ros2/             # ROS2 packages
├── firmware/             # Microcontroller code (Arduino/ESP32)
├── docs/
│   ├── research/         # Reference papers and prior art
│   ├── assembly/         # Build instructions
│   └── images/           # Photos and diagrams
└── tests/                # Test scripts and validation
```

## 🔧 Key Components

| Component | Purpose | Estimated Cost |
|-----------|---------|----------------|
| 2x Robot Arms (6-DOF) | Cloth manipulation | $400-800 |
| NVIDIA Jetson Orin Nano | Main compute | $500 |
| Intel RealSense D435i | RGB-D vision | $350 |
| Soft Grippers | Fabric handling | $100-200 |
| Servo Motors (10x) | Folding mechanism | $150 |
| Frame (Aluminum Extrusion) | Structure | $200 |
| Power Supply & Electronics | Power distribution | $150 |
| Misc (wiring, fasteners, etc) | Assembly | $100 |
| **Total Estimated** | | **~$2,000-2,500** |

## 📚 Research & Prior Art

This project builds on significant research in robotic cloth manipulation:

### Academic Papers
- **[SpeedFolding](https://arxiv.org/abs/2208.10552)** - Learning Efficient Bimanual Folding of Garments
- **[SSFold](https://arxiv.org/abs/2411.02608)** - Learning to Fold Arbitrary Crumpled Cloth Using Graph Dynamics
- **[Foldsformer](https://arxiv.org/abs/2301.03003)** - Learning Sequential Multi-step Cloth Manipulation

### Existing Projects
- **[7XR Laundry Robot](https://7xr.tech/)** - Commercial autonomous folding robot
- **[Foldie](https://jamesbraza.com/projects/foldie/)** - Senior design laundry folding robot
- **[InMoov](http://www.inmoov.fr/)** - Open-source 3D-printed humanoid robot
- **[Salvius](https://salvius.org/)** - Open-source domestic robot

## 🚀 Development Phases

### Phase 1: Foundation (Current)
- [x] Create repository and documentation structure
- [ ] Finalize BOM and order initial components
- [ ] Design and 3D print folding platform prototype
- [ ] Set up Jetson development environment

### Phase 2: Mechanical
- [ ] Build frame from aluminum extrusion
- [ ] Integrate and test robot arms
- [ ] Design and fabricate soft grippers
- [ ] Build folding platform with actuators

### Phase 3: Vision & Perception
- [ ] Implement cloth detection with RealSense
- [ ] Train garment classification model
- [ ] Develop grasp point detection
- [ ] Implement cloth state estimation

### Phase 4: Control & Integration
- [ ] Set up ROS2 environment
- [ ] Implement motion planning for dual arms
- [ ] Develop folding sequence algorithms
- [ ] Integrate vision and control systems

### Phase 5: Refinement
- [ ] Test with various garment types
- [ ] Optimize folding quality and speed
- [ ] Document assembly and calibration
- [ ] Create user guides

## 🛠️ Getting Started

### Prerequisites
- Ubuntu 22.04 or later
- ROS2 Humble
- Python 3.10+
- NVIDIA GPU (for ML training) or Jetson device

### Installation
```bash
# Clone the repository
git clone https://github.com/buildmase/laundry-folding-robot.git
cd laundry-folding-robot

# Install dependencies (coming soon)
# pip install -r requirements.txt
```

## 🤝 Contributing

We welcome contributions! This is a complex project and we need help with:

- **Mechanical Engineering**: CAD design, 3D printing, mechanism design
- **Electronics**: PCB design, motor control, sensor integration
- **Software**: Computer vision, ML, ROS2, motion planning
- **Documentation**: Build guides, tutorials, videos

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments

- The robotics research community for foundational cloth manipulation research
- Open-source robotics projects like InMoov and Salvius for inspiration
- Everyone who contributes to making laundry folding obsolete for humans

---

**⭐ Star this repo if you believe in a future where robots fold your laundry!**

