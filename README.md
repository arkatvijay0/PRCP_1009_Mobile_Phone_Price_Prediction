# Mobile Phone Price Prediction | PRCP-1009

## Project Overview

This project focuses on predicting mobile phone price categories using machine learning classification algorithms based on mobile phone technical specifications.

The objective is to classify mobile phones into four categories:

- 0 – Low Cost
- 1 – Medium Cost
- 2 – High Cost
- 3 – Very High Cost

The project was completed as part of the DataMites Certified Data Scientist Capstone Project (PRCP-1009).

## Problem Statement

A mobile phone company wants to understand how technical specifications influence mobile phone price categories. This project develops a machine learning classification model to predict the appropriate price range based on mobile phone specifications.

## Dataset Description

- Dataset: Mobile Phone Price Prediction
- Records: 2,000
- Input Features: 20
- Target Variable: `price_range`
- Target Classes: 0, 1, 2 and 3

### Important Features

- Battery Power
- RAM
- Internal Memory
- Processor Cores
- Clock Speed
- Camera Specifications
- Pixel Height and Width
- Screen Dimensions
- Connectivity Features

Dataset filename: `datasets_11167_15520_train.csv`

If the dataset is not included in this repository, obtain it from the official project dataset source:

[DataMites PRCP-1009 Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1009-CellphonePrice.zip)

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Problem Statement and Business Objective
2. Dataset Description
3. Data Loading and Initial Inspection
4. Data Cleaning and Preprocessing
5. Exploratory Data Analysis (EDA)
6. Statistical Analysis and Outlier Detection
7. Data Analysis Report
8. Machine Learning Model Development
9. Model Performance Comparison
10. Hyperparameter Tuning
11. Feature Importance Analysis
12. Business Insights and Recommendations
13. Challenges Faced and Solutions
14. Final Conclusion

## Machine Learning Models

The following classification algorithms were evaluated:

- Dummy Classifier
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting

## Model Performance

Recorded results from the initial hyperparameter-tuning experiment:

| Model | Accuracy |
|---|---:|
| Tuned Logistic Regression | 98.25% |
| Logistic Regression | 96.50% |
| Gradient Boosting | 91.25% |
| SVM | 89.50% |
| Random Forest | 88.00% |
| Decision Tree | 83.00% |
| KNN | 50.00% |
| Dummy Classifier | 25.00% |

The tuned Logistic Regression model achieved the highest recorded test accuracy of 98.25%.

## Feature Importance

The most influential features based on the tuned Logistic Regression coefficient analysis were:

1. RAM
2. Battery Power
3. Pixel Width
4. Pixel Height
5. Mobile Weight

## Business Applications

- Mobile phone product segmentation
- Price category classification
- Product portfolio planning
- Specification-based pricing support
- Inventory planning support when combined with sales data

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Ensure the dataset CSV is available in the location expected by the notebook.
4. Open the Jupyter Notebook.
5. Run all cells from beginning to end.

Install dependencies:

```bash
pip install -r requirements.txt
```

## Project Documentation

The complete project report is available in the Word document included in this repository.

## Important Note

This project predicts price categories rather than exact selling prices. The recorded evaluation results are based on the supplied dataset and should be validated using independent data before real-world deployment.

## Author

Vijay Kumar AG

Data Science | Machine Learning | Python | Data Analytics

## Project Information

Project Code: PRCP-1009

Project Title: Mobile Phone Price Prediction


