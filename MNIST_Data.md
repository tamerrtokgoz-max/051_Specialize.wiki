# MNIST Handwritten Digit Classification
> This project implements a Deep Learning model to recognize and classify handwritten digits (0-9) using the classic MNIST dataset. It demonstrates the fundamental principles of Computer Vision and neural network architecture using the Keras/TensorFlow framework.

## Technical Stack
> Dataset: The MNIST dataset, consisting of 60,000 training images and 10,000 testing images of 28x28 pixel grayscale handwritten digits.
> Framework: Built with TensorFlow and Keras for model construction and training.
> Preprocessing: Images are normalized to a range of [0, 1] and reshaped to meet the input requirements of the neural network.
> Optimization: The model typically utilizes the Adam optimizer and Sparse Categorical Crossentropy loss function for efficient multi-class classification.

## Model Architecture
> The project explores a Sequential neural network approach:
> Flattening Layer: Converts the 2D 28x28 image matrices into 1D vectors.
> Dense Layers: Fully connected hidden layers with ReLU (Rectified Linear Unit) activation functions to learn complex patterns.
> Output Layer: A final dense layer with 10 neurons (one for each digit) using a Softmax activation to provide probability scores for each class.

## Key Performance Goals
> Accuracy: Achieving high precision in identifying various handwriting styles.
> Evaluation: Visualizing model performance through accuracy/loss curves and testing on unseen data to ensure generalization.
<img width="784" height="420" alt="image" src="https://github.com/user-attachments/assets/0b57030d-db95-4d04-80e6-3189efd7c9e5" />

<img width="983" height="664" alt="image" src="https://github.com/user-attachments/assets/ab83d2b9-5327-4ee2-a183-70535158b3ac" />
