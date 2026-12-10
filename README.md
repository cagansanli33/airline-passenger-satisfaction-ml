
# Airline Passenger Satisfaction Prediction

This was a group project for one of our Computer Science courses at PJAIT in June 2025.

## About the Project

We wanted to find out whether passenger satisfaction could be predicted using airline survey data. We focused on economy class passengers and compared four different machine learning models.

We chose this topic because understanding passenger satisfaction can help airlines improve their services.

## Dataset

We used a publicly available dataset from Kaggle containing airline passenger satisfaction survey responses.

[View the dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)

## Our Approach

We started by exploring the dataset and preparing it for model training. This involved removing unnecessary data, encoding categorical variables and scaling numerical values where needed.

After preparing the data, we trained four classification models and compared their performance.

## Results

| Model | Accuracy | F1 Score | ROC AUC |
|---|---:|---:|---:|
| Random Forest | 91.7% | 0.777 | 0.956 |
| Logistic Regression | 85.1% | 0.624 | 0.822 |
| Decision Tree | 90.5% | 0.734 | 0.933 |
| Single Layer Perceptron | 91.0% | 0.769 | 0.945 |

Random Forest performed best across all three evaluation metrics. The Single Layer Perceptron also produced good results, while Logistic Regression had the lowest accuracy.

One of the main challenges during the project was preparing the data correctly before training the models.

## Documentation

This repository contains the results and documentation from our original university project. We no longer have access to the original modelling workspace.

## Authors

Ali Cagan Sanli  
Artur Nikytenko

Polish-Japanese Academy of Information Technology  
Warsaw, Poland  
June 2025
