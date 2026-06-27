# Customer Purchase Prediction Using Logistic Regression

## About

This project implements logistic regression from scratch to predict whether a customer is likely to make a purchase based on website browsing behavior.

The project uses a small sample dataset with two behavioral features: time spent on the website and number of pages visited. The goal is to demonstrate the core mechanics of logistic regression, including the sigmoid function, cost function, gradient descent, regularization, prediction, and model evaluation.

## Project Overview

Customer purchase prediction is a common business analytics problem in e-commerce and digital marketing. By analyzing browsing behavior, businesses can better understand purchase intent and identify users who may be more likely to convert.

This project walks through a manual implementation of logistic regression rather than relying directly on a machine learning library. It focuses on understanding how the algorithm works under the hood.

The workflow includes:

* Defining a small customer behavior dataset
* Visualizing purchase and non-purchase patterns
* Implementing the sigmoid function
* Building the logistic regression cost function
* Training model parameters with gradient descent
* Testing different learning rates and regularization values
* Making purchase predictions
* Evaluating training accuracy

## Dataset

The dataset contains 6 customer sessions with the following variables:

| Feature         | Description                                                               |
| --------------- | ------------------------------------------------------------------------- |
| Time on Website | Number of minutes a customer spent browsing                               |
| Pages Visited   | Number of pages viewed during the session                                 |
| Purchase        | Target variable, where `1` means purchased and `0` means did not purchase |

The dataset is manually defined inside the notebook and is used for instructional purposes.

## Data Visualization

![Customer Purchase Data](images/customer_purchase_data.png)

The scatter plot shows customer sessions based on time spent on the website and number of pages visited. Customers who purchased are shown separately from customers who did not purchase.

The visual pattern suggests that customers who spent more time on the website and visited more pages were more likely to make a purchase.

## Methodology

The project implements logistic regression step by step:

1. **Sigmoid Function**
   Converts model output into a probability between 0 and 1.

2. **Cost Function**
   Measures how far the model predictions are from the actual purchase labels.

3. **Gradient Descent**
   Updates the weights and bias iteratively to reduce prediction error.

4. **Regularization**
   Adds a penalty to large weights to reduce overfitting risk.

5. **Prediction Function**
   Converts predicted probabilities into class labels using a threshold of 0.5.

## Key Results

| Output            |                Value |
| ----------------- | -------------------: |
| Initial Cost      |               0.6931 |
| Final Accuracy    |               100.0% |
| Final Predictions | `[0, 0, 1, 1, 0, 1]` |

The notebook also tested different learning rates and regularization values.

| Learning Rate | Lambda | Regularized Cost |
| ------------: | -----: | ---------------: |
|         0.001 |      0 |           0.5001 |
|         0.001 |   0.01 |           0.5001 |
|         0.001 |    0.1 |           0.5006 |
|          0.01 |      0 |           0.2780 |
|          0.01 |   0.01 |           0.2785 |
|          0.01 |    0.1 |           0.2830 |
|           0.1 |      0 |           0.0161 |
|           0.1 |   0.01 |           0.0346 |
|           0.1 |    0.1 |           0.2010 |

## Important Note on Evaluation

The reported 100% accuracy is based on the same small dataset used during training. This means the result should be interpreted as a demonstration of logistic regression mechanics, not as proof of real-world model generalization.

A stronger future version of this project would use a larger dataset, train-test splitting, cross-validation, and additional evaluation metrics such as precision, recall, F1-score, and ROC-AUC.

## Key Takeaways

* Logistic regression can model binary outcomes such as purchase or no purchase.
* The sigmoid function converts linear model output into purchase probabilities.
* Gradient descent improves the model by iteratively updating weights and bias.
* Learning rate strongly affects how quickly the model reduces cost.
* Regularization helps control model complexity, but its impact depends on the dataset and parameter settings.
* Small datasets are useful for learning algorithm mechanics, but larger datasets are needed for real-world evaluation.

## Repository Structure

```text
customer_purchase_prediction/
  images/
    customer_purchase_data.png
  notebooks/
    customer_purchase_prediction_logistic_regression.ipynb
  .gitignore
  README.md
```

## Notebook

The main notebook is located at:

```text
notebooks/customer_purchase_prediction_logistic_regression.ipynb
```

## Tools and Libraries

* Python
* NumPy
* Matplotlib
* Jupyter Notebook

## Portfolio Relevance

This project demonstrates foundational machine learning knowledge, including binary classification, logistic regression, cost functions, gradient descent, regularization, and model interpretation.

## Author

Edidiong Ibokete
[GitHub Profile](https://github.com/Eddy-bok)
