# Iris-Flower-Species-Classification-Using-Machine-Learning
# Project Overview

A botanical research centre is studying different species of Iris flowers and wants to automate the plant identification process. Currently, botanists manually identify flower species by measuring the dimensions of sepals and petals. This process is time-consuming, prone to human error, and difficult to scale when handling large numbers of flower samples.
To improve efficiency and accuracy, the research centre plans to develop a Machine Learning-based classification system that can automatically predict the species of an Iris flower based on its physical measurements.
This project implements and compares three classification algorithms:
Logistic Regression
K-Nearest Neighbors (KNN)
Naive Bayes
The goal is to determine which algorithm performs best for Iris flower classification.

# Problem Statement
Develop a Machine Learning classification system capable of predicting the species of an Iris flower using its sepal and petal measurements.
The system should:
Automatically classify flower species.
Reduce manual identification efforts.
Improve prediction accuracy.
Enable faster botanical research and analysis. 

# Dataset Description

The dataset contains measurements of Iris flowers and their corresponding species.
# Features
Feature	        Description
SepalLengthCm	  Length of the sepal in centimeters
SepalWidthCm	  Width of the sepal in centimeters
PetalLengthCm	  Length of the petal in centimeters
PetalWidthCm	  Width of the petal in centimeters 

# Target Variable
Species
Iris-setosa
Iris-versicolor
Iris-virginica

The target variable is converted into numerical values using Label Encoding:

Species	       Encoded Value
Iris-setosa	      0
Iris-versicolor	  1
Iris-virginica	  2

# Objectives
The main objectives of this project are:
Build classification models using different machine learning algorithms.
Predict Iris flower species based on physical measurements.
Compare model performances.
Identify the best-performing classification algorithm.

# Machine Learning Workflow
1. Data Loading
The Iris dataset is loaded into a pandas DataFrame for analysis and model development.
This step allows inspection of:
Dataset structure
Features
Target classes
Data quality

2. Data Preprocessing
Before model training, the categorical target variable (Species) is converted into numerical values using Label Encoding.
This transformation allows machine learning algorithms to process the target variable efficiently.

3. Feature Selection
The following features are used as input variables:
Sepal Length
Sepal Width
Petal Length
Petal Width
The target variable is:
Species

4. Train-Test Split
The dataset is divided into:
Training Data
Used for learning patterns from flower measurements.
Testing Data
Used for evaluating model performance on unseen samples.
This helps determine how well the model generalizes to new data.

5. Model Development
Three classification algorithms are implemented and trained.
Logistic Regression
Logistic Regression is a supervised learning algorithm used for classification tasks.
Characteristics: Simple and interpretable
                 Fast training
                 Works well for linearly separable data

K-Nearest Neighbors (KNN)
KNN classifies a flower based on the majority class of its nearest neighboring samples.
Characteristics:
Simple and intuitive
Non-parametric algorithm
Effective for pattern recognition

Naive Bayes
Naive Bayes is a probabilistic classification algorithm based on Bayes' Theorem.
Characteristics:
Fast and efficient
Performs well on small datasets
Assumes feature independence

Model Evaluation
The trained models are evaluated using classification metrics.
Accuracy: Measures the percentage of correctly classified flower samples.
Formula: Accuracy = Correct Predictions / Total Predictions
Higher accuracy indicates better model performance.

Performance Comparison

The performances of:
Logistic Regression
K-Nearest Neighbors
Naive Bayes
are compared on the testing dataset.

The model with the highest accuracy and best overall classification performance is selected as the final model. 

# Expected Outcome
The system should successfully predict one of the following flower species:

Iris-setosa
Iris-versicolor
Iris-virginica

based on: Sepal Length
          Sepal Width
          Petal Length
          Petal Width 

# Applications
This classification system can be used for:

Automated plant identification
Botanical research
Educational purposes
Species recognition systems
Machine Learning classification demonstrations

# Benefits
# For Researchers
Faster species identification
Reduced manual effort
Improved accuracy
# For Organizations
Scalable classification process
Consistent predictions
Efficient handling of large datasets
