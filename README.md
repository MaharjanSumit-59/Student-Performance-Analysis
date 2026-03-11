# Student Performance Analysis and Prediction

## Project Overview

This project analyzes student academic performance using data science techniques and builds a machine learning model to predict students' average scores based on various factors such as gender, parental education, lunch type, and test preparation.

The project demonstrates the complete data science workflow including data cleaning, exploratory data analysis (EDA), feature engineering, and machine learning model development.

## Dataset

The dataset contains information about student performance in three subjects:

* Math score
* Reading score
* Writing score

Additional features include:

* Gender
* Race/Ethnicity
* Parental level of education
* Lunch type
* Test preparation course

Dataset Source: Kaggle – Students Performance in Exams Dataset

## Project Workflow

### 1. Data Cleaning

* Checked for missing values
* Verified data types
* Removed duplicates

### 2. Exploratory Data Analysis (EDA)

* Analyzed score distributions
* Compared performance by gender
* Studied effect of parental education
* Examined impact of test preparation course

### 3. Feature Engineering

Created new features:

* **Total Score**
* **Average Score**

### 4. Data Visualization

Used:

* Matplotlib
* Seaborn

Key visualizations:

* Score distributions
* Correlation heatmap
* Feature comparison plots

### 5. Machine Learning Model

Model Used:

* Linear Regression

Steps performed:

* Label Encoding for categorical variables
* Train/Test split
* Model training
* Prediction and evaluation

Evaluation Metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

## Key Insights

* Students who completed the **test preparation course performed better**.
* **Reading and writing scores are highly correlated**.
* Students with **standard lunch generally scored higher**.
* **Parental education level shows some influence on student performance**.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* VS Code



