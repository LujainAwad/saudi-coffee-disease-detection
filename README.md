
# Saudi Coffee Leaf Disease Detection 🌱

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp16126109-blue)](https://doi.org/10.3390/app16126109)
![Research](https://img.shields.io/badge/Research-Published-success)
![Python](https://img.shields.io/badge/Python-3776AB)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-Computer%20Vision-orange)

## Overview

A master's research project exploring deep learning for automated coffee leaf disease screening and visible severity assessment in Saudi Arabia.

The project supports precision agriculture and investigates the effectiveness of computer vision under local field conditions.

## Research Objectives

- Distinguish healthy and affected coffee leaves.
- Identify disease and pest damage categories.
- Classify visible symptom severity.
- Evaluate the impact of dataset integration on model performance.

## Methodology

The hierarchical framework consists of three classification tasks:

1. Binary health status classification
2. Disease and pest damage classification
3. Visible severity classification

Three CNN architectures were evaluated using transfer learning:

- ResNet50
- DenseNet121
- EfficientNet-B0

Experiments compared two data configurations:

- Saudi-only dataset: 550 field-collected images.
- Integrated dataset: Saudi images combined with selected public dataset samples.

Grad-CAM was used for qualitative model interpretation.

## Results

| Classification Task | Saudi-only | Integrated |
|---|---:|---:|
| Health Status | 96.47% | 99.74% |
| Disease | 68.66% | 97.76% |
| Visible Severity | 78.12% | 97.37% |

Values represent the best reported test accuracy for each task and experimental phase.

These results demonstrate the potential of dataset expansion. They do not establish real-world deployment performance.

### Performance Comparison

![Model Performance Comparison](performance-comparison.png)

*Comparison of test accuracy between Saudi-only and integrated data experiments.*

## My Contributions

- Research methodology and experimental design
- Data preparation and curation
- Deep learning model implementation
- Performance analysis and visualization
- Scientific manuscript preparation

## Skills

Python · Deep Learning · Computer Vision · Transfer Learning · Data Analysis · Model Evaluation · Explainable AI · Scientific Research

## Publication
**Journal:** Applied Sciences, 2026, 16(12), 6109.

[Read the published research paper](https://doi.org/10.3390/app16126109)

## Data Availability & Privacy

The original Saudi dataset is restricted under the data-sharing agreement with the Jazan Coffee Cooperative.

Private field images and associated data are not included in this repository.

Public datasets referenced in the study:

- [JMuBEN](https://doi.org/10.17632/t2r6rszp5c.1)
- [JMuBEN2](https://doi.org/10.17632/tgv3zb82nd.1)
