
# Autonomous Terrain Understanding using Deep Learning

**Computer Vision | Semantic Segmentation | Instance Segmentation | Autonomous Navigation**

## Overview

This project explores deep learning approaches for terrain understanding and visual perception, focusing on identifying obstacles and traversable paths for autonomous navigation.

Developed during an AI Research Internship at the **Indian Space Research Organisation (ISRO)**, the project investigates multiple segmentation architectures, dataset configurations, and annotation-processing techniques across different environments, including indoor and planetary terrain.

The work encompasses five experimental iterations involving YOLO-based segmentation models and a custom U-Net architecture. It explores dataset preparation, mask processing, annotation conversion, class remapping, image augmentation, model training, and quantitative evaluation.

## Research Objectives

- Detect obstacles and identify traversable regions from visual input.
- Investigate semantic and instance segmentation approaches for terrain perception.
- Compare different deep learning architectures and dataset configurations.
- Address class imbalance and annotation inconsistencies.
- Evaluate segmentation performance across different environmental conditions.
- Explore the potential of vision-based terrain understanding for autonomous robotic navigation.

## Experimental Approaches

The notebook documents five model-development iterations.

| Experiment | Architecture | Focus |
|---|---|---|
| Model 1 | YOLO26n-sem | Semantic segmentation using the IGVC dataset |
| Model 2 | YOLO26n-sem | Expanded dataset with manually processed annotations and class remapping |
| Model 3 | U-Net (TensorFlow/Keras) | Encoder-decoder semantic segmentation |
| Model 4 | YOLO26n-seg | Instance segmentation using COCO-format annotations |
| Model 5 | YOLO26n-seg | Instance segmentation experiments involving indoor and planetary environments |

Each experiment explores different dataset configurations, annotation strategies, and training parameters.

**Note:** The second experiment's original notebook heading mentions YOLO26s-seg, but its actual training code loads `yolo26n-sem.pt`. The architecture listed above reflects the executed training code.

## Methodology

### 1. Dataset Preparation

The experiments use multiple annotated image datasets.

**IGVC Segmentation Dataset**

- Retrieved through Hugging Face.
- Dataset: `ngres/IGVC-Segmentation`
- Contains images and corresponding obstacle masks.
- Used for initial semantic segmentation experiments.

**Additional Annotated Dataset**

- Includes manually processed image annotations.
- Contains classes such as walls, obstacles, clean paths, and ceilings.
- Explores class remapping and binary mask generation.

**COCO-format Dataset**

- Retrieved through Roboflow.
- Uses separate training, validation, and testing splits.
- Includes indoor and planetary environment data.
- Converted into YOLO-compatible segmentation annotations.

### 2. Data Preprocessing

The preprocessing pipeline includes:

- Image and mask extraction.
- Annotation inspection and visualisation.
- Class remapping.
- Binary mask generation.
- Image resizing and dataset organisation.
- Training, validation, and testing split preparation.
- Class-distribution analysis.

### 3. Image Augmentation

Albumentations and OpenCV are used to experiment with image augmentation.

Techniques include:

- Horizontal flipping.
- Affine transformations.
- Brightness and contrast adjustments.
- Gaussian noise.
- Blur.

Augmentations are applied consistently to images and their corresponding segmentation masks.

### 4. Annotation Conversion

The project explores converting segmentation masks and COCO annotations into YOLO-compatible formats.

The conversion pipeline includes:

- Binary mask generation.
- Polygon extraction using OpenCV contours.
- Polygon approximation.
- Coordinate normalisation.
- Class assignment.
- Conversion of COCO segmentation annotations into YOLO segmentation labels.
- Visual verification of generated annotations.

### 5. Model Training

Two primary segmentation approaches are investigated.

**YOLO-based segmentation**

Experiments use YOLO26 semantic and instance segmentation models with pretrained weights.

Training configurations explore:

- Image size and batch size.
- Training epochs.
- Optimiser configurations.
- Data augmentation.
- Early stopping.
- Validation performance.

**U-Net**

A custom U-Net architecture is implemented using TensorFlow/Keras.

The architecture uses:
- Convolutional blocks.
- Encoder layers.
- Max-pooling operations.
- Decoder layers.
- Skip connections.

### 6. Evaluation

Model performance is investigated through quantitative and qualitative evaluation.

Metrics and analysis include:

- Mean Intersection over Union (mIoU).
- Pixel Accuracy.
- Per-class Intersection over Union.
- Bounding-box mAP50.
- Bounding-box mAP50-95.
- Segmentation mAP50.
- Segmentation mAP50-95.
- Class-wise instance distribution.
- Visual inspection of predicted segmentation masks.

## Experimental Results

The notebook contains saved evaluation outputs for the first and fifth experiments.

### Model 1 — Semantic Segmentation

Evaluated on 62 test images using YOLO26n-sem.

| Metric | Result |
|---|---:|
| Mean IoU | 62.88% |
| Pixel Accuracy | 98.66% |
| Obstacle IoU | 90.18% |
| Path IoU | 98.47% |

The evaluation also revealed an additional background class with no ground-truth pixels, affecting the overall mean IoU.

### Model 5 — Instance Segmentation

Evaluated on 90 test images using YOLO26n-seg.

| Metric | Bounding Box | Segmentation |
|---|---:|---:|
| Precision | 83.9% | 85.0% |
| Recall | 75.7% | 76.8% |
| mAP50 | 77.1% | 79.8% |
| mAP50-95 | 68.4% | 70.0% |

**Test dataset composition:**

- 90 images.
- 454 annotated instances.
- 47 Clean_Path instances.
- 407 Obstacle instances.

The class-wise results indicate stronger segmentation performance for Clean_Path than for Obstacle, highlighting the scope for further improvement in obstacle recognition.

*These results are specific to their respective datasets and evaluation configurations. They should not be interpreted as a direct comparison between the two experiments.*
