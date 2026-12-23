
# Methodology and Experimental Design

## 1. Problem Formulation

The task is formulated as a multi-label video classification problem.

Given a video containing a person performing CPR chest compressions, the objective is to identify which technique errors are present.

Unlike conventional single-label classification, multiple labels may apply to the same video.

## 2. Data Processing

The video processing pipeline considers the following stages:

- Video loading and frame sampling.
- Frame resizing and preprocessing.
- Extraction of visual and temporal information.
- Preparation of modality-specific representations.

The experiments investigate RGB frames, optical flow and human pose information.

No external training dataset is incorporated into the project.

## 3. RGB-Based Learning

The RGB approach investigates the combination of convolutional visual feature extraction and temporal modeling.

The architecture explores:

- ResNet50 for spatial feature extraction.
- BiGRU for temporal sequence modeling.
- A multi-label classification output.

This approach provides a visual baseline for the subsequent experiments.

## 4. Motion and Pose Analysis

### Optical Flow

Optical flow is investigated to represent apparent movement between consecutive frames.

The evaluation considers motion estimation quality and the potential usefulness of motion information for classification.

### Pose Estimation

Pose estimation provides structured body keypoints.

The experiments investigate the quality of extracted keypoints and their potential contribution to understanding posture and movement.

## 5. Multimodal Experiments

The project explores combining RGB, optical flow and pose representations.

The motivation is that each modality captures different aspects of the same video:

- RGB captures appearance and visual context.
- Optical flow captures apparent motion.
- Pose captures body configuration.

Multimodal experiments investigate whether these complementary representations improve classification.

## 6. Ablation Study

Ablation experiments are used to investigate the contribution of individual modalities.

The general comparison considers:

- RGB-based representations.
- RGB combined with pose information.
- RGB combined with optical flow.
- Combined multimodal representations.

This provides a structured way to study the role of each input modality.

## 7. Evaluation Considerations

The task requires multi-label evaluation.

Macro-F1 is relevant because it gives equal importance to each class, rather than allowing frequent classes to dominate the aggregate metric.

The experimental analysis also considers:

- Precision and recall.
- Threshold selection.
- Validation performance.
- Generalization to unseen combinations of errors.
- Sensitivity to camera viewpoint changes.

## 8. Reproducibility and Limitations

The experiments were conducted in a GPU-enabled academic computing environment.

The project distinguishes between local validation performance and performance on unseen evaluation data.

Potential limitations include dataset size, class imbalance, camera viewpoint variation and distribution shift.

This document summarizes the experimental methodology without redistributing restricted course data, source code or model weights.
