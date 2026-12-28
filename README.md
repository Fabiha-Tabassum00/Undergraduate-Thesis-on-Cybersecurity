# Thesis Title: Dual-Stage Manifold Purification and Adversarial Representation Learning: A WGAN-GP Critic Pipeline for Highly Imbalanced Intrusion Detection

This repository contains the research notebooks and undergraduate thesis for a network intrusion detection study using data purification, generative modelling, and adversarial representation learning.

## Research overview

The project investigates a dual-stage data preparation and representation-learning pipeline for highly imbalanced intrusion-detection datasets. It uses clustering/radius-based benign-traffic purification and generative modelling to address class imbalance, followed by a Wasserstein Generative Adversarial Network with Gradient Penalty (WGAN-GP) critic used as a feature encoder.

### Datasets

- **CSE-CIC-IDS2018** — network traffic dataset used for the primary pipeline.
- **CIC IIoT 2025** — industrial IoT intrusion-detection dataset used to assess the pipeline on a second benchmark.

Please obtain datasets from their official providers and review their terms of use. Dataset files are intentionally not included in this repository.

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
        │   ├── class_distribution.png
        │   ├── training_curve.png
        │   └── confusion_matrix.png
        │
        └── cic_iiot_2025/
            ├── class_distribution.png
            ├── training_curve.png
            └── confusion_matrix.png
    
```


## Notebooks

| Notebook | Purpose |
|---|---|
| `CICIDS_2018_WGAN_GP_Intrusion_Detection_Pipeline.ipynb` | WGAN-GP-based intrusion-detection pipeline for CSE-CIC-IDS2018. |
| `CIC_IIoT_2025_Pipeline.ipynb` | Pipeline adaptation and validation using CIC IIoT 2025. |

The notebooks are research artifacts and may require changes to file paths, package versions, and runtime settings before they can be run in a new environment. Review the notebook cells and the notes below before treating the results as independently reproducible.

## Reported results

The thesis reports the following macro-F1 scores:

| Dataset | Classifier | Macro-F1 |
|---|---|---:|
| CSE-CIC-IDS2018 | XGBoost | 0.9493 |
| CSE-CIC-IDS2018 | RBF-SVM | 0.7832 |
| CIC IIoT 2025 | XGBoost | 0.9251 |
| CIC IIoT 2025 | RBF-SVM | 0.8076 |

These are results reported by the testing period of the thesis; consult the thesis and notebook outputs for experimental details, evaluation setup, and limitations.

## Environment and usage

The notebooks were developed for a Python/Jupyter environment. Exact dependency versions and hardware requirements may vary.

1. Clone or download this repository.
2. Obtain the datasets from their official sources and place them in a local data directory.
3. Open the relevant notebook in JupyterLab, Jupyter Notebook, or Google Colab.
4. Update dataset and output paths in the configuration cells.
5. Install the Python packages imported by the notebook.
6. Run the notebook cells in order, checking intermediate outputs and metrics.

Do not commit raw datasets, generated samples, model checkpoints, credentials, or private files.

## Reproducibility notes

- Dataset locations and output directories are environment-specific and may need to be configured.
- Large datasets and model artifacts are not stored in this repository.
- Review the notebook execution order and any saved error notes before running the complete pipeline.
- A successful run in a different environment may require dependency adjustments and additional debugging.
- Reported metrics should be interpreted in the context of the thesis's preprocessing, train/test split, and evaluation methodology.

## Data and citation

Please cite the original dataset publications/providers and any third-party libraries used when building on this work. Add the complete bibliographic references from the thesis here before making the repository public.

## License

No license is currently specified. Unless a license is added, others do not automatically receive permission to reuse, modify, or redistribute the code. Check the dataset terms separately; a repository license does not override dataset licenses or terms of use.
