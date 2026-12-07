# Mobile Phone Price Range Prediction Using Logistic Regression

## Project Overview

This project focuses on predicting the price range of mobile phones using the **Logistic Regression Machine Learning Algorithm**.

The model analyzes different mobile phone specifications, such as battery power, RAM, internal memory, camera quality, screen size, and other features to classify mobile phones into different price ranges.

This project was completed as part of my Machine Learning learning journey.

## Objective

The main objective of this project is to build a Logistic Regression classification model that predicts the price range of a mobile phone based on its technical specifications.

## Dataset Information

- **Dataset Name:** Mobile Phone Price Classification
- **Dataset Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification
- **File Used:** `train.csv`
- **Total Records:** 2,000
- **Total Columns:** 21
- **Target Column:** `price_range`

### Target Classes

The target variable contains four classes:

| Class | Price Category |
|---|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Importing Libraries
Imported the required Python libraries for data analysis, visualization, preprocessing, model building, and evaluation.

### 2. Dataset Loading
Loaded the `train.csv` dataset using Pandas.

### 3. Exploratory Data Analysis (EDA)
- Checked the number of rows and columns.
- Viewed the first few records.
- Examined data types and statistical information.
- Checked the distribution of target classes.
- Identified missing values and duplicate records.

### 4. Data Preprocessing
- Checked and handled missing values.
- Checked and removed duplicate records if present.
- Separated independent variables (X) and the target variable (y).
- Used the existing numerical features without additional encoding.

### 5. Train-Test Split
Split the dataset into training and testing sets using an 80:20 ratio.

- 80% data for training
- 20% data for testing

Used `stratify=y` to maintain the class distribution in both sets.

### 6. Feature Scaling
Applied StandardScaler to standardize the input features before training the Logistic Regression model.

### 7. Model Building
Built and trained a Logistic Regression model using Scikit-learn with `max_iter=1000`.

### 8. Model Prediction
Used the trained model to predict the price range of mobile phones from the test dataset.

### 9. Model Evaluation
Evaluated the model using the following classification metrics:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

### 10. Data Visualization
Created visualizations to understand model performance, including a confusion matrix heatmap.

### 11. Probability Prediction
Used `predict_proba()` to understand the probability of a mobile phone belonging to each price category.

### 12. New Data Prediction
Tested the trained model with new mobile phone specifications to predict its price category.

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning classification algorithm used to predict categorical outcomes.

In this project, Logistic Regression is used for multiclass classification to predict one of four mobile phone price categories.

## Project Outcome

Successfully implemented a Logistic Regression classification model to predict mobile phone price ranges based on their specifications.

This project helped me understand:
- Multiclass classification.
- Data preprocessing and feature scaling.
- Training and testing a Machine Learning model.
- Classification evaluation metrics.
- Probability-based predictions.

## Conclusion

This project provided practical experience in implementing Logistic Regression for a real-world classification problem. It improved my understanding of the Machine Learning workflow, from dataset loading and preprocessing to model building and evaluation.

## Repository Structure

```text
Mobile-Price-Logistic-Regression/
│
├── Mobile_Price_Logistic_Regression.ipynb
├── train.csv
└── README.md
