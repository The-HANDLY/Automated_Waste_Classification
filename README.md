♻️ Garbage Classification Using Convolutional Neural Networks (CNN)
Overview
This project implements a Convolutional Neural Network (CNN) to classify garbage images into six different categories. The goal is to assist in automated waste segregation and recycling by identifying the type of waste from an image.

The model was developed using TensorFlow and Keras and trained on a publicly available garbage classification dataset from Kaggle.
---------------------------------------------------------------------------------------------------
Categories
The model classifies images into the following classes:

Cardboard

Glass

Metal

Paper

Plastic

Trash
---------------------------------------------------------------------------------------------------
Features
✅ Image classification using Deep Learning

✅ Data augmentation for improved model generalization

✅ CNN built from scratch using TensorFlow/Keras

✅ Performance evaluation using:

Accuracy
Loss
Confusion Matrix
Classification Report
✅ Real-time image prediction on custom images

✅ Training and validation learning curves
---------------------------------------------------------------------------------------------------
Dataset
Dataset Source:

https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification

The dataset contains images belonging to six categories of waste materials commonly found in recycling systems.
---------------------------------------------------------------------------------------------------
Technologies Used

Python

TensorFlow

Keras

NumPy

Pandas

Matplotlib

Scikit-Learn

Google Colab
---------------------------------------------------------------------------------------------------
Data Preprocessing
The following preprocessing techniques were applied:

rescale = 1./255

shear_range = 0.2

zoom_range = 0.2

horizontal_flip = True

Images were resized to:

64 x 64

Batch size:32
---------------------------------------------------------------------------------------------------
Model Architecture
The CNN architecture consists of:

Convolution Layer 1

-32 Filters

-Kernel Size: 3×3

-ReLU Activation

Max Pooling Layer 1

Convolution Layer 2

-64 Filters

-Kernel Size: 3×3

-ReLU Activation

Max Pooling Layer 2

Flatten Layer

Fully Connected Layer

-128 Neurons

-ReLU Activation

Output Layer

-6 Neurons

-Softmax Activation
---------------------------------------------------------------------------------------------------
Model Compilation

optimizer = 'adam'

loss = 'sparse_categorical_crossentropy'

metrics = ['accuracy']
---------------------------------------------------------------------------------------------------
# Training
The model was trained for 20 epochs using TensorFlow's training pipeline.

Training and validation performance were tracked using:

Accuracy Curves

Loss Curves
---------------------------------------------------------------------------------------------------
# Evaluation Metrics
The model was evaluated using:

Test Accuracy

Test Loss

Confusion Matrix

Precision

Recall

F1-Score
---------------------------------------------------------------------------------------------------
Sample Prediction
The trained model can predict the class of a custom garbage image.

Example Output:

Predicted Class: Plastic

The model also outputs class probabilities for all six categories.
---------------------------------------------------------------------------------------------------

Project Workflow
Dataset Collection

        ↓
        
Data Preprocessing

        ↓
        
Data Augmentation

        ↓
        
CNN Model Building

        ↓
        
Model Training

        ↓
        
Model Evaluation

        ↓
        
Confusion Matrix

        ↓
        
Sample Predictions

---------------------------------------------------------------------------------------------------
Results
The CNN achieved strong classification performance on unseen images and successfully classified waste into six categories.

Project Deliverables:

-Dataset Preprocessing

-CNN Architecture

-Training & Validation Curves

-Confusion Matrix

-Classification Report

-Sample Predictions

-Inference Demonstration
---------------------------------------------------------------------------------------------------
Future Improvements

Transfer Learning using MobileNetV2

Hyperparameter Tuning

Larger Dataset Training

Web Application Deployment

Real-Time Camera-Based Waste Classification
---------------------------------------------------------------------------------------------------
How to Run
Clone Repository
git clone https://github.com/yourusername/garbage-classification-cnn.git
Install Dependencies
pip install tensorflow numpy pandas matplotlib scikit-learn kaggle
Run Notebook
Open:

Garbage_Classification.ipynb

and execute all cells.
---------------------------------------------------------------------------------------------------
Author
Ayush Kumar
---------------------------------------------------------------------------------------------------
Deep Learning Project: Garbage Classification using Convolutional Neural Networks (CNN)
---------------------------------------------------------------------------------------------------
License
This project is licensed under the MIT License
