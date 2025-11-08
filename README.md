# 02-Linear-Regression-from-Scratch

This is my second portfolio project, where I build a complete Linear Regression model from the ground up using only NumPy. The goal is to understand the core mechanics of how a model "learns" by implementing **Gradient Descent**.

## 🎯 Project Goal

Instead of using a library like `scikit-learn`, I wanted to build the "engine" myself. This project implements the Gradient Descent algorithm to find the "best-fit" line for a set of synthetic data points.

## 📖 The Core Concepts

A model "learns" by iteratively trying to minimize its error. This process is called **Gradient Descent**.

1.  **The Line:** A simple line is $y = mx + b$. We can rewrite this with a "theta" vector: $y = \theta \cdot X$.
2.  **The Cost Function:** We need a way to measure "how wrong" our line is. We use the **Mean Squared Error (MSE)**. This function is a "valley," and our goal is to find the lowest point.
3.  **The Gradient:** This is a calculus term for the *slope* of the valley. The gradient tells us which way is "downhill."
4.  **The Loop:**
    * Start with a random guess for $\theta$ ($m$ and $b$).
    * Calculate the gradient (the downhill slope).
    * "Nudge" our $\theta$ in the downhill direction.
    * Repeat 1000s of times until we're at the bottom of the valley.

## 📊 The Result

I created synthetic data with the true formula $y = 3 + 4x + \text{noise}$.

After 1,000 iterations of gradient descent, my model converged on:
* **$\theta_0$ (intercept/bias):** ~3.0
* **$\theta_1$ (slope/weight):** ~4.0

The model successfully "found" the original numbers I hid in the data. The final plot in `linear_regression.ipynb` shows the learned red line cutting perfectly through the noisy data points.

## 🏃 How to Run This Project

1.  Clone this repository: `git clone https://github.com/YourUsername/linear-regression-scratch.git`
2.  Navigate to the folder: `cd linear-regression-scratch`
3.  Install the required libraries (if you don't have Anaconda):
    ```bash
    pip install numpy matplotlib jupyter
    ```
4.  Open the notebook:
    ```bash
    jupyter notebook linear_regression.ipynb
    ```