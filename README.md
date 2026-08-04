# Puzzle-Net: A Continuous-Time Deep Learning Architecture for Left Ventricular Segmentation

Official PyTorch implementation of **Puzzle-Net**, a novel continuous-time neural architecture for automatic left ventricular (LV) segmentation in echocardiography videos.

Puzzle-Net integrates **Liquid Time-Constant Networks (LTCNs)** with a U-Net-based encoder-decoder framework to explicitly model the temporal dynamics of cardiac motion. Unlike conventional frame-wise segmentation methods, the proposed architecture maintains a continuous hidden state across video frames, resulting in temporally coherent predictions while preserving high spatial segmentation accuracy.

---

# Abstract

Accurate segmentation of the left ventricle from echocardiographic sequences is essential for quantitative cardiac assessment and clinical diagnosis. Although convolutional neural networks have achieved remarkable performance in medical image segmentation, most existing approaches process each frame independently, often producing temporally inconsistent predictions that fail to reflect the smooth physiological motion of the heart.

To address this limitation, we propose **Puzzle-Net**, a continuous-time segmentation architecture that combines a U-Net encoder-decoder backbone with **Liquid Time-Constant Networks (LTCNs)**. By modeling latent cardiac dynamics through continuous-time state transitions, Puzzle-Net captures temporal dependencies between consecutive frames without relying solely on discrete recurrent updates.

The proposed framework produces smoother segmentation boundaries, improved temporal consistency, and enhanced robustness against motion artifacts commonly observed in echocardiography. Extensive experiments on publicly available cardiac ultrasound datasets demonstrate that Puzzle-Net consistently improves segmentation quality while maintaining physiologically meaningful temporal behavior throughout the cardiac cycle.

---

# Key Features

- Continuous-time temporal modeling using **Liquid Time-Constant Networks (LTCNs)**
- U-Net based encoder-decoder architecture
- End-to-end training for echocardiography video segmentation
- Improved temporal consistency across cardiac cycles
- Modular PyTorch implementation
- Easily extensible for future architectures and datasets

---

# Repository Structure

```
Puzzle-Net-main/
│
├── Main/
│   └── main
│
├── Puzzle-Net/
│   ├── EchoNetPuzzleDataset
│   ├── LTCCell
│   ├── PuzzleNet
│   ├── UNetEncoder
│   └── UNetDecoder
│
├── Metrics/
│   ├── BCEWithLogitsDiceLoss
│   ├── EarlyStopping
│   ├── dice_coeff
│   └── iou_coeff
│
├── Train/
│   └── train_one_epoch
│
├── Validation/
│   └── validate_one_epoch
│
├── dependencies
├── Run
└── README.md
```

---

# Installation

We recommend using a dedicated Python virtual environment.

## 1. Clone the repository

```bash
git clone https://github.com/YourUsername/Puzzle-Net.git

cd Puzzle-Net
```

## 2. Create a virtual environment

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

### Windows

```bash
python -m venv venv

.\venv\Scripts\activate
```

## 3. Install Required Packages

Puzzle-Net relies on several Python libraries, which are listed in the `dependencies` file. Install the required packages before running the project.

The main dependencies include:

- PyTorch
- TorchVision
- NumPy
- Pandas
- OpenCV
- Pillow
- Matplotlib
- tqdm

You can install them manually using pip, for example:

```bash
pip install torch torchvision numpy pandas opencv-python pillow matplotlib tqdm
```

> **Note:** Make sure that the installed PyTorch version is compatible with your CUDA toolkit (if GPU acceleration is used). Please refer to the official PyTorch installation guide for the appropriate installation command.
# Training

The project entry point is the **Run** script located in the root directory.

To start training, simply execute

```bash
python Run
```

The training pipeline automatically initializes

- Dataset loader
- Puzzle-Net model
- Loss functions
- Optimizer
- Training loop
- Validation loop
- Evaluation metrics

Please ensure that the dataset paths are correctly configured before launching the training process.

---

# Evaluation Metrics

The implementation supports several commonly used segmentation metrics, including

- Dice Similarity Coefficient (DSC)
- Intersection over Union (IoU)
- Binary Cross-Entropy + Dice Loss
- Early Stopping utilities

Additional metrics can be easily integrated into the `Metrics/` directory.

---

# Model Overview

Puzzle-Net consists of four principal components:

1. **U-Net Encoder**

   Extracts hierarchical spatial representations from each echocardiography frame.

2. **Liquid Time-Constant Cell (LTCCell)**

   Models the continuous temporal evolution of cardiac motion through adaptive neural dynamics.

3. **Temporal State Propagation**

   Maintains a continuous hidden representation throughout the cardiac sequence.

4. **U-Net Decoder**

   Reconstructs high-resolution segmentation masks by combining spatial and temporal information.

The resulting architecture effectively captures both anatomical appearance and temporal cardiac dynamics.

---

# Datasets

Puzzle-Net has been designed for echocardiography video segmentation and can be trained on publicly available datasets such as

- CAMUS
- EchoNet-Dynamic

Users are responsible for complying with the respective licenses and usage agreements of each dataset.

---


# Acknowledgements

This implementation is built upon several outstanding open-source projects.

- **PyTorch** for the deep learning framework.
- **Liquid Time-Constant Networks (LTCNs)** introduced by Hasani et al.
- Public echocardiography datasets including CAMUS and EchoNet-Dynamic.

We sincerely thank the authors of these projects for making their work publicly available.

---

# License


This repository accompanies a manuscript currently under peer review.

The source code is made publicly available to facilitate reproducibility during the review process.

A formal open-source license will be added upon publication of the associated paper.

Until then, all rights are reserved by the authors.
---

# Contact

For questions, suggestions, or collaborations, please contact

**M.hajizadeh**

M.hajizadeh9497@gmail.com
