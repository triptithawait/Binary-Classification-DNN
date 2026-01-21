# Binary XOR Classification - From Scratch Neural Network

**Deep Neural Network (DNN)** implemented **from scratch** (no TensorFlow/PyTorch) for binary classification on XOR dataset. Demonstrates core neural network concepts: forward/backward propagation, sigmoid activation, and gradient descent convergence.[file:29]

## 🚀 Features
- **XOR Dataset**: 100 synthetic samples with 2 binary features (0s/1s), non-linearly separable
- **From-Scratch Implementation**: Manual weight initialization, forward pass, backpropagation, loss computation
- **Training Visualization**: Loss & accuracy plots over 1000 epochs showing convergence to **~100% accuracy**
- **Architecture**: Input(2) → Hidden(4, ReLU) → Output(1, Sigmoid) with configurable learning rate
- **NumPy Only**: Pure matrix operations without high-level frameworks[file:29]

## 🛠 Tech Stack
Python 3 - NumPy - Matplotlib - 100% From-Scratch (No TF/PyTorch)
**Core Functions**: `sigmoid()`, `forward()`, `backward()`, `compute_loss()`[file:29]

## 📊 Results
**Training Progress (1000 epochs, lr=0.1):**

Final Accuracy: ~100% on XOR dataset
Loss converges to near-zero
Perfect separation of XOR decision boundary

**Key Metrics:**
| Epoch Range | Accuracy Achieved | Loss Reduction |
|-------------|------------------|---------------|
| 0-100       | 50-75%          | High          |
| 100-500     | 90-98%          | Medium        |
| 500-1000    | **~100%**       | Near-Zero     |[file:29]

## 🖼 Screenshots
<img width="913" height="590" alt="image" src="https://github.com/user-attachments/assets/ffca599c-f0d4-4646-86b2-f1d4d788b6cd" />

<img width="765" height="567" alt="image" src="https://github.com/user-attachments/assets/47aa595c-d160-4629-84c7-908b6458b2cf" />



## 🚀 Quick Start
1. **Clone the repo:**
```bash
git clone https://github.com/yourusername/Binary-XOR-DNN.git
cd Binary-XOR-DNN

Install minimal dependencies:
pip install -r requirements.txt

Run notebook:
jupyter notebook Binary_Classification_DNN.ipynb

requirements.txt
numpy>=1.24.0
matplotlib>=3.7.0
jupyter

Key Learning Outcomes
Manual Backpropagation: Complete gradient computation without autograd
XOR Challenge: Proves single-layer perceptron limitations (needs hidden layer)
Convergence Analysis: Visual loss/accuracy curves validate training
Matrix Operations: Efficient NumPy vectorization for production-scale NN

Experiment Ideas
# Modify these parameters in the notebook:
epochs = 2000           # More training
lr = 0.01              # Conservative learning rate
hidden_size = 8         # Deeper network
# Add: Dropout, BatchNorm, L2 regularization

Extensions
 Multi-class classification (Iris dataset)
 CNN for image data
 RNN/LSTM for sequences
 Deploy as Flask API
