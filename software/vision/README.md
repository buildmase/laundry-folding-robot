# Vision System

Computer vision and machine learning components for cloth detection, classification, and manipulation planning.

## Overview

The vision system is responsible for:
1. **Cloth Detection** - Identifying clothing items in the workspace
2. **Garment Classification** - Determining type (shirt, pants, towel, etc.)
3. **State Estimation** - Understanding how the cloth is positioned/crumpled
4. **Grasp Point Detection** - Finding optimal points to pick up the fabric
5. **Fold Planning** - Determining the sequence of folds needed

## Hardware

- **Primary Camera**: Intel RealSense D435i (RGB-D)
- **Compute**: NVIDIA Jetson Orin Nano

## Dependencies

```bash
pip install opencv-python
pip install numpy
pip install pyrealsense2
pip install torch torchvision
pip install open3d
```

## Directory Structure

```
vision/
├── camera/           # Camera drivers and calibration
├── detection/        # Cloth detection algorithms
├── classification/   # Garment type classification
├── grasp/            # Grasp point detection
├── models/           # Trained ML models
└── utils/            # Utility functions
```

## Getting Started

```python
# Example: Basic cloth detection
from vision.detection import ClothDetector
from vision.camera import RealSenseCamera

camera = RealSenseCamera()
detector = ClothDetector()

rgb, depth = camera.capture()
masks = detector.detect(rgb, depth)
```

## Key Algorithms

### 1. Cloth Segmentation
- Uses depth discontinuities and color to segment cloth from background
- Deep learning model for precise boundaries

### 2. Garment Classification
- CNN-based classifier (ResNet/EfficientNet backbone)
- Classes: t-shirt, long-sleeve, pants, shorts, towel, sock, underwear

### 3. Grasp Point Detection
- Based on cloth geometry and type
- Uses keypoint detection network
- Considers fabric properties

## Training

See `training/` directory for model training scripts and datasets.

## References

- SpeedFolding (arXiv:2208.10552)
- SSFold (arXiv:2411.02608)
- Foldsformer (arXiv:2301.03003)

