# Dual-Stage Manifold Purification and Adversarial Representation Learning: A WGAN-GP Critic Pipeline for Highly Imbalanced Intrusion Detection

This repository contains the research notebooks and selected experimental visualizations for an undergraduate thesis on network intrusion detection using data purification, generative modelling, and adversarial representation learning.

## Research Overview

The paper investigates a dual-stage data preparation and representation-learning pipeline for highly imbalanced intrusion-detection datasets. It uses clustering and radius-based benign-traffic purification, generative modelling to address class imbalance, and a Wasserstein Generative Adversarial Network with Gradient Penalty (WGAN-GP). The trained critic is used as a feature encoder for downstream classification.

## Research Pipeline

<div align="center">
  <img src="research_pipeline.png" alt="Research pipeline" width="760">
</div>

## Datasets

| Dataset | Role in the project |
|---|---|
| **CSE-CIC-IDS2018** | Primary benchmark used to develop and evaluate the pipeline. |
| **CIC IIoT 2025** | Second benchmark used to assess the pipeline on industrial IoT traffic. |

Dataset files are not included in this repository. Obtain them from their official providers and review their terms of use.

## Reported Results

| Dataset | Classifier | Macro-F1 |
|---|---|---:|
| CSE-CIC-IDS2018 | XGBoost | **0.9493** |
| CSE-CIC-IDS2018 | RBF-SVM | **0.7832** |
| CIC IIoT 2025 | XGBoost | **0.9251** |
| CIC IIoT 2025 | RBF-SVM | **0.8076** |

These are results reported by the project, not an independent reproduction or guarantee of performance.

## Plots

### CSE-CIC-IDS2018

**Confusion Matrix Comparison — XGBoost vs. RBF-SVM**

![CSE-CIC-IDS2018 confusion matrix comparison](results/CICIDS%202018/dual_confusion_matrix.png)

**Raw Class Distribution**

![CSE-CIC-IDS2018 class distribution](results/CICIDS%202018/eda_class_distribution.png)

### CIC IIoT 2025

**Confusion Matrices — XGBoost and RBF-SVM**

![CIC IIoT 2025 confusion matrices](results/CIC%20IIoT%202025/confusion_matrices.png)

**Raw Class Distribution**

![CIC IIoT 2025 class distribution](results/CIC%20IIoT%202025/eda_class_distribution.png)

## Repository Structure

```text
Network-Intrusion-Detection/
├── README.md
├── .gitignore
├── research_pipeline.png
├── notebooks/
│   ├── CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline.ipynb
│   └── CIC_IIoT_2025_Pipeline.ipynb
└── results/
    ├── CICIDS 2018/
    │   ├── data preparation workflow/
    │   ├── dual_confusion_matrix/
    │   ├── eda_class_distribution/
    │   ├── eda_feature_correlation/
    │   └── wgan_gp_training/
    └── CIC IIoT 2025/
        ├── confusion_matrices/
        ├── eda_class_distribution/
        ├── eda_feature_correlation/
        └── wgan_training/
```

## Notebooks

| Notebook | Dataset | Description |
|---|---|---|
| [`CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline.ipynb`](notebooks/CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline.ipynb) | CSE-CIC-IDS2018 | Data exploration, benign purification, generative balancing, WGAN-GP training, feature extraction, and classifier evaluation. |
| [`CIC_IIoT_2025_Pipeline.ipynb`](notebooks/CIC_IIoT_2025_Pipeline.ipynb) | CIC IIoT 2025 | Adaptation and evaluation of the pipeline on the IIoT benchmark. |

## Reproducibility Notes

The notebooks may require changes to file paths, package versions, and runtime settings before they can be run in a new environment. Raw datasets and trained model checkpoints are not included in this repository.

<div align="center">
  <strong>Undergraduate Thesis · Network Security · Intrusion Detection</strong>
</div>
