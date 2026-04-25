# Real-Time Vision + Depth + GPS Pipeline

This project focuses on estimating real-world object coordinates using a combination of computer vision and spatial signals.

## Overview
Built a pipeline that combines:
- Object detection and segmentation (YOLOv8)
- Monocular depth estimation
- GPS metadata integration

The goal was to move beyond detection and estimate spatial positioning of objects in real-world coordinates.

## Key Components
- Detection + segmentation for object identification
- Depth estimation for relative distance
- GPS integration for mapping to real-world space
- Real-time deployment on Jetson Nano

## Challenges
- Aligning depth estimates with detection outputs
- Handling noisy GPS signals
- Maintaining real-time performance on edge hardware

## Output
The system generates structured outputs containing:
- Detected objects
- Estimated depth
- Approximate real-world coordinates

See attached PPT for pipeline details and results.
