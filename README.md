# Using a Collated Cybersecurity Dataset for Machine Learning and Artificial Intelligence

This repository contains the Python/PyTorch implementation of the research paper [Using a Collated Cybersecurity Dataset for Machine Learning and Artificial Intelligence](https://arxiv.org/pdf/2108.02618v1) by Erik Hemberg and Una-May O'Reilly. The paper introduces BRON, a collated cybersecurity dataset, and demonstrates its utility in enhancing Artificial Intelligence (AI) and Machine Learning (ML) applications for cybersecurity tasks such as threat prediction and behavioral modeling.

## Table of Contents
- [Introduction](#introduction)
- [Dataset: BRON](#dataset-bron)
- [Core Concepts](#core-concepts)
- [Repository Overview](#repository-overview)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Results](#results)
- [Contributing](#contributing)
- [References](#references)

---

## Introduction

AI and ML play crucial roles in modern cybersecurity, enabling tasks like anomaly detection, behavioral analysis, and predictive modeling. The paper introduces **BRON**, a dataset that integrates public threat and vulnerability behavioral data, and explores its potential for:
1. Predicting related threat techniques and attack patterns.
2. Supporting advanced AI/ML applications by leveraging behavioral knowledge.

This repository provides an implementation of the core methodologies described in the paper using Python and PyTorch.

---

## Dataset: BRON

**BRON** (Behavioral Repository of Network) is a curated dataset that aggregates threat intelligence and behavioral data from publicly available sources. The dataset captures relationships between:
- Cyber threat techniques
- Attack tactics
- Vulnerability behaviors

BRON is specifically designed to assist researchers and practitioners in building models that can infer relationships, predict threats, and analyze vulnerabilities at a deeper level.

---

## Core Concepts

The implementation focuses on the following concepts from the paper:

1. **Threat Relationship Modeling**:
   - Using graph-based representations of the BRON dataset to capture relationships between attack techniques and tactics.
   - Predicting associated attack patterns using machine learning techniques.

2. **Behavioral Knowledge Utilization**:
   - Leveraging the behavioral data in BRON to train AI/ML models for anomaly detection and predictive analysis.

3. **Application of PyTorch for Graph-based ML**:
   - Utilizing advanced graph learning techniques to process the relational data in BRON.
   - Implementing models to predict attack patterns and assess vulnerability behaviors.

---

## Repository Overview

This repository contains the following key components:

```
├── data/
│   └── bron_dataset/          # Scripts for downloading and preparing the BRON dataset
├── models/
│   └── graph_model.py         # PyTorch implementation of the graph-based model
├── notebooks/
│   └── analysis.ipynb         # Jupyter notebook for exploratory data analysis
│   └── training.ipynb         # Notebook for training and evaluating the model
├── utils/
│   └── data_preprocessing.py  # Data preprocessing utilities for BRON
│   └── evaluation.py          # Metrics and evaluation scripts
├── requirements.txt           # Dependencies for the project
└── README.md                  # Project documentation
```

---

## Setup and Installation

To use this implementation, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/bron-cybersecurity-ml.git
   cd bron-cybersecurity-ml
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Download and prepare the BRON dataset:
   ```bash
   python data/bron_dataset/download_data.py
   python data/bron_dataset/prepare_data.py
   ```

---

## Usage

### 1. Exploratory Data Analysis
Explore the BRON dataset and its structure using the provided Jupyter notebook:
```bash
jupyter notebook notebooks/analysis.ipynb
```

### 2. Model Training
Train the graph-based model to predict threat techniques and attack patterns:
```bash
jupyter notebook notebooks/training.ipynb
```

### 3. Evaluation
Evaluate the trained model using the provided metrics:
```bash
python utils/evaluation.py --model_path <path_to_model> --test_data <path_to_test_data>
```

---

## Results

The implementation demonstrates the following key results, as highlighted in the paper:
- The graph-based model can effectively predict relationships between threat techniques and attack patterns.
- Leveraging the behavioral knowledge in BRON improves the model's ability to generalize and detect complex threat behaviors.

Detailed results and visualizations can be found in the `notebooks/training.ipynb` notebook.

---

## Contributing

Contributions to this project are welcome! If you would like to report issues, suggest new features, or submit a pull request, please follow the [CONTRIBUTING.md](CONTRIBUTING.md) guidelines.

---

## References

For more details, refer to the original research paper:  
[Using a Collated Cybersecurity Dataset for Machine Learning and Artificial Intelligence](https://arxiv.org/pdf/2108.02618v1) by Erik Hemberg and Una-May O'Reilly.