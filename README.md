
# Handwritten Digit Recognition (MNIST) using MLP

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Project Overview
This project implements a **Multi-Layer Perceptron (MLP)** neural network to recognize handwritten digits (0-9). The model is built using the **Keras/TensorFlow** library and trained on the famous **MNIST** dataset.

The goal of this project was to design, train, and evaluate a deep learning model capable of classifying grayscale images with high accuracy (>98%).

**Note:** The source code contains detailed comments in **Polish** explaining every step of the process for educational purposes.

## 📂 Dataset
The project uses the **MNIST dataset**.
*   **Input:** 28x28 pixel grayscale images of handwritten digits.
*   **Training Set:** 60,000 images.
*   **Test Set:** 10,000 images (used for final evaluation).
*   **Preprocessing:** 
    *   Pixel values normalized from range 0-255 to **0.0-1.0** for faster convergence.
    *   Images flattened from 2D matrices (28x28) into 1D vectors (784 features).

## 🏗️ Model Architecture
The solution is based on a Feed-Forward Neural Network (Sequential Model) with the following structure:

1.  **Input Layer:** 784 neurons (corresponding to pixels).
2.  **Hidden Layer 1:** 128 neurons, **ReLU** activation function.
3.  **Hidden Layer 2:** 64 neurons, **ReLU** activation function.
4.  **Output Layer:** 10 neurons, **Softmax** activation (representing probabilities for digits 0-9).

**Hyperparameters:**
*   **Optimizer:** Adam
*   **Loss Function:** Sparse Categorical Crossentropy
*   **Epochs:** 10
*   **Batch Size:** 32

## 📊 Results
The model was evaluated on the unseen test dataset (10,000 images).

| Metric | Result |
| :--- | :--- |
| **Accuracy** | **~98%** |
| **Precision** | High (>0.97) for most digits |
| **Recall** | High (>0.97) for most digits |

## 🛠️ Technologies Used
*   **Python**
*   **TensorFlow / Keras** (Deep Learning)
*   **Pandas & NumPy** (Data Manipulation)
*   **Matplotlib & Seaborn** (Data Visualization)
*   **Scikit-Learn** (Metrics & Data Splitting)

## 🚀 How to Run
You can run this project directly in Google Colab or locally using Jupyter Notebook.

1.  Clone the repository.
2.  Install dependencies:
    ```bash
    pip install tensorflow pandas numpy matplotlib seaborn scikit-learn
    ```
3.  Run the notebook. The dataset will be downloaded automatically via Keras API.

---
*This project was created as part of a university assignment on Neural Networks.*
