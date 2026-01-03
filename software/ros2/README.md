# ROS2 Packages

ROS2 Humble packages for the laundry folding robot.

## Packages

### laundry_robot_description
Robot URDF/Xacro description files.

### laundry_robot_bringup
Launch files for starting the robot.

### laundry_robot_vision
Vision processing nodes.

### laundry_robot_control
Motion control and planning nodes.

### laundry_robot_msgs
Custom message and service definitions.

## Installation

```bash
# Create workspace
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# Clone/link this package
ln -s /path/to/laundry-folding-robot/software/ros2/* .

# Install dependencies
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y

# Build
colcon build --symlink-install

# Source
source install/setup.bash
```

## Quick Start

```bash
# Launch the full system
ros2 launch laundry_robot_bringup full_system.launch.py

# Launch just vision
ros2 launch laundry_robot_vision vision.launch.py

# Launch just control
ros2 launch laundry_robot_control control.launch.py
```

## Topics

| Topic | Type | Description |
|-------|------|-------------|
| `/camera/color/image_raw` | sensor_msgs/Image | RGB image |
| `/camera/depth/image_raw` | sensor_msgs/Image | Depth image |
| `/cloth/detection` | laundry_robot_msgs/ClothDetection | Detected cloth |
| `/arm/left/joint_states` | sensor_msgs/JointState | Left arm joints |
| `/arm/right/joint_states` | sensor_msgs/JointState | Right arm joints |
| `/folding/status` | laundry_robot_msgs/FoldingStatus | Current folding state |

## Services

| Service | Type | Description |
|---------|------|-------------|
| `/folding/start` | std_srvs/Trigger | Start folding sequence |
| `/folding/stop` | std_srvs/Trigger | Emergency stop |
| `/arm/home` | std_srvs/Trigger | Move arms to home |

## Dependencies

- ROS2 Humble
- MoveIt2
- ros2_control
- Intel RealSense ROS2 wrapper

