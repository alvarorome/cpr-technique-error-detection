# CPR Technique Error Detection

**Multimodal Deep Learning for Video-Based CPR Technique Analysis**

## Overview

This project explores the use of computer vision and deep learning to identify CPR technique errors from video recordings of chest compressions.

The objective was to investigate how different visual representations can capture complementary information about human movement and CPR performance.

The project was developed as part of the CS541 Applied Machine Learning course at Boston University.

## Technical Approach

The project explored four main components:

### 1. RGB-Based Video Classification
- Video frame sampling and preprocessing.
- Visual feature extraction using ResNet50.
- Temporal modeling with a BiGRU network.
- Multi-label classification of CPR technique errors.

### 2. Optical Flow Analysis
- Motion representation through optical flow.
- Evaluation of motion estimation quality.
- Investigation of temporal movement patterns during chest compressions.
- SEA-RAFT as the optical flow estimation model.

### 3. Human Pose Estimation
- Extraction of human body keypoints.
- Analysis of body posture and movement.
- Evaluation of pose estimation using 17 COCO keypoints.
- YOLOv8-Pose as the pose estimation model.

### 4. Multimodal Learning
- Investigation of complementary RGB, pose and optical flow representations.
- Neural multimodal architectures.
- Feature-level fusion and ablation experiments.
- Exploration of MixUp-based training strategies.

## Technologies & Tools

| Area | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV |
| CNN Feature Extraction | ResNet50 |
| Temporal Modeling | BiGRU |
| Optical Flow | SEA-RAFT |
| Human Pose Estimation | YOLOv8-Pose |
| Computing Infrastructure | Boston University SCC |

## Project Documentation

- [System Architecture](docs/architecture.md)
- [Methodology & Experimental Design](docs/methodology.md)

## Key Learning Outcomes

- Designing video-based machine learning pipelines.
- Working with temporal and spatial visual representations.
- Implementing multi-label classification approaches.
- Evaluating optical flow and human pose estimation.
- Exploring multimodal deep learning architectures.
- Conducting ablation experiments and model evaluation.
- Working with GPU-based computing environments.

## Project Information

Developed individually as part of the CS541 course at Boston University.

**Academic integrity and data policy:** This public repository is a high-level project overview. It does not redistribute course datasets, videos, model weights, private materials or restricted coursework source code.

---

*Implementation details and course materials are not included in this public repository.*
