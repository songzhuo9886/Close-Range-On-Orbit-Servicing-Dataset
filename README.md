# Close-Range On-Orbit Servicing RGB-D Dataset

This repository provides a close-range on-orbit servicing RGB-D dataset for spacecraft component-level perception. The dataset is designed to support visual perception research in close-range robotic servicing scenarios, including component localization, instance-level mask prediction, RGB-D observation analysis, and downstream 6D pose estimation.

The dataset contains representative task-relevant spacecraft components and provides synchronized RGB images, depth maps, instance masks, and camera intrinsic parameters. It can be used as a data resource for studying close-range on-orbit servicing perception, RGB-D vision, and component-level robotic operation.

## Dataset Organization

The dataset is organized by component category. Each component folder contains synchronized RGB images, depth maps, instance masks, and camera intrinsic parameters.

```text
Close-Range On-Orbit Servicing Dataset/
├── component_1/
│   ├── cam_K.txt
│   ├── rgb/
│   ├── depth/
│   └── masks/
├── component_2/
│   ├── cam_K.txt
│   ├── rgb/
│   ├── depth/
│   └── masks/
└── component_3/
    ├── cam_K.txt
    ├── rgb/
    ├── depth/
    └── masks/
```

The same file name is used across the `rgb/`, `depth/`, and `masks/` folders to indicate synchronized observations.

## Data Description

### RGB Images

RGB images are stored in the `rgb/` folder and provide visual observations of close-range spacecraft components.

### Depth Maps

Depth maps are stored in the `depth/` folder and are synchronized with the corresponding RGB images. They can be used for RGB-D perception, geometric reasoning, and pose-related analysis.

### Instance Masks

Instance masks are stored in the `masks/` folder and provide pixel-level foreground regions of target components. They can be used for instance segmentation and ROI-constrained perception.

### Camera Intrinsics

Each component folder contains a `cam_K.txt` file, which stores the camera intrinsic matrix:

```text
fx  0  cx
0   fy cy
0   0  1
```

The intrinsic matrix can be used for depth back-projection and camera-coordinate geometric computation.



## License

Please specify the license before public release.

Recommended options:

- Dataset: CC BY-NC 4.0
