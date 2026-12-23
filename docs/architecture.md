
# System Architecture

## 1. Overview

The project explores a multimodal computer vision approach for identifying CPR technique errors from video recordings.

The proposed architecture investigates three complementary sources of visual information:

- RGB: visual appearance and spatial context.
- Optical Flow: motion patterns and temporal dynamics.
- Human Pose Estimation: body posture and keypoint movement.

These representations are explored individually and jointly to investigate their contribution to video-based classification.

## 2. Architecture Components

### RGB Video Processing

RGB frames provide visual information about the scene and the person performing CPR.

The approach explores:
- Video frame sampling.
- Image preprocessing and resizing.
- ResNet50-based visual feature extraction.
- BiGRU temporal modeling.
- Multi-label classification.

### Optical Flow

Optical flow represents apparent motion between consecutive video frames.

Its purpose in this project is to investigate movement-related patterns that may help characterize CPR compression technique.

SEA-RAFT was explored as an optical flow estimation component.

### Human Pose Estimation

Human pose estimation provides a structured representation of body posture through keypoints.

The project investigates:
- Human body keypoint extraction.
- Postural information.
- Movement patterns across frames.
- Pose estimation using YOLOv8-Pose.

### Multimodal Learning

The multimodal approach investigates how information from different representations can be combined.

The modalities considered are:
- RGB visual features.
- Optical flow information.
- Human pose information.

The objective is to explore whether combining appearance, motion and posture provides complementary information for classification.

## 3. Experimental Strategy

The project follows an experimental progression:

1. Establish an RGB-based video classification approach.
2. Investigate optical flow estimation.
3. Investigate human pose estimation.
4. Explore multimodal learning.
5. Compare different modality configurations through ablation experiments.

## 4. Design Considerations

The main technical challenges include:

- Temporal information extraction from video.
- Complementary visual representations.
- Multi-label classification.
- Generalization to unseen combinations of technique errors.
- Robustness to changes in camera viewpoint.

## 5. Scope

This document describes the high-level architecture and experimental design.

It intentionally excludes course datasets, restricted implementation code, pretrained model weights and private course materials.


## System Architecture Diagram

```mermaid
flowchart TD
    A["CPR Video Input"] --> B["Video Preprocessing"]
    
    B --> C["RGB Frame Extraction"]
    B --> D["Optical Flow Estimation"]
    B --> E["Human Pose Estimation"]

    C --> F["ResNet50 Feature Extraction"]
    F --> G["BiGRU Temporal Modeling"]

    D --> H["Motion Representation"]
    E --> I["17 COCO Keypoints"]

    G --> J["Multimodal Feature Fusion"]
    H --> J
    I --> J

    J --> K["Multi-label Classification"]
    K --> L["CPR Technique Error Predictions"]
```

