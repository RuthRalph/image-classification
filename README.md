Project Description: Classification of CIFAR-10 images using a neural network implemented in PyTorch.

Methodology
1. Data preprocessing and flattening
2. MLP architecture design
3. Training with Adam optimizer
4. Evaluation on test set

Model Architecture
- Input: 3072 features (32×32×3 flattened)
- Hidden Layers: 512 → 256 → 128 → 64 → 32
- Output: 10 classes (CIFAR-10)
- Activation: ReLU
- Optimizer: Adam
  
Requirements
Python 3.8+, PyTorch 1.9+, torchvision, matplotlib. 

Reference
CIFAR-10 Dataset: https://www.cs.toronto.edu/~kriz/cifar.html
