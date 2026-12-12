# Cross-System HPC Job Power Prediction Using Machine Learning

**Author:** Tanha Tahseen  
**Institution:** Texas State University  
**Course:** CS 7331 – High-Performance Computing, Fall 2026

## Project Overview

This project investigates cross-system HPC job power prediction using Random Forest and XGBoost. Marconi100 (PM100) serves as the source system, while Fugaku and Adastra are evaluated separately as target systems.

## Research Questions

1. How accurately can a model trained on one HPC system predict job power on another?
2. How much target-system training data is needed to improve prediction accuracy?
3. How does prediction error vary across jobs with different resource requirements?

## Datasets

- [PM100 (Marconi100)](https://doi.org/10.5281/zenodo.8129257)
- [F-DATA (Fugaku)](https://doi.org/10.1038/s41597-025-05633-1)
- [Adastra](https://doi.org/10.5281/zenodo.21834931)

## Experimental Methodology

- Data preprocessing and feature harmonization
- Chronological training, validation, and test splits
- Within-system baseline prediction
- Direct cross-system prediction
- Bias correction and residual adaptation
- Joint training with and without System ID
- Feature ablation and system distinguishability
- Resource-based prediction error analysis
- Supplementary XGBoost experiments

## Running the Experiments

The experimental notebooks are intended to be executed using Google Colab. Download the required datasets from the sources listed above, update the dataset paths in the notebooks, and execute the cells sequentially.

The raw datasets are not included in this repository.

## Main Findings

Direct cross-system prediction performed poorly compared with within-system prediction. Target-specific adaptation produced mixed results. System identification and richer resource features helped improve shared-model prediction for known HPC systems, although reliable generalization across different architectures remains an open challenge.
