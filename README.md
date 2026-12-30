# MNIST Handwritten Digit Classification Using Deep Learning

## Project Overview

This project focuses on building a simple Artificial Neural Network (ANN) using TensorFlow and Keras to recognize handwritten digits from the MNIST dataset.

The model is trained to classify grayscale images of handwritten digits (0–9) into their respective categories using deep learning techniques.

## Objectives

- Load and explore the MNIST handwritten digit dataset.
- Preprocess images by scaling pixel values between 0 and 1.
- Visualize sample images along with their labels.
- Build a neural network using TensorFlow and Keras.
- Train the model for 5 epochs.
- Evaluate model performance using training and validation accuracy.
- Visualize accuracy using graphs.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Dataset

The project uses the **MNIST Handwritten Digit Dataset**, which contains:

- 60,000 training images.
- 10,000 testing images.
- 28 × 28 pixel grayscale images.
- 10 classes representing digits from 0 to 9.

The dataset is loaded directly using `tf.keras.datasets.mnist`.

## Model Architecture

A simple Artificial Neural Network (ANN) is implemented with the following architecture:

| Layer | Configuration |
|---|---|
| Flatten | Converts 28 × 28 images into a 1D array |
| Dense | 128 neurons with ReLU activation |
| Dense (Output) | 10 neurons with Softmax activation |

### Model Compilation

- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Evaluation Metric:** Accuracy
- **Epochs:** 5
- **Validation Split:** 20%

## Project Workflow

1. Import the required Python libraries.
2. Load the MNIST dataset.
3. Normalize pixel values between 0 and 1.
4. Display 10 sample handwritten digit images with their labels.
5. Build the neural network model.
6. Compile the model using Adam optimizer.
7. Train the model for 5 epochs with a validation split.
8. Plot training and validation accuracy.
9. Evaluate the model on the test dataset.

## Results and Visualization

The project generates the following visualizations:

- Sample handwritten digit images with their actual labels.
- Training accuracy across 5 epochs.
- Validation accuracy across 5 epochs.

These visualizations help understand how the model learns and improves during training.

## How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new Python notebook.
3. Import the required libraries.
4. Execute the code cells step by step.
5. Train the neural network.
6. View the accuracy graphs and model evaluation results.

## Key Learnings

Through this project, I learned:

- How to work with the MNIST dataset.
- Image preprocessing and normalization.
- Fundamentals of artificial neural networks.
- Understanding Flatten and Dense layers.
- ReLU and Softmax activation functions.
- Model compilation and training using TensorFlow and Keras.
- Understanding training and validation accuracy.
- Visualizing deep learning model performance.

## Conclusion

This project demonstrates the implementation of a basic deep learning model for handwritten digit recognition using TensorFlow and Keras. It provides practical experience with neural network architecture, image preprocessing, model training, and performance visualization.
