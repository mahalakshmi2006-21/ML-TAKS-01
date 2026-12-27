📊 Machine Learning Task 1 – Sales Prediction
📌 Project Overview

This project focuses on predicting product sales using Linear Regression, a supervised machine learning algorithm.

The model uses two important features, Quantity and Discount, to predict the expected Sales value based on the Superstore dataset.

The main goal is to understand the relationship between product quantity, discount, and sales while building and evaluating a simple machine learning regression model.

🎯 Objectives
Load and explore the Superstore dataset.
Understand the dataset structure, size, and data types.
Check for missing values and duplicate records.
Select Quantity and Discount as input features.
Use Sales as the target variable.
Split the dataset into training and testing sets.
Build and train a Linear Regression model.
Predict sales using the trained model.
Evaluate model performance using MAE and R² Score.
🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
Pandas	Data Loading and Analysis
Scikit-learn	Machine Learning
Linear Regression	Sales Prediction
Jupyter Notebook	Development Environment
Google Colab	Notebook Execution
📂 Dataset Information

Dataset Name: Superstore.csv

The dataset contains information about customer orders, products, sales, discounts, and profits.

Description	Details
Total Rows	9,994
Total Columns	21
Missing Values	0
Target Variable	Sales
Input Features	Quantity, Discount
Selected Features
Quantity: Number of products purchased.
Discount: Discount applied to the product.
Sales: Total sales amount to be predicted.
⚙️ Project Workflow
Step 1: Import Libraries

Imported the required Python libraries, including Pandas and Scikit-learn.

Step 2: Load Dataset

Loaded the Superstore.csv dataset into a Pandas DataFrame.

Step 3: Data Exploration

Displayed the first five and last five records using head() and tail().

Step 4: Dataset Inspection

Checked the dataset dimensions using shape and inspected column information using info().

Step 5: Missing Value Analysis

Used isnull().sum() to identify missing values.

Result: No missing values were found.

Step 6: Duplicate Check

Used duplicated() to identify duplicate records.

Step 7: Feature Selection

Selected Quantity and Discount as independent variables (X) and Sales as the dependent variable (y).

Step 8: Train-Test Split

Split the dataset into training and testing sets.

Training Data: 75%
Testing Data: 25%
Random State: 42
Step 9: Model Training

Created and trained a Linear Regression model using the training dataset.

Step 10: Prediction and Evaluation

Predicted sales values using the testing dataset and evaluated the model using MAE and R² Score.

🤖 Machine Learning Model

Algorithm: Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values by identifying the relationship between independent and dependent variables.

In this project:

Input Features: Quantity, Discount
Target Variable: Sales
Training Data: 75%
Testing Data: 25%
📈 Model Evaluation Results

The trained model was evaluated using the following performance metrics:

Evaluation Metric	Result
Mean Absolute Error (MAE)	274.0092
R² Score	0.0349
Evaluation Analysis

1. Mean Absolute Error (MAE)

The MAE value is approximately 274.01, indicating that the model's predictions differ from the actual sales values by around 274 sales units on average.

2. R² Score

The R² Score is approximately 0.0349, indicating that the selected features explain only a small proportion of the variation in sales.

Observation: The model successfully generates sales predictions, but its predictive performance is relatively weak with only Quantity and Discount as input features.

🔍 Actual vs Predicted Sales

The model generates predicted sales values and compares them with the actual sales values from the testing dataset.

Actual Sales	Predicted Sales
563.808	229.683
36.672	123.635
37.300	147.250
212.058	164.852
171.288	176.659
99.136	229.683
340.182	153.044
17.380	147.250
22.620	64.598
71.632	600.853
✅ Conclusion

In this project, a Linear Regression model was successfully developed to predict sales using the Superstore dataset.

The dataset was explored and analyzed, and no missing values were identified. Quantity and Discount were selected as input features, while Sales was used as the target variable.

The model was trained and evaluated using Mean Absolute Error (MAE) and R² Score.

Although the model successfully generated predictions, the low R² Score indicates that Quantity and Discount alone are not sufficient to accurately predict sales.

Further improvements can be made by including additional relevant features and experimenting with other machine learning algorithms.

🚀 Future Improvements
Include additional relevant features such as Category and Sub-Category.
Perform feature engineering and data preprocessing.
Experiment with Decision Tree Regression and Random Forest Regression.
Compare different regression algorithms.
Improve prediction accuracy through hyperparameter tuning.
Visualize actual vs predicted sales values.
📁 Project Structure
text
ML-TASK_1-Sales-Prediction/
│
├── Superstore.csv
├── Sales_Prediction.ipynb
└── README.md

👨‍💻 Author

Machine Learning – Task 1

Project: Sales Prediction using Linear Regression

Domain: Machine Learning

⭐ If you find this project useful, feel free to explore and learn from it!

Thank You!
