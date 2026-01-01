# Project Overview: Handwritten Digit Recognition (MNIST)
This project focuses on building and training a Convolutional Neural Network (CNN) to recognize and classify handwritten digits (0-9) using the MNIST dataset. The goal is to develop a deep learning model capable of digitizing handwritten information with high accuracy.
# Part 1 – Dataset & Data Preparation
Objectives:
- PyTorch Integration: Utilizing the PyTorch framework to handle tensors and build the computational graph.
- Data Loading: Implementing Datasets and DataLoaders to manage the MNIST data, including batching and shuffling for efficient training.
- Preprocessing: Converting raw images into normalized tensors to ensure stable gradient descent and faster convergence.
- Exploration: Visualizing sample digits from the dataset using Matplotlib to understand the input data structure (28x28 grayscale images).
# Part 2 – CNN Architecture & Design
Objectives:
- Feature Extraction: Designing a multi-layered CNN to capture spatial hierarchies in the handwritten strokes.
- Convolutional Layers: Implementing Conv2d layers to detect edges, curves, and patterns within the digits.
- Pooling Layers: Using MaxPool2d to reduce spatial dimensions, making the model more robust to shifts and distortions in handwriting.
- Fully Connected Layers: Integrating Linear layers at the end of the network to perform the final classification into 10 distinct classes (0-9).
- Activation Functions: Applying ReLU (Rectified Linear Unit) to introduce non-linearity into the model.
# Part 3 – Training & Model Evaluation
Objectives:
- Loss Function: Implementing Cross-Entropy Loss, which is optimal for multi-class classification tasks.
- Optimization: Using the Adam or SGD optimizer to update network weights through backpropagation.
- The Training Loop: Managing the training process over multiple epochs, including:
  - Forward pass to generate predictions.
  - Loss calculation.
  - Backward pass (autograd) to calculate gradients.
  - Optimizer steps to update parameters.
- Performance Metrics: Evaluating the model’s performance on a separate test set, focusing on Accuracy as the primary success metric.
- Visualization of Results: Plotting training loss curves and verifying model predictions against actual labels.
