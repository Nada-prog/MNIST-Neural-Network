# MNIST Digit Classification using Neural Network (PyTorch)

## 📌 Project Overview
This project implements a Fully Connected Neural Network (Feedforward Neural Network) using PyTorch to classify handwritten digits from the MNIST dataset.

The model is trained on 60,000 images and tested on 10,000 images.

---

## 🧠 Model Architecture

- **Input Layer:** 784 neurons (28x28 flattened image)
- **Hidden Layer 1:** 256 neurons (ReLU activation)
- **Hidden Layer 2:** 128 neurons (ReLU activation)
- **Output Layer:** 10 neurons (Digits 0–9)

Softmax activation is internally handled by `CrossEntropyLoss`.

---

## ⚙️ Training Details

- **Loss Function:** CrossEntropyLoss
- **Optimizer:** Adam (learning rate = 0.001)
- **Epochs:** 5
- **Batch Size:** 64

---

## 📊 Results

The model successfully achieves more than **95% accuracy** on the test set.

## 📈 Training Visualization

The following plots show:

- Loss vs Epoch
- Accuracy vs Epoch

These plots demonstrate that the model learns effectively over time.

---

## 🛠 Requirements

To run this project:

```bash
pip install -r requirements.txt