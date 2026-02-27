# MNIST Digits Classification using Neural Networks

## Project Overview
This project demonstrates the implementation of a neural network model to classify handwritten digits using the MNIST dataset. The objective is to build an accurate and well-optimized model while evaluating its performance beyond accuracy alone.

The notebook walks through the complete machine learning pipeline, including data preprocessing, model construction, training, evaluation, and result analysis.

## Project File
- MNIST_Digits_Classification.ipynb:  
  Contains the full implementation of data loading, preprocessing, neural network architecture, training process, and evaluation.

## Dataset
- Dataset: MNIST Handwritten Digits
- Number of Classes: 10 (digits 0–9)
- Image Size: 28×28 grayscale images
- Output: Digit class label

## Data Preprocessing
- Normalization of pixel values
- Reshaping images to match model input
- Splitting data into training and testing sets

## Model Architecture
- Input layer
- Hidden dense layers with activation functions
- Output layer with Softmax activation
- Optimizer: Adam
- Loss Function: Categorical Cross-Entropy

## Model Evaluation
Model performance is evaluated using:
- Training and validation accuracy
- Training and validation loss curves
- Predictions on unseen test data

These metrics provide insight into learning behavior and generalization.

## Results
The trained model achieves high accuracy on the test dataset, showing strong performance in handwritten digit classification.

## Conclusion
This project highlights the effectiveness of neural networks for image classification tasks and emphasizes the importance of proper evaluation and optimization techniques beyond simple accuracy metrics.

## Technologies Used
- Python
- NumPy
- Matplotlib
- TensorFlow / Keras
- Jupyter Notebook
