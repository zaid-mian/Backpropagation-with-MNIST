# Backpropagation from Scratch with MNIST

This project demonstrates **backpropagation implemented manually** in Python without using any deep learning libraries (except for data loading and visualization). The goal is to **understand how a neural network learns** through forward and backward passes, weight updates, and loss minimization.  

Additionally, this project includes a **moving animation or video/GIF** to visualize how predictions and weights update during training.

---

## Features

- Manual implementation of a **1-hidden layer neural network**  
- Forward pass and backward pass calculated **from scratch** using NumPy  
- Trains on **MNIST dataset** (handwritten digits 0-9)  
- Shows **predicted vs true labels** on test samples  
- Includes **visualization/animation** of the learning process  

---

## Prerequisites

- Python 3.x  
- NumPy  
- Matplotlib  
- Keras (only for MNIST dataset loading and one-hot encoding)  

Install required libraries:

```bash
pip install numpy matplotlib keras
```

---

## Steps to Run

### 1. Load and Prepare Data
- MNIST dataset is loaded and split into training and testing sets.
- Images are **flattened** (28×28 → 784 features) and **normalized** to `[0,1]`.
- Labels are converted to **one-hot encoding**.

### 2. Initialize Network Parameters
- Input layer: 784 neurons  
- Hidden layer: 64 neurons  
- Output layer: 10 neurons (for digits 0–9)  
- Weights initialized randomly, biases initialized to zero.

### 3. Activation Functions
- Sigmoid function for both hidden and output layers.  
- Sigmoid derivative used for backpropagation.

### 4. Forward Pass
- Computes activations of hidden layer and output layer.

### 5. Backward Pass
- Computes gradients using **chain rule**.  
- Updates weights and biases with **gradient descent**.  
- Computes **mean squared error** as loss.

### 6. Training Loop
- Loop through a subset of training samples (for speed).  
- Prints **loss after each epoch**.

### 7. Testing
- Predicts first 10 samples from the test set.  
- Prints **predicted vs true labels**.

---

## Optional: Animation / Visualization

- You can create a **moving GIF or video** showing how:
  - Weights and biases update
  - Predictions get closer to true labels
  - Loss decreases over epochs  

Example ideas:
- Show input → hidden → output activations as arrows or color maps  
- Plot loss curve dynamically  
- Show predicted label changing to match true label  

Libraries like **Matplotlib’s `FuncAnimation`** or **Plotly** can be used to generate the animation.

---

## Usage

```bash
python backprop_mnist.py
```

This will:
1. Train the network manually on MNIST  
2. Print training loss per epoch  
3. Display predicted vs true labels on test samples  

---

## Notes

- This is **for educational purposes only** — not optimized for performance.  
- Only **1000 samples** are used for speed, but you can train on the full MNIST dataset.  
- Feel free to expand to **more hidden layers** or use **ReLU/Softmax** for better results.  

---

## References

- [MNIST Dataset](http://yann.lecun.com/exdb/mnist/)  
- Deep Learning theory: *Goodfellow et al., Deep Learning, 2016*  
- NumPy documentation: [https://numpy.org/doc/](https://numpy.org/doc/)

