 Hotel Booking Cancellation Prediction

 1. Project Overview

The Hotel Booking Cancellation Prediction project focuses on analyzing hotel booking data and predicting whether a booking is likely to be cancelled.

The project uses Python and Machine Learning to identify cancellation patterns and build a Logistic Regression model. A Power BI dashboard is also developed to visualize booking trends, cancellation patterns, and important business insights.

The main goal is to help hotels understand cancellation behaviour and make better booking management decisions.

 2. Project Objectives

- Analyze hotel booking data to understand cancellation patterns.
- Perform data cleaning and preprocessing.
- Explore important factors associated with booking cancellations.
- Build a Machine Learning model using Logistic Regression.
- Evaluate model performance using classification metrics.
- Develop an interactive Power BI dashboard to present business insights.

 3. Tools and Technologies

Tool | Purpose 

Python - Data analysis and machine learning 
Pandas - Data manipulation and preprocessing 
NumPy - Numerical operations 
Matplotlib - Data visualization 
Seaborn - Statistical visualization 
Scikit-learn - Machine Learning and model evaluation 
Jupyter Notebook - Python development environment 
Power BI - Interactive dashboard development 

 4. Project Workflow

The project was completed through the following stages:

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Preparation
5. Train-Test Splitting
6. Logistic Regression Model Building
7. Model Evaluation
8. Power BI Dashboard Development

 5. Data Preprocessing

The dataset was prepared before building the Machine Learning model.

The preprocessing activities included:

- Removing unnecessary columns such as booking ID and the original arrival date.
- Handling missing values.
- Preparing arrival month and arrival season features.
- Preparing numerical and categorical features for model training.
- Separating input features and the target variable.

The cleaned dataset contained approximately 5,200 records after preprocessing.

 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify booking cancellation patterns.

The analysis focused on understanding booking characteristics and the relationship between booking information and cancellation behaviour.

Visualizations were used to explore patterns and understand the data before model development.

 7. Machine Learning Model

Algorithm: Logistic Regression

Logistic Regression was selected as the classification algorithm to predict whether a hotel booking would be cancelled.

Target Variable: `is_canceled`

- `0` – Booking Not Cancelled
- `1` – Booking Cancelled

 Model Development

- Split the dataset into training and testing sets.
- Used an 80:20 train-test split.
- Applied stratified sampling to maintain class distribution.
- Handled missing values using median imputation.
- Applied StandardScaler for feature scaling.
- Trained the Logistic Regression model.

 Model Evaluation

The model was evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

Threshold analysis was also performed to understand how different classification thresholds affect cancellation detection.

 8. Power BI Dashboard

An interactive Power BI dashboard was developed to present hotel booking information and cancellation insights.

The dashboard helps users understand booking performance and identify cancellation patterns through visual representations.


 9. Key Outcomes

- Analyzed hotel booking data to understand cancellation behaviour.
- Built a Logistic Regression classification model.
- Evaluated the model using multiple performance metrics.
- Explored classification threshold changes.
- Created a Power BI dashboard for visualizing booking information.

 10. Conclusion

This project provided practical experience in data analysis, data preprocessing, Machine Learning, model evaluation, and business intelligence.

By combining Logistic Regression with Power BI visualization, the project demonstrates how data analytics can help identify hotel booking cancellation patterns and support better business decisions.

 11. Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Data Visualization
- Machine Learning
- Logistic Regression
- Model Evaluation
- Power BI Dashboard Development
- Analytical Thinking


Project Type: Data Analytics and Machine Learning

Project Status: Completed