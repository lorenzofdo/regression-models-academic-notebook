# Linear and Logistic Regression – Academic Notebook

## Overview
This project is an academic exploration of linear and logistic regression models, implemented manually to gain a deep understanding of their mathematical foundations, optimization behavior, and generalization properties. The work focuses on comparing analytical solutions with gradient-based methods, as well as analyzing the impact of hyperparameters, regularization, and validation strategies.

The project is presented as an HTML export of the original notebook, including explanations, visualizations, and intermediate outputs.

---

## Objectives
- Implement linear regression using:
    - Analytical solution (least squares)
    - Gradient Descent
- Compare convergence, predictions, and error metrics between methods
- Analyze learning rate behavior and overfitting
- Improve generalization using cross-validation
- Explore regularization techniques (Lasso and Ridge)
- Implement logistic regression using batch and stochastic gradient descent

---

## Linear Regression
The linear regression models were implemented manually with normalized input features.

### Key Aspects
- Train/validation split (70/30)
- Comparison of predictions between analytical and gradient descent solutions
- Visualization of predicted vs real values
- Analysis of convergence and cost evolution
- Manual tolerance-based stopping criteria

Both approaches converged to the same parameters, accuracy, and SSR, confirming the correctness of the implementations.

---

## Model Evaluation & Generalization
- Training and test error curves were plotted to detect overfitting
- K-Fold Cross-Validation (5 folds) was implemented
- Cross-validation significantly improved average accuracy
- Synthetic data with Gaussian noise was added to analyze robustness and overfitting behavior

The results showed stable performance across folds, indicating good generalization for this controlled problem.

---

## Regularization
An additional experiment explored:
- **Lasso (L1) Regularization**
- **Ridge (L2) Regularization**

A random, non-informative feature was introduced to study coefficient behavior:
- Lasso drove irrelevant coefficients to zero
- Ridge reduced coefficients asymptotically without nullifying them

Regularization paths were visualized to analyze the effect of different alpha values.

---

## Logistic Regression
Logistic regression models were implemented using:
- Batch Gradient Descent
- Stochastic Gradient Descent

### Key Aspects
- Manual implementation with tolerance-based convergence
- Careful tuning of learning rates to avoid excessive execution times
- Visualization of cost functions over iterations
- Decision boundary plots for both batch and stochastic approaches

The resulting decision boundaries showed approximately linear separability between classes.

---

## Notebook Format
This repository includes an **HTML export of the original academic notebook**, which contains:
- Full code implementations
- Detailed explanations
- Visualizations and plots
- Outputs and intermediate results

The HTML file is provided for **educational and visualization purposes only** and is not intended to represent production-ready or reusable code.

---

## Technologies Used
- Python
- NumPy
- Matplotlib
- Manual implementation of optimization algorithms
- Linear and Logistic Regression
- Cross-Validation
- Regularization (Lasso & Ridge)

---

## Academic Context
This project was developed as part of an academic assignment focused on understanding regression models, optimization techniques, and the practical impact of hyperparameters through experimentation and visualization.

---

## Author
**Lorenzo Ferrer de Oya**  
Data Science and Artificial Intelligence Engineer
