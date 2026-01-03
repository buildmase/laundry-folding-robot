# Control System

Motion planning and robot control for dual-arm manipulation.

## Overview

The control system handles:
1. **Kinematics** - Forward and inverse kinematics for robot arms
2. **Motion Planning** - Collision-free path planning
3. **Trajectory Execution** - Smooth motion execution
4. **Bi-manual Coordination** - Synchronizing two arms
5. **Folding Sequences** - High-level folding state machine

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CONTROL ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐   │
│  │   VISION    │────▶│   PLANNER   │────▶│  EXECUTOR   │   │
│  │   INPUT     │     │             │     │             │   │
│  └─────────────┘     └─────────────┘     └─────────────┘   │
│         │                   │                   │          │
│         ▼                   ▼                   ▼          │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐   │
│  │   GRASP     │     │   MOTION    │     │   MOTOR     │   │
│  │   POINTS    │     │   PATHS     │     │  COMMANDS   │   │
│  └─────────────┘     └─────────────┘     └─────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Dependencies

```bash
pip install numpy
pip install scipy
pip install ikpy  # Inverse kinematics
```

For ROS2 integration:
```bash
sudo apt install ros-humble-moveit
```

## Directory Structure

```
control/
├── kinematics/       # FK/IK solvers
├── planning/         # Motion planning
├── execution/        # Trajectory execution
├── folding/          # Folding sequence logic
└── utils/            # Helper functions
```

## Folding State Machine

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  DETECT  │───▶│  GRASP   │───▶│ POSITION │───▶│  FOLD    │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                      │
┌──────────┐    ┌──────────┐    ┌──────────┐         │
│   DONE   │◀───│  STACK   │◀───│  RELEASE │◀────────┘
└──────────┘    └──────────┘    └──────────┘
```

## Key Algorithms

### Inverse Kinematics
- Numerical IK solver for 6-DOF arms
- Handles joint limits and singularities

### Motion Planning
- RRT-based planning for collision avoidance
- Cartesian path planning for folding motions
- Velocity/acceleration limiting

### Bi-manual Coordination
- Synchronized motion for cloth stretching
- Leader-follower for coordinated folds

## Usage

```python
from control.kinematics import ArmKinematics
from control.planning import MotionPlanner
from control.folding import FoldingController

# Initialize
left_arm = ArmKinematics(urdf_path='arms/left_arm.urdf')
right_arm = ArmKinematics(urdf_path='arms/right_arm.urdf')
planner = MotionPlanner(left_arm, right_arm)
folder = FoldingController(planner)

# Execute folding sequence
folder.fold_tshirt(grasp_points, garment_state)
```

## References

- MoveIt2 Documentation
- "Modern Robotics" by Lynch & Park

