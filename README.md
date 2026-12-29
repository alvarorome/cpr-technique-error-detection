<div align="center">

# CPR Technique Error Detection

### Multimodal Deep Learning for Video-Based CPR Technique Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-0F766E?style=flat)
![Boston University](https://img.shields.io/badge/Boston%20University-CS541-CC0000?style=flat)

**Individual academic project · CS541 Applied Machine Learning · Boston University**

</div>

---

## Project at a Glance

This project investigates how computer vision and deep learning can identify CPR technique errors from video recordings of chest compressions. It frames the task as **multi-label video classification** and explores three complementary visual representations: RGB appearance, human-pose keypoints and optical-flow motion.

The central research question is whether combining appearance, posture and motion provides complementary information for recognising CPR technique errors.

<p align="center">
  <img src="docs/architecture-overview.png" width="100%" alt="Conceptual architecture: CPR video is processed into RGB, pose and optical-flow streams, then modelled and fused for multi-label prediction" />
</p>

## Methodology

### 01 · RGB video representation

- Sample and preprocess video frames.
- Extract spatial visual embeddings with an ImageNet-pretrained **ResNet50** backbone.
- Model temporal dependencies with a **Bidirectional GRU (BiGRU)**.
- Aggregate temporal information using mean/max pooling for multi-label prediction.

### 02 · Human-pose representation

- Estimate body keypoints using **YOLOv8-Pose**.
- Work with the 17 COCO keypoints to represent body posture and movement.
- Explore pose-derived features as a complementary signal to RGB appearance.

### 03 · Optical-flow representation

- Estimate apparent motion between frames using **SEA-RAFT**.
- Investigate temporal movement patterns during chest compressions.
- Evaluate motion information as an additional modality.

### 04 · Multimodal experiments

- Combine RGB, pose and optical-flow representations.
- Explore neural feature-fusion architectures and MixUp-based training strategies.
- Run modality ablations to investigate the contribution of each representation.

## Experimental Design & Evaluation

The project uses **macro-F1** as a key multi-label evaluation metric and includes modality ablation studies. Validation is grouped by recording take using **GroupKFold**, helping reduce leakage between samples originating from the same take.

The experiments consider:

- RGB-only and modality-combination configurations.
- Precision, recall and macro-F1.
- Threshold selection for multi-label outputs.
- Generalisation to unseen combinations of technique errors.
- Sensitivity to camera-viewpoint variation.

No numerical performance claim is made in this public overview; consult the academic evaluation materials where available.

## Technical Stack

| Area | Tools / methods |
|---|---|
| Programming | Python |
| Deep learning | PyTorch |
| Video processing | OpenCV |
| Spatial features | ResNet50 |
| Temporal modelling | BiGRU |
| Pose estimation | YOLOv8-Pose · 17 COCO keypoints |
| Optical flow | SEA-RAFT |
| Evaluation | Macro-F1 · ablation studies · GroupKFold |
| Compute environment | Boston University Shared Computing Cluster (SCC) |

## Technical Documentation

- [System architecture](docs/architecture.md)
- [Architecture overview diagram](docs/architecture-overview.svg)
- [Methodology and experimental design](docs/methodology.md)

## Project Scope & Reproducibility

This repository is a **high-level public project overview**. It documents the approach and experimental design but does not redistribute course datasets, videos, model weights, private materials or restricted coursework source code. The complete training pipeline therefore cannot be reproduced from this repository alone.

The project was developed individually as part of the CS541 Applied Machine Learning course at Boston University.

## Responsible Use

This is an academic investigation, not a clinically validated CPR assessment system. Model outputs must not be used for medical decisions, certification or emergency response. Any operational use would require appropriate clinical validation, representative data and expert oversight.
