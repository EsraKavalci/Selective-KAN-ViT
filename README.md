# Selective KAN Integration in Vision Transformers

Official research code for the study:

**Selective KAN Integration in Vision Transformers:
A Full-Factorial Analysis of Patch Embedding,
Attention, and Feed-Forward Nonlinearization**

Authors: Esra Kavalcı Yılmaz and Kemal Adem

## Overview

This study systematically investigates the individual
and combined effects of integrating Kolmogorov–Arnold
Networks (KANs) into three components of the Vision
Transformer (ViT) architecture:

- Patch Embedding
- Attention
- Feed-Forward Network (FFN)

A 2³ full-factorial experimental design is employed
to evaluate eight architectural configurations.

## Model Architectures

| Model | Patch KAN | Attention KAN | FFN KAN |
|---|---|---|---|
| Standard ViT | No | No | No |
| ViT-KANPatch | Yes | No | No |
| ViT-KANAttention | No | Yes | No |
| ViT-KANFFN | No | No | Yes |
| ViT-KANPatch+KANAttention | Yes | Yes | No |
| ViT-KANPatch+KANFFN | Yes | No | Yes |
| ViT-KANAttention+KANFFN | No | Yes | Yes |
| Full-KAN-ViT | Yes | Yes | Yes |

## Datasets

The study evaluates two image classification datasets:

| Dataset | Classes | Images |
|---|---:|---:|
| Cashew (CCMT subset) | 3 | 4,091 |
| Brain Tumor (CT subset) | 2 | 4,618 |

Dataset sources:

- [Crop Pest and Disease Detection (CCMT)](https://www.kaggle.com/datasets/nirmalsankalana/crop-pest-and-disease-detection)
- [Brain Tumor Multimodal Image Dataset](https://www.kaggle.com/datasets/murtozalikhon/brain-tumor-multimodal-image-ct-and-mri)

## Experimental Framework

- Stratified five-fold cross-validation
- Repeated cross-validation with three random seeds
- Full-factorial effect analysis
- Bootstrap confidence intervals
- PCA-based representation analysis
- Effective Rank and Participation Ratio
- Linear Probe evaluation
- Data efficiency analysis
- Computational complexity analysis

## Repository Contents

- [Brain_Tumor.ipynb](Brain_Tumor.ipynb):
  Brain Tumor classification experiments.

The Cashew experiment notebook will be added separately.

## Usage

1. Download and organize the corresponding dataset.
2. Open the notebook using Google Colab or Jupyter.
3. Install the required dependencies.
4. Configure the dataset and output paths.
5. Execute the notebook cells sequentially.

A GPU runtime is recommended. The original experiments
were conducted using an NVIDIA A100 GPU.

## Reproducibility

The random seeds used in the original Brain Tumor
experiments are provided in the notebook.

Exact numerical reproduction may depend on dataset
ordering, software versions, and hardware settings.

The evaluation protocol uses image-level splitting;
patient-level or source-level independence is not guaranteed.

## Acknowledgments

The KAN implementation is based on
[FastKAN](https://github.com/ZiyaoLi/fast-kan).
