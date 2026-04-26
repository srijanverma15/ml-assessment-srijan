# Part B — Theory Answers

## Q1. Why is feature scaling important?
Feature scaling is important because machine learning algorithms are sensitive to the scale of data. Features with larger values can dominate the model and bias the results.

Scaling ensures that all features contribute equally, especially in distance-based algorithms like K-Means and models like Linear Regression.

---

## Q2. Difference between classification and regression
Classification is used when the target variable is categorical, such as predicting whether a patient has a disease (yes/no).

Regression is used when the target variable is continuous, such as predicting the number of items sold.

In short, classification predicts categories, while regression predicts numerical values.

---

## Q3. What is overfitting?
Overfitting occurs when a model learns the training data too well, including noise and irrelevant patterns.

As a result, it performs very well on training data but poorly on unseen test data.

It reduces the model's ability to generalize.

---

## Q4. Why use Random Forest over Decision Tree?
Random Forest is preferred because it combines multiple decision trees, reducing overfitting and improving accuracy.

It provides better generalization and more stable predictions.

---

## Q5. What is the Elbow Method?
The Elbow Method is used to determine the optimal number of clusters in K-Means clustering.

It plots the number of clusters against WCSS.

The point where the curve bends (elbow point) indicates the optimal number of clusters.