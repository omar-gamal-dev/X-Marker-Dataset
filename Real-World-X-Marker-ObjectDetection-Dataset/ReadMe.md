
# X-Marker Object Detection Dataset

## 1. Overview

The **X-Marker Object Detection Dataset** is designed to support the development, training, and evaluation of deep learning-based object detection models for X-marker recognition.

X-markers are used in surgical navigation systems, particularly in hip and spine surgery, to enable accurate tracking of surgical instruments. Reliable detection of X-markers is essential for accurate tracking and navigation.

To support research on robust X-marker detection, we developed a dataset containing **8,567 real-world images** of X-markers captured under different environmental conditions.

The dataset includes images containing X-markers of different sizes, captured in various locations, backgrounds, and lighting conditions. Additionally, objects with visual features similar to X-markers were included to help detection networks distinguish actual markers from ambiguous patterns.

## 2. Dataset Description

The dataset consists of **8,567 real-world images**.

The images were collected under varying conditions, including:

- Different locations and environments.
- Different background appearances.
- Different lighting conditions.
- Variations in X-marker size and position.
- Presence of objects and patterns with visual features similar to X-markers.

| Property | Description |
|---|---|
| Dataset name | X-Marker Object Detection Dataset |
| Total number of images | 8,567 |
| Object class | X-marker |
| Annotation format | Pascal VOC (XML) |
| Annotation tool | LabelImg |
| Image content | Real-world X-markers and visually similar objects |

## 3. Annotation

The X-marker images were annotated using the **LabelImg** annotation tool.

The annotations follow the **Pascal VOC format**, which provides bounding box coordinates and class labels for the objects present in each image.

Each annotation contains:

- Object class name.
- Bounding box coordinates (`xmin`, `ymin`, `xmax`, `ymax`).
- Image dimensions.
- Image filename.

The annotations are stored in XML files corresponding to their respective images.

## 5. Dataset Organization

The dataset uses the Pascal VOC annotation format. Each image is associated with an XML file containing its corresponding object annotations.

A typical dataset structure is illustrated below:

```text
X-Marker-Object-Detection-Dataset/
│
├── JPEGImages/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   ├── image_003.jpg
│   └── ...
│
└── Annotations/
    ├── image_001.xml
    ├── image_002.xml
    ├── image_003.xml
    └── ...
```

## 6. Dataset Access

**The X-Marker Object Detection Dataset is available upon request.**

Researchers interested in using the dataset for academic or research purposes are welcome to contact us to receive the download link.

For access requests and further information, please contact:

**Email:** [omar.dev@th-owl.de](mailto:omar.dev@th-owl.de)

Please include a brief description of your intended research or application in your email.

## 7. Citation

If you use this dataset in your research, please cite the following publication:

Gieseler, O., Gamal, O., Kumar, S., & Roth, H. (2021, February). Camera-Based Surgical Navigation System: Evaluation of Classification and Object Detection CNN Models for X-markers Detection. In *2021 7th International Conference on Mechatronics and Robotics Engineering (ICMRE)* (pp. 209–215). IEEE.

### BibTeX

```bibtex
@inproceedings{gieseler2021camera,
  author    = {Gieseler, O. and Gamal, O. and Kumar, S. and Roth, H.},
  title     = {Camera-Based Surgical Navigation System: Evaluation of Classification and Object Detection CNN Models for X-markers Detection},
  booktitle = {2021 7th International Conference on Mechatronics and Robotics Engineering (ICMRE)},
  pages     = {209--215},
  year      = {2021},
  month     = {February},
  publisher = {IEEE}
}
```

For questions, collaborations, or further information, please contact:

[**omar.dev@th-owl.de**](mailto:omar.dev@th-owl.de)
