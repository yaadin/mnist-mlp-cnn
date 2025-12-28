<h2>MNIST Classification with MLP and CNN</h2>

<b>This project implements and compares two neural network architectures — a Multilayer Perceptron (MLP) and a Convolutional Neural Network (CNN) — for handwritten digit classification on the MNIST dataset using PyTorch</b>


<h3>Project Overview</h3>

The goal of this project is to demonstrate the difference between a fully connected baseline model and a convolutional model when applied to image classification. Both models are trained and evaluated under similar conditions, and their performance is measured using accuracy and cross-entropy loss.

<h3>Dataset</h3>

MNIST: 70,000 grayscale images of handwritten digits

Image size: 28 × 28 pixels

<b>Split:</b>

Training set: 60,000 images

Test set: 10,000 images

<h3>Data Preparation</h3>

Images are converted to PyTorch tensors using transforms.ToTensor()

Data loaders are used for mini-batch training


<h3>Models</h3>

<b>1. Multilayer Perceptron (MLP) — Baseline Model</b>

Input: Flattened 28 × 28 image (784 features)

Architecture:

Fully connected layer (784 → 128)

ReLU activation

Fully connected output layer (128 → 10)

Purpose: Baseline model without spatial feature extraction

<b>2. Convolutional Neural Network (CNN)</b>

Architecture:

Conv2D (1 → 24) + ReLU + MaxPooling

Conv2D (24 → 36) + ReLU + MaxPooling

Fully connected layer (900 → 128) + ReLU

Output layer (128 → 10)

Purpose: Learn spatial features from images using convolution


<h3>Training Setup</h3>

Loss function: CrossEntropyLoss

Optimizer: Stochastic Gradient Descent (SGD)

Batch size: 64

Epochs:

MLP: 5 epochs

CNN: 7 epochs
