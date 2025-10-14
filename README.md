# Alzheimer's MRI Classification using CNNs (ML project for UE23CS352A)
This project implements a Convolutional Neural Network (CNN) based system to classify brain MRI scans for Alzheimer's disease risk assessment, distinguishing between four stages: Non-Demented, Very_Mild_Demented, Mild_Demented, and Moderate_Demented.

## Dataset
The dataset is sourced from ADNI used for the four-class classification of Alzheimer's disease stages: Non-Demented, Very\_Mild\_Demented, Mild\_Demented, and Moderate\_Demented.

## Methodology
Three different CNN architectures were developed and tested to find the optimal configuration for stability and performance. All models share a base structure of three convolutional blocks followed by fully connected (Dense) layers.
<br>
<br>
Experiment 1 - Base CNN - Simple architecture without any regularization (no dropout layers).
<br>
Experiment 2 - CNN + Dropout - Introduced Dropout layers (0.2, 0.25) after the max-pooling steps to prevent overfitting.
<br>
Experiment 3 - CNN + Dropout + Larger Dense - Incorporated Dropout layers and increased the capacity of the final Dense layers (128, 64) to enhance feature learning.

## Dependencies
```bash
tensorflow/keras
numpy
matplotlib
scikit-learn
```

## Installation
Steps to run locally:
```bash
git clone https://github.com/ssachii/alzheimers-diagnosis.git
cd alzheimers-diagnosis
pip install tensorflow keras numpy matplotlib scikit-learn jupyter
jupyter notebook
