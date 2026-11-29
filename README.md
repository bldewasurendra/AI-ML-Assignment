# AI and Machine Learning Coursework

Coursework experiments for AI and Machine Learning using PyTorch – CIFAR-10 experiments.

## Repository / Submission Contents

### Exercise 01 - MLP
- Task: Classification on the CIFAR-10 dataset using a Multi-Layer Perceptron (MLP).
- Notebook: `Exercise 01 - MLP/Exercise_01_MLP.ipynb`
  - Dataset download and inspection
  - Data preprocessing and train/validation/test split
  - MLP architecture definition (Input: 3072 -> 512 -> 256 -> 10)
  - Model training with Adam optimizer and CrossEntropyLoss
  - Loss and Accuracy evaluation & visualization
  - Classification report and confusion matrix
- Trained Model: `Exercise 01 - MLP/models/mlp_cifar10.pth`

### Exercise 02 - CNN
- Task: Classification on the CIFAR-10 dataset using a Convolutional Neural Network (CNN).
- Notebook: `Exercise 02 - CNN/Exercise_02_CNN.ipynb`
  - Load CIFAR-10 dataset with PyTorch transforms
  - Dataset split into training, validation, and testing sets
  - CNN architecture: 2 Convolutional blocks (Conv2d, ReLU, MaxPool2d) followed by Fully Connected layers
  - Training loop with Adam optimizer and CrossEntropyLoss
  - Training vs. Validation Accuracy and Loss visualization
  - Model evaluation on test data, classification report, and confusion matrix
- Trained Model: `Exercise 02 - CNN/models/cnn_cifar10.pth`

### Exercise 03 - Regularisation
- Task: Regularisation techniques on CIFAR-10 classification using Convolutional Neural Networks (CNN).
- Notebook: `Exercise 03 - Regularisation/Exercise_03_Regularisation.ipynb`
  - Implementation of Dropout CNN (Dropout layers in convolutional and fully connected layers)
  - Data Augmentation techniques (RandomHorizontalFlip, RandomCrop, RandomRotation, ColorJitter)
  - Training and validation evaluation for both regularised models
  - Comparison and analysis of Baseline CNN vs. Dropout CNN vs. Data Augmentation CNN

### Exercise 04 - Width and Depth
- Task: Exploring the impact of network width and depth on CIFAR-10 classification performance using CNNs.
- Notebook: `Exercise 04 - Width and Depth/Exercise_04_Width_Depth.ipynb`
  - Width Exploration: Evaluating narrow (16/32), standard (32/64), and wide (64/128) CNN architectures.
  -Depth Exploration: Evaluating shallow (2-block), medium (3-block), and deep (4-block) CNN architectures.
  - Parameter count comparison vs. validation accuracy for all configurations.
  - Comprehensive comparison plots and summary of width vs. depth trade-offs.

---

## Instructions to Reproduce Results

### 1. Environment Setup & Dependencies
Install the required Python packages using pip:
```bash
pip install -r requirements.txt
```

### 2. Dataset Setup
The notebooks are configured to automatically download and extract the CIFAR-10 dataset upon execution (`download=True`) into local `data/` directories. No manual dataset download is required.

### 3. Execution
Open any notebook (`.ipynb`) in Jupyter Lab, Jupyter Notebook, or VS Code / Antigravity IDE and run all cells sequentially (`Run All`):
- Run `Exercise 01 - MLP/Exercise_01_MLP.ipynb`
- Run `Exercise 02 - CNN/Exercise_02_CNN.ipynb`
- Run `Exercise 03 - Regularisation/Exercise_03_Regularisation.ipynb`
- Run `Exercise 04 - Width and Depth/Exercise_04_Width_Depth.ipynb`
