# Contributing to the Laundry Folding Robot

First off, thank you for considering contributing! This is an ambitious project and we need all the help we can get to make laundry folding obsolete for humans. 🤖👕

## 🚀 How to Contribute

### Ways to Help

We need contributors in many areas:

- **Mechanical Engineering**
  - CAD design (Fusion 360, SolidWorks, FreeCAD)
  - 3D printing optimization
  - Mechanism design
  - Assembly documentation

- **Electronics**
  - PCB design
  - Motor control circuits
  - Power distribution
  - Sensor integration

- **Software**
  - Computer vision (OpenCV, PyTorch)
  - ROS2 development
  - Motion planning
  - Machine learning

- **Documentation**
  - Build guides
  - Video tutorials
  - Translation

- **Testing**
  - Prototype validation
  - Bug reporting
  - Performance benchmarking

### Getting Started

1. **Fork the repository**
2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/laundry-folding-robot.git
   ```
3. **Create a branch for your feature**
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes**
5. **Test your changes**
6. **Commit with clear messages**
   ```bash
   git commit -m "feat: add gripper CAD model for soft pneumatic design"
   ```
7. **Push and create a Pull Request**

## 📋 Commit Message Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style (formatting, no logic changes)
- `refactor:` - Code refactoring
- `test:` - Adding tests
- `chore:` - Maintenance tasks

Examples:
```
feat: add RealSense camera ROS2 node
fix: correct servo angle calculation for folding board
docs: add assembly instructions for frame
```

## 🎯 Current Priority Areas

### High Priority
- [ ] CAD design for folding platform
- [ ] Soft gripper design and fabrication
- [ ] Basic vision system (cloth detection)
- [ ] ROS2 package structure

### Medium Priority
- [ ] Motor control firmware
- [ ] Arm kinematics implementation
- [ ] Garment classification model
- [ ] Power distribution PCB

### Nice to Have
- [ ] Mobile app for control
- [ ] Web dashboard
- [ ] Voice control integration

## 💻 Development Setup

### Requirements
- Python 3.10+
- ROS2 Humble (Ubuntu 22.04)
- CAD software (Fusion 360, FreeCAD)
- Arduino IDE or PlatformIO

### Setting Up Python Environment
```bash
cd laundry-folding-robot
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Setting Up ROS2 Workspace
```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ln -s ~/path/to/laundry-folding-robot/software/ros2 laundry_robot
cd ~/ros2_ws
colcon build
```

## 📁 File Organization

Please follow the existing structure:

```
hardware/
  cad/
    folding_platform/    # Folding mechanism CAD
    arms/                # Robot arm modifications
    grippers/            # End effector designs
    frame/               # Main structure
  electronics/
    schematics/          # Circuit diagrams
    pcb/                 # PCB designs
  bom/                   # Bill of materials

software/
  vision/                # Computer vision code
  control/               # Motion planning
  ros2/                  # ROS2 packages

firmware/
  motor_control/         # Arduino/ESP32 code
  sensor_interface/      # Sensor drivers

docs/
  assembly/              # Build instructions
  research/              # Reference materials
  images/                # Photos and diagrams
```

## 🔧 CAD File Guidelines

- **Preferred format**: STEP (.step, .stp) for interchange
- **Also accept**: Fusion 360, SolidWorks, FreeCAD native files
- **Include**: STL files for 3D printing
- **Naming**: Use descriptive names (e.g., `folding_plate_left_v2.step`)

## 🐛 Reporting Issues

When reporting bugs:

1. Check if the issue already exists
2. Use a clear, descriptive title
3. Include:
   - What you expected
   - What actually happened
   - Steps to reproduce
   - Your setup (OS, hardware, software versions)
   - Screenshots/videos if applicable

## 💡 Suggesting Features

When suggesting features:

1. Check existing issues and discussions
2. Explain the use case
3. Describe the proposed solution
4. Consider alternatives
5. Be open to discussion

## 📜 Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Assume good intentions
- Help others learn

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Questions? Open a discussion or reach out!

**Let's make laundry folding a thing of the past!** 🚀

