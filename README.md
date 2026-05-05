# MedMNIST Multi-Task Medical Imaging Benchmark

Research-oriented PyTorch project for benchmarking individual vs joint training across MedMNIST datasets using a shared backbone and dataset-specific heads.

## Why this project is eye-catching
This shows advanced ML research thinking, medical imaging knowledge, experiment design, reproducibility, and strong technical communication.

## Architecture
```mermaid
flowchart LR
    A[MedMNIST 2D / 3D Datasets] --> B[Shared Encoder]
    B --> C1[Dataset Head 1]
    B --> C2[Dataset Head 2]
    B --> C3[Dataset Head N]
    C1 --> D[Per-Dataset AUC]
    C2 --> D
    C3 --> D
    D --> E[Experiment Report]
```

## Tech Stack
PyTorch, TorchVision, MedMNIST, MONAI, scikit-learn, Pandas, Matplotlib, Weights & Biases/MLflow optional.

## Key Features
- Individual baseline training and joint multi-task training.
- Dataset-specific classification heads for fair evaluation.
- AUC mean/std across multiple runs.
- Experiment table comparing personal results vs published benchmark values.
- Clear reproducibility scripts and config-driven training.

## Resume Bullet
Developed a reproducible PyTorch benchmark for MedMNIST medical image classification using shared encoders, dataset-specific heads, multi-run AUC evaluation, and individual vs joint training comparisons.
