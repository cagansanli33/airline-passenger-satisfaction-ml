
# Airline Passenger Satisfaction Prediction

This was a group project for one of our Computer Science courses at PJAIT in June 2025.

## About the Project

We wanted to find out whether passenger satisfaction could be predicted using airline survey data. We focused on economy class passengers and compared four different machine learning models.

We chose this topic because understanding passenger satisfaction can help airlines improve their services.

## Dataset

We used a publicly available dataset from Kaggle containing airline passenger satisfaction survey responses.

[View the dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)

## Exploratory Data Analysis

Before training the models, we examined passenger demographics, travel habits, service ratings and flight delays to better understand the dataset.

![Data Analysis](results/data-analysis-1.png)

![Service Ratings](results/data-analysis-2.png)

![Passenger Satisfaction](results/data-analysis-3.png)

## Our Approach

We started by exploring the dataset and preparing it for model training. This involved removing unnecessary data, encoding categorical variables and scaling numerical values where needed.

After preparing the data, we trained four classification models and compared their performance.

## Results

| Model | Accuracy | F1 Score | ROC AUC |
|---|---:|---:|---:|
| Random Forest | **91.7%** | **0.777** | **0.956** |
| Logistic Regression | 85.1% | 0.624 | 0.822 |
| Decision Tree | 90.5% | 0.734 | 0.933 |
| Single Layer Perceptron | 91.0% | 0.769 | 0.945 |

### Random Forest

Random Forest gave us the best results across all three evaluation metrics, reaching an accuracy of 91.7%.

![Random Forest](results/random-forest.png)

### Logistic Regression

Logistic Regression was the simplest model we tested. It achieved an accuracy of 85.1%, but performed less effectively than the other models.

![Logistic Regression](results/logistic-regression.png)

### Decision Tree

Decision Tree achieved an accuracy of 90.5% and helped us understand which features were important for predicting passenger satisfaction.

![Decision Tree](results/decision-tree.png)

### Single Layer Perceptron

The Single Layer Perceptron achieved an accuracy of 91.0%, making it the second best performing model in our comparison.

## Conclusion

Random Forest performed best overall, followed closely by the Single Layer Perceptron.

One of the main challenges during the project was preparing the data correctly before training the models. Comparing different models also helped us understand how their performance can vary when working with the same dataset.


## Documentation

The full project report includes our methodology, model comparison, results and exploratory data analysis.

[View the project report (PDF)](project-report.pdf)

This repository contains the results and documentation from our original university project. We no longer have access to the original modelling workspace.


## Authors

Ali Cagan Sanli  
Artur Nikytenko

Polish-Japanese Academy of Information Technology  
Warsaw, Poland  
June 2025
