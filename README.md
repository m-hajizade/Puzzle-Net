# Puzzle-Net: A Novel Continuous-Time Architecture for Cardiac Segmentation

This repository contains the official PyTorch implementation for **Puzzle-Net**, a novel deep learning architecture for the temporal segmentation of the left ventricle (LV) in echocardiography videos. Puzzle-Net leverages Liquid Time-Constant Networks (LTCNs) to model the continuous-time dynamics of the cardiac cycle, enabling smoother and more physiologically consistent segmentation.

## Abstract

Temporal consistency is a significant challenge in medical video analysis, particularly in dynamic modalities like echocardiography. Standard frame-by-frame segmentation models often produce jittery and inconsistent predictions, failing to capture the smooth, continuous motion of anatomical structures. To address this, we propose Puzzle-Net, an architecture that integrates a continuous-time recurrent unit (LTCN) within a U-Net-based segmentation framework. This design allows the model to maintain a state-space representation of the cardiac motion, leading to improved temporal smoothness and segmentation accuracy. We validate our model on publicly available datasets, demonstrating superior performance in key segmentation metrics and temporal consistency compared to traditional recurrent and convolutional approaches.

## Repository Structure

The project is organized in a modular structure to facilitate readability, maintenance, and future extensions.
Puzzle-Net-main/

├── Main/

│ └── main

├── Puzzle-Net/

│ ├── UNetEncoder.py

│ ├── UNetDecoder.py

│ ├── LTCCell.py

│ └── PuzzleNet.py

├── Metrics/

│ ├── dice_coeff.py

│ ├── iou_coeff.py

│ └── …

├── Train/

│ └── train_one_epoch.py

├── Validation/

│ └── validate_one_epoch.py

├── dependencies

└── Run
Installation

To set up the environment and run the project, please follow these steps. We strongly recommend using a virtual environment.
Installation

To set up the environment and run the project, please follow these steps. We strongly recommend using a virtual environment.

    Clone the repository:
        git clone https://github.com/YourUsername/Puzzle-Net.git
    cd Puzzle-Net
