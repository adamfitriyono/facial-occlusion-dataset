
# Facial Occlusion Dataset
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25691943.svg)](https://doi.org/10.5281/zenodo.25691943)

## 1. Overview

The Facial Occlusion Dataset is a curated multi-class object
detection dataset developed for research on facial occlusion
and deep learning-based object detection.

The dataset focuses on four categories of accessories that
may cause facial occlusion: mask, sunglasses, hat, and helmet.

These images were collected from several publicly available datasets on the Roboflow Universe platform, then sorted, standardized, and combined into a single, integrated dataset.

The dataset was prepared to support experimental research
on YOLO-based object detection and Knowledge Distillation.

## 2. Dataset Statistics

| Dataset Split | Images | Percentage |
|---|---:|---:|
| Training | 1,919 | 80.13% |
| Validation | 238 | 9.94% |
| Testing | 238 | 9.94% |
| **Total** | **2,395** | **100%** |

- Dataset name: Facial Occlusion Dataset
- Dataset version: 1
- Task: Multi-class object detection
- Annotation type: Bounding box
- Annotation format: YOLO
- Number of classes: 4

## 3. Object Classes

| Class ID | Class Name | Description |
|---:|---|---|
| 0 | mask | Face mask worn by a person |
| 1 | sunglasses | Sunglasses worn by a person |
| 2 | hat | Hat or cap worn by a person |
| 3 | helmet | Helmet worn by a person |

## 4. Dataset Sources

The original images and annotations were obtained from
the following Roboflow Universe datasets.

### 4.1 Sunglasses

- Dataset: sunglasses face Computer Vision Dataset
- Creator: Acne Detection
- Version: 1
- License: CC BY 4.0
- URL: https://universe.roboflow.com/acne-detection-gfgvp/sunglasses-face-5uda4/dataset/1

### 4.2 Hat

**Source 1**

- Dataset: hat Computer Vision Dataset
- Creator: odh
- Version: 1
- License: CC BY 4.0
- URL: https://universe.roboflow.com/odh/hat-7a0xl/dataset/1

**Source 2**

- Dataset: Hat Computer Vision Dataset
- Creator: z Firewood House
- Version: 1
- License: CC BY 4.0
- URL: https://universe.roboflow.com/z-firewood-house/hat-h2cm3/dataset/1

### 4.3 Mask

**Source 1**

- Dataset: Mask Computer Vision Dataset
- Creator: test-jvpjm
- Version: 1
- License: CC BY 4.0
- URL: https://universe.roboflow.com/test-jvpjm/mask-nqlzu/dataset/1

**Source 2**

- Dataset: Mask Computer Vision Dataset
- Creator: personal
- Version: 1
- License: CC BY 4.0
- URL: https://universe.roboflow.com/personal-lou6r/mask-vo9li/dataset/1

### 4.4 Helmet

- Dataset: Helmet Computer Vision Model
- Creator: HUANG SHUAI
- Version: 17
- License: CC BY 4.0
- URL: https://universe.roboflow.com/helmet-eiou6/helmet-ariwo/dataset/17

## 5. Dataset Curation and Preparation

The source datasets were curated to ensure consistency
with the research objectives.

The dataset preparation process included:

1. Collection of images and annotations from the source
   datasets.
2. Selection of images containing people wearing the
   target accessories.
3. Exclusion of images that did not meet the research
   criteria.
4. Review and standardization of bounding box annotations.
5. Harmonization of class names and class IDs.
6. Integration of the curated data into a unified dataset.
7. Dataset integrity and duplicate checks, including
   cross-split duplicate checks.
8. Preparation of training, validation, and testing subsets.

The resulting dataset contains 2,395 images distributed
across four object classes and only target accessories actually worn by people were
considered valid annotation objects.

## 6. Dataset Structure

```text
facial_occlusion_dataset/
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
└── data.yaml
```

## 7. License and Attribution

The source datasets are attributed to their respective
original creators and providers listed in Section 4.

The source datasets are licensed under
the Creative Commons Attribution 4.0 International
(CC BY 4.0) license.

License information:
https://creativecommons.org/licenses/by/4.0/

All applicable original attribution and copyright
notices must be retained.

The dataset curator does not claim original authorship
or exclusive ownership of the source images.

## 8. Limitations and Intended Use

This dataset is intended for object detection research
involving facial and head accessories.

The annotations identify accessory objects rather than
the exact visible or occluded facial regions.

The presence of an accessory does not necessarily
indicate that a specific facial region is occluded.

The dataset is not designed for facial identification
or biometric recognition.

## 9. Citation

If you use this curated dataset in your research,
please cite this dataset release and acknowledge
the original dataset sources.

```bibtex
@dataset{fitriyono_2026_25691943,
  author       = {Fitriyono, Adam},
  title        = {Facial Occlusion Dataset},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = 1,
  doi          = {10.5281/zenodo.25691943},
  url          = {https://doi.org/10.5281/zenodo.25691943},
}
```

## 10. Acknowledgments

We acknowledge the original dataset creators and
Roboflow Universe for providing the source datasets
used in the curation process.
