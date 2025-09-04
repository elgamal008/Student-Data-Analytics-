Project Overview

This project analyzes student performance data to identify key factors affecting final grades, segment students by behavior, and predict at-risk students using machine learning. The goal is to provide actionable recommendations for educators and institutions.

The analysis includes:

Data cleaning and preparation

Exploratory Data Analysis (EDA) and visualization

Unsupervised learning (K-Means clustering)

Supervised learning (Logistic Regression, Decision Tree, Random Forest, SVM)

Model evaluation, feature interpretation, and recommendations

Dataset

Source: UCI Machine Learning Repository — Student Performance

Files included:

student-mat.csv — Math subject data

student-por.csv — Portuguese subject data

Processed datasets:

processed_with_G1G2.csv — includes G1/G2 grades (higher predictive accuracy, potential leakage)

processed_without_G1G2.csv — excludes G1/G2 grades (realistic early prediction)

# Project instructions

How to Run

Set up Python environment

python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
pip install -r requirements.txt


Open notebooks in order:

01_Data_Preparation.ipynb

02_EDA_and_Visualization.ipynb

03_Clustering_KMeans.ipynb

04_Supervised_Models.ipynb

Figures and results are saved in the figures/ folder and can be referenced in the report.

Notes

The project includes two dataset variants to handle potential data leakage from early grades (G1/G2).

Visualizations, correlation heatmaps, cluster profiles, and model performance charts are included for clarity.

Random Forest is recommended for robust predictions; Logistic Regression provides interpretability.

Dependencies

All Python dependencies are listed in requirements.txt.