
# Saudi Coffee Leaf Disease Detection 🌱

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp16126109-blue)](https://doi.org/10.3390/app16126109)
![Research](https://img.shields.io/badge/Research-Published-success)
![Python](https://img.shields.io/badge/Python-3776AB)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-Computer%20Vision-orange)

## Overview

A master's research project exploring deep learning for automated coffee leaf disease screening and visible severity assessment in Saudi Arabia.

The project supports precision agriculture by investigating the effectiveness of computer vision under local agricultural field conditions.

## Research Objectives

- Distinguish healthy and affected coffee leaves.
- Identify disease and pest damage categories.
- Classify visible symptom severity.
- Evaluate the impact of dataset integration on model performance.

## Methodology

The hierarchical framework consists of three classification tasks:

1. Binary health status classification.
2. Disease and pest damage classification.
3. Visible severity classification.

Three convolutional neural network (CNN) architectures were evaluated using transfer learning:

- ResNet50
- DenseNet121
- EfficientNet-B0

Experiments were conducted across two data configurations:

- **Saudi-only:** 550 field-collected coffee leaf images from Jazan, Saudi Arabia.
- **Integrated:** Saudi images combined with selected samples from publicly available datasets.

Grad-CAM was used to support qualitative model interpretation.

## Research Framework

![Hierarchical Research Framework](research-framework.png)

*Figure 1. Proposed hierarchical classification framework.*

Source: [AlFrhan & Almaleh (2026)](https://doi.org/10.3390/app16126109), Applied Sciences.

## Results

| Classification Task | Saudi-only | Integrated | Improvement |
|---|---:|---:|---:|
| Health Status | 96.47% | 99.74% | +3.27 pp |
| Disease | 68.66% | 97.76% | +29.10 pp |
| Visible Severity | 78.12% | 97.37% | +19.25 pp |

Values represent the best reported test accuracy for each task and experimental phase. Improvements are expressed in percentage points (pp).

### Performance Comparison

![Model Performance Comparison](performance-comparison.png)

*Comparison of test accuracy between Saudi-only and integrated data experiments.*

### Key Findings

- Dataset integration improved classification performance across all three tasks.
- Disease classification showed the largest improvement following dataset expansion.
- Limited data availability and class imbalance presented challenges for fine-grained disease recognition.
- Further validation is required before real-world agricultural deployment.

## My Contributions

- Research methodology and experimental design
- Data preparation and curation
- Deep learning model implementation
- Model training and evaluation
- Performance analysis and visualization
- Qualitative model interpretation
- Scientific manuscript preparation

## Technical Skills

- Python
- Deep Learning
- Computer Vision
- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Data Preprocessing
- Data Analysis and Visualization
- Model Evaluation
- Explainable AI (Grad-CAM)
- Scientific Research

## Publication

**Authors:** Lujain Awad AlFrhan and Abdulaziz Almaleh

**Journal:** Applied Sciences, 2026, 16(12), 6109.

**DOI:** [10.3390/app16126109](https://doi.org/10.3390/app16126109)

[Read the published research paper](https://doi.org/10.3390/app16126109)

## Data Availability & Privacy

Access to the original Saudi dataset is subject to data-sharing restrictions agreed with the Jazan Coffee Cooperative.

Private field images and associated data are not included in this repository.

Public datasets referenced in the study:

- [JMuBEN](https://doi.org/10.17632/t2r6rszp5c.1)
- [JMuBEN2](https://doi.org/10.17632/tgv3zb82nd.1)

## Repository Status

This repository serves as a research portfolio showcasing the published methodology, experimental findings, and research contributions.

The original dataset, research code, and trained model weights are not distributed through this repository.
