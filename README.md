Urban Green Cover Image Assessment Using Convolutional Neural Networks (CNN)

Project Overview

This project focuses on Urban Green Cover Image Assessment using Convolutional Neural Networks (CNN). The objective is to classify aerial land-cover images into different urban categories and identify green-cover regions such as vegetation and cropland.

The model automatically learns image features from aerial imagery and performs multi-class classification to support environmental monitoring and urban planning.

---

Dataset

Dataset Name: Urban Land Cover Aerial Image Dataset

Source: Kaggle

Classes

1. Building
2. Construction Site
3. Cropland
4. Railway and Road
5. Structure
6. Vegetation
7. Water

Dataset Statistics

Class| Number of Images
Building| 3000
Construction Site| 602
Cropland| 2000
Railway and Road| 2500
Structure| 2500
Vegetation| 3000
Water| 2500

Total Images: 16,102

---

Project Objective

The main objectives of this project are:

- Assess urban green cover using aerial images.
- Classify urban land-cover categories using CNN.
- Identify vegetation and cropland areas.
- Evaluate model performance using standard metrics.

---

Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Kaggle Notebook
- GitHub

---

CNN Architecture

Input Layer (64 × 64 × 3)

↓

Conv2D (32 Filters) + ReLU

↓

MaxPooling2D

↓

Conv2D (64 Filters) + ReLU

↓

MaxPooling2D

↓

Conv2D (128 Filters) + ReLU

↓

MaxPooling2D

↓

Flatten Layer

↓

Dense Layer (128 Neurons)

↓

Dropout (0.5)

↓

Softmax Output Layer (7 Classes)

---

Model Training

- Image Size: 64 × 64
- Batch Size: 64
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Activation Function: ReLU and Softmax
- Epochs: 3

---

Evaluation Metrics

The model was evaluated using:

- Accuracy
- Loss
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

Results

The CNN model successfully classified urban aerial images into seven land-cover categories. Performance was analyzed using:

- Accuracy Graph
- Loss Graph
- Confusion Matrix
- Classification Report

The results demonstrate the effectiveness of CNN-based image classification for urban green-cover assessment.

---

Project Files

Urban-Green-Cover-Image-Assessment/
│
├── notebook.ipynb
├── urban_green_cover_model.h5
├── accuracy_graph.png
├── loss_graph.png
├── confusion_matrix.png
├── sample_dataset_images.png
├── README.md
└── proposal.pdf

---

Future Scope

- Use Transfer Learning models such as MobileNetV2 and ResNet50.
- Improve classification accuracy with data augmentation.
- Integrate satellite imagery for large-scale urban monitoring.
- Develop a web application for real-time green-cover assessment.

License

This project is developed for academic and educational purposes.
