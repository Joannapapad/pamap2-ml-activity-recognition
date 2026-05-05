# Physical Activity Recognition using Wearable Sensors (PAMAP2)

## About the project

This project focuses on recognizing human physical activities using data from wearable sensors.  
The goal is to classify different movements and postures based on sensor readings from accelerometers, gyroscopes, and heart rate monitors.

The dataset used is the PAMAP2 dataset, which contains real sensor data collected from a subject performing various activities.

---

## Problem

This is a multiclass classification problem where the model predicts one of the following activities:

- Walking  
- Running  
- Cycling  
- Sitting  
- Standing  
- Lying  

The challenge is to distinguish between both dynamic movements and static postures using sensor data.

---

## Dataset

- PAMAP2 Physical Activity Monitoring Dataset (UCI)
- Sensor data from wearable devices
- Includes motion + physiological signals
- Single subject (subject101 used in this project)

---

## Preprocessing

Before training the models, the following steps were applied:

- Loaded raw sensor data
- Selected only the 6 main activities
- Removed missing values
- Split into training and test sets (stratified)
- Standardized features using `StandardScaler`

---

## Dimensionality Reduction (PCA)

Principal Component Analysis was used to reduce the feature space.

- Reduced to 10 dimensions
- Also visualized using the first 2 principal components (PC1, PC2)
- Helped understand how separable the classes are

---

## Models implemented

All models were implemented from scratch (unless stated otherwise):

### Least Squares Classifier
- Closed-form solution using pseudoinverse
- One-hot encoding for labels

### Logistic Regression (Softmax)
- Multiclass classification using softmax
- Trained with stochastic gradient descent
- Cross-entropy loss

### K-Nearest Neighbors (KNN)
- Euclidean distance
- Tested different K values using cross-validation
- Majority voting

### Support Vector Machine (SVM)
- Binary SVM implemented from scratch
- One-vs-Rest strategy for multiclass classification

### K-Means
- Used for unsupervised clustering and data exploration

### Multilayer Perceptron (MLP)
- Implemented using PyTorch
- Fully connected neural network

---

## Results

Overall, most models performed very well on this dataset.

Some observations:

- Activities like **lying** and **running** are easy to separate
- **Walking** and **cycling** overlap more due to similar motion patterns
- Linear models already perform very well because the feature space is rich
- Logistic Regression achieved very high accuracy with stable convergence

---

## Key plots

- PCA projection (PC1 vs PC2)
- Loss and accuracy curves (Logistic Regression)
- K selection for KNN

---

## Tools used

- Python
- NumPy
- Pandas
- Matplotlib
- PyTorch
- Scikit-learn (only for preprocessing)

---

## Project structure

```

.
├── data/
├── notebooks/
├── models/
├── utils/
├── main.py
└── README.md

```

---

## Possible improvements

- Use full PAMAP2 dataset (multiple subjects)
- Add time-series models (LSTM / CNN)
- Improve feature engineering (windowing, statistics)
- Hyperparameter tuning
- Real-time activity recognition system

---

## Notes

This project was developed as part of a machine learning course, focusing on implementing classic algorithms from scratch and understanding how they behave on real sensor data.
