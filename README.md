# NexusPay Transaction Fraud Detection

A machine learning project focused on detecting fraudulent ("ghost") transactions in a fintech transaction dataset.

## Project Overview

The goal of this project is to build a classification model capable of identifying fraudulent transactions that may not follow common behavioral fraud patterns.

The dataset combines transaction information with internal processing metadata, based on the hypothesis that hidden patterns in the processing infrastructure may help identify fraudulent transactions.

## Data Preprocessing

The preprocessing pipeline includes:

- Converting timestamp values into numerical seconds
- Normalizing numerical features
- Encoding categorical features using One-Hot Encoding
- Preparing training and test datasets for machine learning

## Model

Several classification approaches were explored, including:

- Logistic Regression
- Random Forest

The Random Forest classifier achieved the best performance in the experiments.

### Best Model

- Algorithm: Random Forest Classifier
- Number of trees: 500
- Random State: 42
- Class Weight: None
- Evaluation metric: Accuracy

## Output

The final prediction file contains:

- `user_id`
- `is_fraud`

## Technologies

- Python
- Pandas
- Scikit-learn
- Machine Learning
- Jupyter Notebook

## Result

The best achieved competition score was **43**.
