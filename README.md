# CCMC-RFAM-DER-
Official implementation of CCMC-RFAM-DER v4.1: Reliability- and Forgetting-Aware Predictive Memory for Continual Learning.

# CCMC-RFAM-DER v4.1

**Reliability- and Forgetting-Aware Predictive Memory for Continual Learning**

## Overview

This repository provides the official Python implementation of CCMC-RFAM-DER v4.1, a continual-learning approach designed to improve memory management and knowledge retention under limited memory budgets.

## Features

- Reliability-aware memory management.
- Forgetting-aware sample selection.
- Predictive memory management.
- Continual learning with experience replay.
- Evaluation on CIFAR-10 and CIFAR-100.

## Requirements

- Python 3.13
- PyTorch 2.11.0
- Torchvision 0.26.0
- NumPy 2.1.3

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the implementation:

```bash
python CCMC-RFAM_DER_v4.1.py
```

Configure the dataset, random seed, memory budget, and other experimental settings inside the Python file as required.

## Datasets

The implementation supports:

- CIFAR-10
- CIFAR-100
- ImageNet100

Obtain the datasets through their official distribution sources.

## Reproducibility

The repository provides the implementation and dependency information required to reproduce the experiments. Refer to the paper for the experimental protocol and reported results.

## Citation

If you use this work, please cite the corresponding research paper:

[ Will be added after paper publication]


