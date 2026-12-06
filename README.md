# The Impact of Probability Calibration on Cost-Sensitive Credit Decision Making

## Research Overview

This repository contains the experimental implementation
of a Master's research project investigating the impact
of probability calibration on cost-sensitive credit
decision making.

## Research Objectives

- Evaluate the effect of probability calibration on
  predicted default probabilities.
- Investigate whether calibration reduces the total
  cost of credit decisions.
- Examine the relationship between probability
  calibration and decision-threshold selection.

## Dataset

Default of Credit Card Clients
(UCI Machine Learning Repository).

- Total observations: 30,000
- Default rate: 22.12%
- Non-default rate: 77.88%

Dataset source:
https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

DOI: 10.24432/C55S3H

## Experimental Protocols

### Protocol A: Baseline Experiment

- Training set: 60%
- Calibration set: 20%
- Test set: 20%
- Random seed: 42
- Cost sensitivity analysis
- Customer-specific default cost analysis

### Protocol B: Repeated Random Splits

- 20 repeated stratified random splits
- Evaluation of cost-saving stability
- Paired statistical comparisons
- Holm multiple-testing correction

### Protocol C: Decision-Threshold Policies

- 20 repeated stratified random splits
- Logistic Regression
- Independent threshold-tuning set
- Comparison of fixed, cost-derived, and
  empirically tuned decision thresholds

## Machine Learning Models

### Base Models

- Logistic Regression
- Random Forest
- Gradient Boosting

### Miscalibrated Models

- Class-Weighted Logistic Regression
- SMOTENC Logistic Regression
- Random Undersampling Logistic Regression
- Gaussian Naive Bayes

## Calibration Methods

- Platt Scaling
- Isotonic Regression
- Prior Probability Correction
  (for the three rebalanced Logistic Regression models)

## Evaluation Metrics

- ROC-AUC
- Brier Score
- Log Loss
- Expected Calibration Error (ECE)
- Calibration Intercept
- Calibration Slope
- Total Decision Cost
- Mean Cost Savings

## Statistical Analysis

- Paired bootstrap confidence intervals
- 95% confidence intervals
- 20 repeated stratified random splits
- 17 statistical comparisons under Protocol B
- Exact Wilcoxon signed-rank test
- Holm multiple-testing correction

## Cost-Sensitive Decision Making

The baseline experiment uses hypothetical cost units:

- Default cost: 10,000
- Opportunity cost: 2,000
- Cost-derived decision threshold: 16.67%

Additional experiments examine different default
cost assumptions, customer-specific default costs,
and alternative decision-threshold policies.

## Key Findings

- Probability calibration provided limited benefits
  for models that were already reasonably well calibrated.

- Calibration substantially reduced probability bias
  and decision costs for rebalanced Logistic Regression
  models.

- Improved probability calibration did not necessarily
  lead to lower decision costs.

- The economic benefit of calibration depended on
  the original probability quality, cost assumptions,
  and decision policy.

- Gaussian Naive Bayes demonstrated that lower decision
  costs do not necessarily indicate a practically
  useful lending policy.

- Appropriate decision-threshold selection was an
  important factor in reducing credit decision costs.

## Repository Contents

- Credit_Default_Analysis.ipynb:
  Research implementation and experimental analysis.

- Final_Table_7_Unified.csv:
  Statistical analysis results.

- requirements.txt:
  Python environment dependencies.

- PNG files:
  Reliability diagrams for the seven prediction models,
  Gaussian Naive Bayes probability distribution,
  and cost sensitivity analysis.

## Reproducibility

To reproduce the experimental results:

1. Download the dataset from the UCI repository.
2. Open Credit_Default_Analysis.ipynb in Google Colab.
3. Install the dependencies listed in requirements.txt.
4. Upload the dataset to the working environment.
5. Run all notebook cells in sequential order.

## Implementation

- Python
- Google Colab
- Jupyter Notebook

## Author

Meyad Abdullah Alotaibi

Department of Information Systems  
Faculty of Computing and Information Technology  
Northern Border University  
Saudi Arabia

Master of Science in Data Science

## Research Status

Manuscript under preparation for journal submission.
