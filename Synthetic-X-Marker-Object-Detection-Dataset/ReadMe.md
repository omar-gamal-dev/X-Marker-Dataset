

# Synthetic Grayscale X-Marker Dataset

## 1. Overview

The **Synthetic Grayscale X-Marker Dataset** is designed to support the training and evaluation of deep learning-based object detection models for X-marker recognition, particularly in surgical navigation applications.

## 2. Dataset Generation

The dataset was generated using the image-generation capabilities of ChatGPT (OpenAI), followed by additional processing using Python scripts.

A prompt-based approach was used to generate 3D-rendered X-markers with transparent backgrounds in PNG format at a resolution of **2560 × 1440 pixels**.

Additionally, background images representing skin textures and surgical fabrics in light blue, green, and teal were generated, incorporating realistic surface textures, folds, and appearance variations.

Python scripts were then used to randomly composite multiple X-markers of varying sizes onto these backgrounds, with up to nine markers placed in each image.

In total, **1,800 RGB images containing 9,000 X-marker instances** were generated.

Finally, the images were converted to grayscale while preserving their original resolution of **2560 × 1440 pixels**.

| Property | Description |
|---|---|
| Dataset name | Synthetic Grayscale X-Marker Dataset |
| Total number of images | 1,800 |
| Total X-marker instances | 9,000 |
| Maximum markers per image | 9 |
| Image resolution | 2560 × 1440 pixels |
| Original image format | RGB |
| Final image representation | Grayscale |
| X-marker generation | ChatGPT (OpenAI) |
| Image composition and processing | Python |
| Background types | Skin textures and surgical fabrics |
| Background colors | Light blue, green, and teal |

## 4. Dataset Versions and Annotations

The dataset will be provided in two versions:

**1. RGB Images**

- Original synthetic RGB images.
- Resolution: 2560 × 1440 pixels.
- No object annotations provided.

**2. Grayscale Images**

- Grayscale versions of the original RGB images.
- Resolution: 2560 × 1440 pixels.
- YOLO-format bounding box annotations for X-marker detection.

The grayscale version includes the corresponding YOLO annotation files, providing class labels and normalized bounding box coordinates for each X-marker instance.

### 4.1. Dataset Organization

A typical directory structure is illustrated below:

```text id="4rj7kp"
Synthetic-Grayscale-X-Marker-Dataset/
│
├── RGB/
│   ├── image_001.png
│   ├── image_002.png
│   └── ...
│
└── Grayscale/
    ├── images/
    │   ├── image_001.png
    │   ├── image_002.png
    │   └── ...
    │
    └── labels/
        ├── image_001.txt
        ├── image_002.txt
        └── ...
```

## 5. Dataset Availability

**The dataset is currently in the process of being published and will be made publicly available soon.**

The repository will be updated with the dataset files and relevant documentation once the publication process is complete.
