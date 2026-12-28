<div align="center">

# Thesis Title: Dual-Stage Manifold Purification and Adversarial Representation Learning: A WGAN-GP Critic Pipeline for Highly Imbalanced Intrusion Detection


### Data Purification · Generative Balancing · Adversarial Representation Learning

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Research](https://img.shields.io/badge/Focus-Cybersecurity-6A5ACD)](#research-overview)
[![Status](https://img.shields.io/badge/Project-Research%20Implementation-168B75)](#repository-structure)

**An experimental WGAN-GP-based pipeline for learning useful representations from highly imbalanced network intrusion-detection data.**

</div>

---

## Overview

This repository accompanies an undergraduate research project investigating a dual-stage data-preparation and adversarial representation-learning pipeline for network intrusion detection.

The approach combines:

1. **Benign-traffic purification** using clustering and radius-based selection.
2. **Class-imbalance mitigation** using generative modelling.
3. **Adversarial representation learning** with a Wasserstein Generative Adversarial Network with Gradient Penalty (WGAN-GP).
4. **Downstream evaluation** using XGBoost and an RBF-kernel Support Vector Machine (SVM).

The WGAN-GP critic is also used as a feature encoder to produce a 128-dimensional representation for downstream classification.

## Research pipeline

```text
Network traffic datasets
          │
          ▼
Exploratory data analysis
          │
          ▼
Benign-traffic purification
(FCM clustering + radius-based selection)
          │
          ▼
Class-imbalance handling
(CTGAN / TVAE where applicable)
          │
          ▼
Conditional WGAN-GP training
          │
          ▼
Critic-based feature extraction
(128-dimensional representation)
          │
          ▼
Downstream classification
(XGBoost and RBF-SVM)
          │
          ▼
Evaluation and visualisation
```

## Datasets

| Dataset | Role in the project |
|---|---|
| **CSE-CIC-IDS2018** | Primary benchmark used to develop and evaluate the pipeline. |
| **CIC IIoT 2025** | Second benchmark used to assess the pipeline on industrial IoT traffic. |

> **Data availability:** Dataset files are not included in this repository. Obtain them from their official providers and review their terms of use before downloading or using them. Do not upload raw datasets or redistributed copies unless the applicable terms explicitly permit it.

## Reported results

The research reports the following macro-averaged F1 scores for the downstream classifiers:

| Dataset | Classifier | Macro-F1 |
|---|---:|---:|
| CSE-CIC-IDS2018 | XGBoost | **0.9493** |
| CSE-CIC-IDS2018 | RBF-SVM | 0.7832 |
| CIC IIoT 2025 | XGBoost | **0.9251** |
| CIC IIoT 2025 | RBF-SVM | 0.8076 |

These are the results reported by the project, not an independent reproduction or guarantee of performance. Please consult the notebooks for the experimental workflow and evaluation details.

## Repository structure

```text
Network-Intrusion-Detection/
│
├── README.md
├── .gitignore
│
├── notebooks/
│   ├── CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline_GitHub.ipynb
│   └── CIC_IIoT_2025_Pipeline_GitHub.ipynb
│
└── results/
    └── plots/
        ├── cicids_2018/
        └── cic_iiot_2025/
```

## Notebooks

| Notebook | Dataset | Description |
|---|---|---|
| [`CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline_GitHub.ipynb`](notebooks/CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline_GitHub.ipynb) | CSE-CIC-IDS2018 | Data exploration, benign purification, generative balancing, WGAN-GP training, feature extraction, and classifier evaluation. |
| [`CIC_IIoT_2025_Pipeline_GitHub.ipynb`](notebooks/CIC_IIoT_2025_Pipeline_GitHub.ipynb) | CIC IIoT 2025 | Adaptation and evaluation of the intrusion-detection pipeline on the IIoT benchmark. |

## Experimental visualisations

Selected figures generated during the experiments are organised by dataset:

- `results/plots/cicids_2018/`
- `results/plots/cic_iiot_2025/`

Suggested figures include:

- Class distributions before and after balancing
- Benign-traffic purification or clustering visualisations
- WGAN-GP training curves
- Confusion matrices
- Per-class performance plots
- Model-comparison charts

Add figures to this section as they are committed. For example:

```markdown
### CSE-CIC-IDS2018 — Model comparison

![CSE-CIC-IDS2018 model comparison](results/plots/cicids_2018/model_comparison_macro_f1.png)
```

Use the exact filenames present in your repository. Include only clear, relevant plots and check them for private paths, usernames, student IDs, or other sensitive information before publishing.

## Running the notebooks

The notebooks are intended to be run locally after the required datasets and dependencies have been arranged.

1. Clone or download this repository.
2. Install the Python packages imported by the notebook you intend to run.
3. Obtain the relevant dataset from its official provider.
4. Configure the dataset and output paths as described in the setup cells.
5. Run the notebook cells in order.

The datasets, model checkpoints, and other generated artifacts are intentionally excluded from the repository. Exact package versions and hardware requirements may need to be adjusted for your environment.

> **Reproducibility note:** The notebooks have been prepared for sharing, but have not been verified as fully executable from a fresh environment end-to-end. In particular, check the IIoT notebook's CTGAN balancing and critic-feature extraction steps, and confirm the required model/training cells have run before feature extraction. Treat reported results as project-reported until independently reproduced.

## Tools and methods

- **Python** and **Jupyter Notebook**
- **Pandas** and **NumPy** for data handling
- **Scikit-learn** for preprocessing and evaluation
- **scikit-fuzzy** for fuzzy clustering
- **CTGAN / TVAE** for generative data balancing where applicable
- **WGAN-GP** for adversarial learning
- **XGBoost** and **RBF-SVM** for downstream classification
- **Matplotlib** for visualisation

The notebooks are the source of truth for the exact imports and implementation details.

## Responsible use and citation

This repository is provided for research and educational purposes. Respect the dataset providers' licenses and terms, and verify the permissions needed to share code and figures associated with collaborative academic work.

If you use or adapt this work, cite the relevant dataset papers and the original methods/packages, and refer to the accompanying research work where appropriate. Add the full bibliographic references here before public release.

---

<div align="center">

**Undergraduate research project · Network Security · Intrusion Detection**

</div>
