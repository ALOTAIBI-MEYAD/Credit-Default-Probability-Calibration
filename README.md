# Credit Default Probability Calibration

## Research Overview
This repository contains the research implementation
for probability calibration in cost-sensitive credit
decision making.

## Research Objective
To investigate the impact of probability calibration
on credit default prediction and its effect on
cost-sensitive lending decisions.

## Dataset
Default of Credit Card Clients (UCI Machine Learning
Repository).

- Total observations: 30,000
- Training set: 60%
- Calibration set: 20%
- Test set: 20%

## Machine Learning Models
- Logistic Regression
- Random Forest
- Gradient Boosting
- Class-Weighted Logistic Regression
- SMOTENC Logistic Regression
- Random Undersampling Logistic Regression
- Gaussian Naive Bayes

## Calibration Methods
- Platt Scaling
- Isotonic Regression
- Prior Probability Correction

## Evaluation Metrics
- ROC-AUC
- Brier Score
- Log Loss
- Total Decision Cost
- Mean Cost Savings

## Statistical Analysis
- 20 repeated stratified splits
- 480 model-method-split evaluations
- 17 statistical comparisons
- 10,000 bootstrap resamples
- 95% confidence intervals
- Exact Wilcoxon signed-rank test
- Holm multiple-testing correction

## Implementation
The research notebook is implemented in Python
using Google Colab.

## Author
Meyad Abdullah Alotaibi

Department of Information Systems
Faculty of Computing and Information Technology
Northern Border University, Saudi Arabia.

## Data Availability

The dataset used in this study is publicly available
from the UCI Machine Learning Repository.

Dataset: Default of Credit Card Clients

https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

DOI: 10.24432/C55S3H

## Reproducibility

To reproduce the experimental results:

1. Download the dataset from the UCI repository.
2. Open Credit_Default_Analysis.ipynb in Google Colab.
3. Install the required dependencies listed in requirements.txt.
4. Upload the dataset to the working environment.
5. Run all notebook cells in sequential order.

The unified statistical analysis results are provided
in Final_Table_7_Unified.csv.
## Research Status
Manuscript under preparation for journal submission.
