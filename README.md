# Multiple Variable Linear Regression from Scratch
This repository contains a pure Python implementation of Multiple Variable Linear Regression. The project demonstrates the core mathematical concepts behind machine learning, including vectorization, cost functions, and optimization using gradient descent, without the use of high-level machine learning frameworks like Scikit-Learn.

# Overview
The goal of this model is to predict a target value (y) based on multiple input features (x) using a linear relationship:
				f_(w,b)_(x) = w.x + b

Where:
w is the weight vector.
b is the bias scalar.
x is the input feature vector.

# Features
The notebook provides a step-by-step walkthrough of the following components:

1.Vectorized Model Prediction: Efficiently computes predictions using np.dot.
2.Mean Squared Error (MSE) Cost Function: Quantifies the model's performance by measuring the average squared difference between predictions and target values.
3.Gradient Computation: Implementation of partial derivatives to guide the optimization.
4.Gradient Descent Optimization: An iterative algorithm that updates parameters to minimize the cost function based on a specified learning rate ($\alpha$).
5.Performance Monitoring: Tracks cost history across iterations to ensure convergence.

# Requirements
To run the notebook, ensure you have the following Python libraries installed:

1.NumPy
2.Matplotlib

# Usage

1.Data Setup: The notebook initializes with a sample training set featuring 4 input variables (e.g., area, bedrooms, floors, and age).
2.Initialization: Parameters $w$ and $b$ are initialized to zero before training.
3.Training: The training process is triggered by calling the gradient_descent function with a learning rate (default 1.0e-7) and a user-defined number of iterations.
4.Prediction: After training, the model outputs predicted values alongside the actual targets to verify accuracy.

# Visualizations
The project includes built-in plotting functionality to visualize:

Cost vs. Iterations: A dual-axis plot showing the rapid initial decrease in cost and the long-term convergence of the model.
