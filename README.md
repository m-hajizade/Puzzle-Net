Puzzle-Net: A Novel Continuous-Time Architecture for Cardiac Segmentation

This repository contains the official PyTorch implementation for Puzzle-Net, a novel deep learning architecture for the temporal segmentation of the left ventricle (LV) in echocardiography videos. Puzzle-Net leverages Liquid Time-Constant Networks (LTCNs) to model the continuous-time dynamics of the cardiac cycle, enabling smoother and more physiologically consistent segmentation.
Abstract

Temporal consistency is a significant challenge in medical video analysis, particularly in dynamic modalities like echocardiography. Standard frame-by-frame segmentation models often produce jittery and inconsistent predictions, failing to capture the smooth, continuous motion of anatomical structures. To address this, we propose Puzzle-Net, an architecture that integrates a continuous-time recurrent unit (LTCN) within a U-Net-based segmentation framework. This design allows the model to maintain a state-space representation of the cardiac motion, leading to improved temporal smoothness and segmentation accuracy. We validate our model on publicly available datasets, demonstrating superior performance in key segmentation metrics and temporal consistency compared to traditional recurrent and convolutional approaches.
Repository Structure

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

1.Clone the repository:
    git clone https://github.com/YourUsername/Puzzle-Net.git
    cd Puzzle-Net
2.Create and activate a virtual environment:
    # For Linux/macOS
    python3 -m venv venv
    source venv/bin/activate

    # For Windows
    python -m venv venv
    .\venv\Scripts\activate
    Install the required dependencies:

3.The requirements.txt file lists all necessary packages. Install them using pip:
    pip install -r requirements.txt
How to Run

The main entry point of the project is the Run script located in the root directory. This script initializes all components and starts the training and validation process by calling the main function.

To execute the project, simply run the following command from the root directory:
python Run

**Note:** Ensure that your datasets are placed in the correct directory as specified in the configuration files.

## Citation

If you use this code or the Puzzle-Net model in your research, please cite our paper:

bibtex
@article{YourLastName_PuzzleNet_2026,
  title={Puzzle-Net: A Novel Continuous-Time Architecture Based on Liquid Time-Constant Networks for Temporal Cardiac Segmentation},
  author={Your Name, et al.},
  journal={Journal Name},
  year={2026},
  volume={XX},
  pages={XX-XX}
}
*(Note: Please replace the placeholder details with your actual publication information.)*

## Acknowledgements and Licenses

This project is built upon several open-source libraries and concepts. We gratefully acknowledge their contributions:
-   **PyTorch:** The core deep learning framework, licensed under a modified BSD license.
-   **Liquid Time-Constant Networks (LTCNs):** The continuous-time modeling is based on the principles introduced in [Liquid Time-Constant Networks](https://www.nature.com/articles/s42256-021-00322-7) by Hasani et al. The original implementation can be found [here](https://github.com/raminmh/liquid_time_constant_networks), licensed under the MIT License.
-   **Datasets:** This work utilized publicly available datasets such as [CAMUS](https://www.creatis.insa-lyon.fr/Challenge/camus/) and [EchoNet-Dynamic](https://echonet.github.io/dynamic/). Users of this code must adhere to the specific license and usage terms of each dataset.

Our own code is licensed under the MIT License. See the `LICENSE` file for more details.

## Contact

For any questions or inquiries, please contact [Your Name] at [your-email@example.com].
