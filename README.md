# Student Pass Prediction using Decision Tree

## Project Overview

This project uses the Decision Tree Classification algorithm to predict whether a student will **Pass** or **Fail** based on:

* Study Hours
* Attendance Percentage
* Assignment Score

The project demonstrates the complete machine learning workflow, including data preparation, model training, evaluation, visualization, and prediction.

---

## Dataset

The dataset is created manually using Python.

### Features

| Feature    | Description                  |
| ---------- | ---------------------------- |
| Hours      | Number of study hours        |
| Attendance | Attendance percentage        |
| Assignment | Assignment performance score |

### Target

| Value | Meaning |
| ----- | ------- |
| 0     | Fail    |
| 1     | Pass    |

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## Machine Learning Workflow

1. Import required libraries
2. Create the dataset
3. Separate features and target
4. Split data into training and testing sets
5. Train a Decision Tree classifier using the Entropy criterion
6. Apply pre-pruning (`max_depth`, `min_samples_split`, `min_samples_leaf`)
7. Evaluate the model using:

   * Accuracy Score
   * Confusion Matrix
   * Classification Report
8. Display feature importance
9. Visualize the Decision Tree
10. Predict the result for a new student

---

## Model Evaluation

The model is evaluated using:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1-Score

---

## Decision Tree Visualization

The trained Decision Tree is visualized using `plot_tree()` from Scikit-learn to show how the model makes decisions.

---

## Sample Prediction

Input:

* Hours: 5
* Attendance: 82
* Assignment Score: 4

Predicted Result:

**Pass**

---

## Learning Outcomes

This project helped me understand:

* Decision Tree Classification
* Entropy
* Feature Importance
* Pre-Pruning
* Train-Test Split
* Confusion Matrix
* Classification Report
* Model Prediction
* Decision Tree Visualization

---

## Future Improvements

* Use a larger real-world dataset
* Perform hyperparameter tuning
* Compare Decision Tree with other classification algorithms
* Build a web application using Streamlit or Flask
* Deploy the model for online predictions

---

