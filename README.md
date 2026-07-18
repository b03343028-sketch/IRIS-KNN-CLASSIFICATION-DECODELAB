# IRIS-KNN-CLASSIFICATION-DECODELAB
Iris Flower Classification using K-Nearest Neighbors. Includes EDA, feature scaling, hyperparameter tuning, cross validation, and decision boundary visualization. Built for Decode Lab AI Internship Bootcamp July 2026.
# Iris Flower Classification using K-Nearest Neighbors

## Project Overview
This project was completed as part of Decode Lab AI Internship Bootcamp 2026.  
The goal is to classify Iris flowers into 3 species: Setosa, Versicolor, and Virginica using the K-Nearest Neighbors algorithm.

The project covers the complete machine learning workflow from data loading and EDA to model training, evaluation, and making predictions on new data.

## Dataset
Dataset Used: Iris Dataset from Scikit-learn  
Total Samples: 150  
Features: 4  
1. sepal length in cm
2. sepal width in cm  
3. petal length in cm
4. petal width in cm
Target Classes: 3  
1. setosa
2. versicolor
3. virginica

## Key Features and Steps
1. Data Loading and Understanding
   Load dataset using sklearn and explore with Pandas DataFrame
   Check shape, summary statistics, class distribution, and missing values

2. Exploratory Data Analysis
   Pairplot to visualize feature relationships by species
   Correlation Heatmap to find feature dependencies
   Boxplots to see feature spread across each species

3. Data Preprocessing
   Split data into 80% Training and 20% Testing with stratification
   Feature Scaling using StandardScaler for KNN distance calculation

4. Model Training and Tuning
   Algorithm: K-Nearest Neighbors Classifier
   Hyperparameter Tuning: Found best K value from 1 to 20 using 5-Fold Cross Validation
   Plot of Accuracy vs K to visualize performance

5. Model Evaluation
   Test Set Accuracy
   Classification Report with Precision, Recall, and F1-Score
   Confusion Matrix visualization

6. Final Validation
   5-Fold Cross Validation on training data to check model stability

7. Visualization
   2D Decision Boundary plot using Petal Length and Petal Width

8. Prediction on New Data
   Predict species for 3 new unseen flower samples with confidence score

## Technologies Used
Python 3
Libraries: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Install required libraries: pip install numpy pandas matplotlib seaborn scikit-learn
2. Run the python file in any IDE or Jupyter Notebook
3. All plots and results will be displayed in the console and as graphs

## Results
Algorithm: K-Nearest Neighbors
Best K: Found automatically via Cross Validation
Train Test Split: 80 20 Stratified
Key skills demonstrated: Data Analysis, EDA, Feature Scaling, Cross Validation, Model Evaluation, Data Visualization

## Author
Name: Tahleel Fatima Iqbal
Bootcamp: Decode Lab AI Internship Bootcamp 2026
Submission Date: July 2026

## Learning Outcomes
Built a complete end to end classification project
Learned EDA techniques for understanding data
Understood importance of feature scaling for distance based algorithms
Learned hyperparameter tuning using cross validation
Practiced model evaluation with accuracy, classification report, and confusion matrix

---
Submitted to Decode Lab for AI Internship Evaluation
