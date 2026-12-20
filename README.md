# Handwritten Digit Recognition Using CNN

## Project Overview
This project implements a Convolutional Neural Network (CNN) to recognize handwritten digits from 0 to 9 using the MNIST dataset.

The model learns patterns from grayscale handwritten digit images and predicts the corresponding numerical digit.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Scikit-image
- Jupyter Notebook

## Dataset
MNIST Handwritten Digit Dataset.

- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Image Channels: Grayscale
- Classes: 0–9

## Project Workflow
1. Loading the MNIST Dataset
2. Exploring Training and Testing Data
3. Image Reshaping
4. CNN Model Architecture Design
5. Model Compilation
6. Model Training
7. Model Evaluation
8. Handwritten Digit Prediction

## CNN Architecture
- Convolutional Layer: 32 filters
- Max Pooling Layer
- Flatten Layer
- Dense Hidden Layer: 100 neurons
- Output Layer: 10 neurons

## Model Configuration
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Activation Functions: ReLU and Softmax
- Epochs: 100
- Batch Size: 1000

## Model Performance
Test Accuracy: 95.05%

Test Loss: 0.3926

## Learning Outcomes
- Understanding Convolutional Neural Networks.
- Working with image datasets.
- Image reshaping and preprocessing.
- Building CNN models using TensorFlow and Keras.
- Multi-class image classification.
- Making predictions on handwritten digits.

## Future Improvements
- Normalize image pixel values.
- Add validation data and early stopping.
- Improve model architecture.
- Visualize training and validation accuracy.
- Test predictions using external handwritten digit images.
