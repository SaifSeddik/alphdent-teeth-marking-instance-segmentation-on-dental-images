# AlphaDent: Teeth Marking – Instance Segmentation on Dental Images

Automated tooth pathology detection and segmentation using intraoral photographs.

**Competition / Dataset:** [AlphaDent – Teeth Marking](https://www.kaggle.com/competitions/alpha-dent)

---

## Authors

- Saifallah Mohamed Sayed
- Ahmed Hesham Emara
- Ali Mahmoud Sobhy
- Mustafa Elkaranshawy

---

## Overview

This project addresses the AlphaDent competition, which requires detecting and segmenting dental pathologies from intraoral photographs. The proposed pipeline combines instance segmentation with hierarchical classification:

- YOLOv8x-Seg detects and segments four main pathology categories.
- A ResNet18 classifier separates the six types of caries.

---

## Key Details

| Aspect | Detail |
|---|---|
| **Data source** | High-resolution intraoral DSLR photographs from 295 patients |
| **Training/validation images** | More than 1,200 |
| **Task** | Instance segmentation of tooth pathologies |
| **Original classes** | Nine pathology classes |
| **Model classes** | Four main categories plus six caries subcategories |

---

## Pathology Classes

The dataset includes nine pathology classes, including:

- **Abrasion** – mechanical wear of hard dental tissue
- **Filling** – dental restorations
- **Crown** – metal-ceramic, ceramic, zirconium, and other crown restorations
- **Caries** – multiple classes based on location and severity

![Pathology classes](assets/image.png)

---

## Data Splits and Labeling

- The training and validation split is performed **by patient**, preventing images from the same patient from appearing in both sets.
- Test images come from a newer period, and test labels remain withheld for leaderboard evaluation.
- Annotations use instance masks/polygons and text files containing normalized boundary coordinates.

![Class distribution](assets/image-1.png)

---

## Evaluation Metric

- The primary metric is **mean Average Precision at an IoU threshold of 0.50 (mAP@50)** across all pathology classes.
- Additional stricter IoU thresholds may be used for further evaluation.

---

## Proposed Approach

### Segmentation

- YOLOv8x-Seg detects and segments the four main classes: Abrasion, Filling, Crown, and Caries.
- The six caries subclasses are initially combined into a single `Caries` class.

### Hierarchical Classification

- Segmented caries regions are passed to a ResNet18 classifier.
- The classifier predicts the original six caries subclasses.

![Model architecture](assets/model.png)

---

## Results

### Initial Segmentation Results

![Segmentation results](assets/seg-results.png)

### Classifier Results

![Classifier results](assets/classifier.png)

### Competition Placement

The team achieved second place on the competition leaderboard.

![Competition rank](assets/rank.png)

---

## How to Get Started

1. Download the training, validation, label, and test datasets from Kaggle.
2. Analyze class distributions and consider class merging or class weighting.
3. Preprocess images through resizing, normalization, and augmentation.
4. Download the trained models from [Google Drive](https://drive.google.com/drive/folders/1FN3Z2mDSt_CHtEFwxHIlL0YfVJQQFNzr?usp=sharing).
5. Train or fine-tune the models and evaluate them using mAP@50.
6. Generate predictions for the withheld test set and submit them to the Kaggle leaderboard.

---

## References

- Sosnin, Evgeniy I., et al. [“AlphaDent: A dataset for automated tooth pathology detection”](https://www.kaggle.com/competitions/alpha-dent), 2025.
- [Segment Any Tooth](https://www.sciencedirect.com/science/article/pii/S1991790225000030).
