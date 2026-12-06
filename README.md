# Fashion-MNIST Image Classification Using Custom CNN and Pretrained ResNet-18

## Project Overview

This project focuses on classifying fashion and clothing images using deep learning techniques. I used the Fashion-MNIST dataset and developed two models: a Custom Convolutional Neural Network (CNN) from scratch and a pretrained ResNet-18 model.

The main goal of this project is to train both models, experiment with different training settings, and compare their classification performance.

## Dataset

I used the Fashion-MNIST dataset, which contains 10 categories of clothing and fashion items.

The dataset includes:
- 60,000 training images
- 10,000 testing images
- 10 different classes
- Each image is originally 28 × 28 pixels and grayscale.

For this project, I selected 1,000 images from each class, giving a balanced subset of 10,000 training images.

The selected images were divided into:
- Training set: 8,000 images (80%)
- Validation set: 2,000 images (20%)
- Official test set: 10,000 images (kept separate)

## Models Developed

### 1. Custom CNN

I developed a CNN model from scratch using PyTorch. It contains three convolutional blocks with 32, 64, and 128 channels. I used convolutional layers, Batch Normalization, ReLU, Max Pooling, and Dropout to learn image features and reduce overfitting.

I tested four hyperparameter configurations by changing the learning rate, batch size, and dropout value.

Best Custom CNN validation accuracy: 89.35%

### 2. Pretrained ResNet-18

I used a pretrained ResNet-18 model with ImageNet weights. I resized the Fashion-MNIST images to 128 × 128 pixels, converted them into three channels, and replaced the final classification layer to predict the 10 Fashion-MNIST classes.

I fine-tuned the model using AdamW and CrossEntropyLoss.

**ResNet-18 validation accuracy: 93.05%**

**ResNet-18 test accuracy: 92.72%**

## Model Comparison

 Model | Validation Accuracy 
 Custom CNN | 89.35% 
 ResNet-18 | 93.05% 

ResNet-18 achieved higher validation accuracy than the Custom CNN. Therefore, I selected ResNet-18 as my final model.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- CUDA GPU (for model training)

## Model Evaluation

I evaluated the models using:
- Training and validation accuracy and loss
- Confusion matrix
- Classification report
- Misclassified image analysis
- Model comparison

The final ResNet-18 model achieved 92.72% accuracy on the separate test dataset.

## How to Run the Project

1. Open the project notebook in Google Colab.
2. Select a GPU runtime if available.
3. Run the notebook cells in order.
4. The notebook downloads and prepares the Fashion-MNIST dataset through the project code.
5. Train the Custom CNN and ResNet-18 models.
6. Review the evaluation results, confusion matrices, and misclassified images.

## Project Files

The GitHub repository contains the project notebook and supporting files required for the project.

## Future Improvements

- Train using the complete 60,000-image training dataset.
- Experiment with additional hyperparameter configurations.
- Try other pretrained models and CNN architectures.
- Improve classification of visually similar clothing categories.

## Author

Gopikasri Baswarajula

Artificial Intelligence and Machine Learning (Co-op)

## GitHub Repository

This repository contains my Fashion-MNIST deep learning capstone project.
