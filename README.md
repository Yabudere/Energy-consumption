📊 Energy Consumption Analysis & Prediction

This project focuses on analyzing global energy consumption trends and predicting annual changes in primary energy consumption using machine learning models.

🔍 Project Overview

The notebook performs data loading, preprocessing, visualization, and predictive modeling on energy-related datasets. It combines renewable energy consumption data with annual energy consumption change data to understand patterns and build prediction models.

🧾 Datasets Used

Modern renewable energy consumption dataset

Annual change in primary energy consumption dataset

Both datasets are loaded from Google Drive and merged for analysis.

🛠️ Key Steps in the Project

Data Loading & Cleaning

Imported datasets using Pandas

Checked and visualized missing values

Performed basic statistical analysis

Exploratory Data Analysis (EDA)

Visualized missing data using bar plots

Generated statistical summaries

Analyzed relationships between renewable energy features and energy consumption change

Data Visualization

Bar charts for statistical overview

Scatter plots to show feature–target relationships

Comparative plots for model performance

Machine Learning Models Used
The following regression models were trained and evaluated:

Linear Regression

Random Forest Regressor

Gradient Boosting Regressor

Support Vector Regression (SVR)

XGBoost Regressor

Neural Network (MLP Regressor)

Model Evaluation

Models were evaluated using Mean Squared Error (MSE) and R² Score

Performance comparison was visualized using bar charts

📈 Results

The project compares multiple machine learning models to identify which performs best in predicting annual energy consumption change. Visualization helps clearly understand differences in model accuracy.

💡 Conclusion

This project demonstrates how data analysis and machine learning can be applied to energy datasets to gain insights and make predictions. It highlights the importance of renewable energy features in understanding energy consumption trends.

🧑‍💻 Tools & Libraries

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

XGBoost
