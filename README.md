# Wine Quality Classification

## Objective
Predict whether a red wine is good (quality 7 or higher).

## Dataset
UCI Red Wine Quality.

## Steps performed
EDA, duplicate removal, binary binning, stratified split, Random Forest, SGD and SVC, evaluation and feature importance.

## Tools
Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Outcome
Random Forest: accuracy 0.875, F1 (good) 0.55, against a 0.864 baseline. SVC: recall (good) 0.78.

## How to run
```
pip install -r requirements.txt
jupyter notebook 03_wine_quality_classification.ipynb
```
