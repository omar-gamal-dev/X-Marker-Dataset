

# X-Marker Classification Dataset

## 1. Overview

The **X-Marker Classification Dataset** is designed to support the development and evaluation of deep learning-based classification models for X-marker recognition.

X-markers are used in surgical navigation systems, particularly in hip and spine surgery, to enable accurate tracking of surgical instruments. Reliable X-marker recognition is essential for accurate tracking and navigation.

To support research on robust X-marker recognition, we introduce a dataset containing **28,050 images of X-markers** captured under different environmental and imaging conditions.

## 2. Dataset Description

The dataset consists of **28,050 X-marker images** captured using two different industrial cameras.

Images of X-markers with different sizes were collected under various conditions, including:

- Different locations and environments.
- Different background appearances.
- Different lighting conditions.
- Variations in marker size and image appearance.


| Property | Description |
|---|---|
| Dataset name | X-Marker Classification Dataset |
| Total number of images | 28,050 |
| Number of classes | 1 |
| Class | X-Marker |
| Image dimensions | 224 × 224 pixels |
| Image acquisition | Point Grey Bumblebee 2 and Basler acA1300-30gm |

## 4. Dataset Organization

The dataset is organized into a single class:

```text
X-Marker-Classification-Dataset/
│
└── X-Marker/
    ├── image_001.png
    ├── image_002.png
    ├── image_003.png
    └── ...
```

Each image represents a 224 × 224 pixel image patch containing an X-marker.

## 5. Dataset Access

**The X-Marker Classification Dataset is available upon request.**

Researchers interested in using the dataset for academic or research purposes are welcome to contact us to receive the download link.

For access requests and further information, please contact:

**Email:** [omar.dev@th-owl.de](mailto:omar.dev@th-owl.de)

Please include a brief description of your intended research or application in your email.

## 6. Citation

If you use this dataset in your research, please cite the following publication:

Gieseler, O., Gamal, O., Kumar, S., & Roth, H. (2021, February). Camera-Based Surgical Navigation System: Evaluation of Classification and Object Detection CNN Models for X-markers Detection. In *2021 7th International Conference on Mechatronics and Robotics Engineering (ICMRE)* (pp. 209–215). IEEE.
