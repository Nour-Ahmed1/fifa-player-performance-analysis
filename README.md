# FIFA Player Performance Prediction & Analysis

> A comprehensive Machine Learning pipeline for analyzing and predicting FIFA player performance, emphasizing advanced hyperparameter tuning and ensemble methods.

## About The Project

This project focuses on evaluating and predicting the performance metrics of football players using a rich FIFA dataset. The core strength of this project lies in its rigorous approach to model evaluation and optimization.

It transitions from building baseline linear and non-linear models to fine-tuning complex algorithms using robust validation techniques. Ultimately, it leverages ensemble learning strategies to combine multiple optimized models into a single, highly accurate predictive engine.

## Pipeline Architecture & Key Features

1. **Data Preprocessing & Feature Engineering:** \* Cleaned raw FIFA datasets, handled missing values, and engineered relevant features to accurately represent player attributes and statistics.

2. **Baseline Modeling:** \* Established baseline performance metrics using basic algorithms: **Linear Regression, Polynomial Regression, Logistic Regression, and K-Nearest Neighbors (KNN)**.

3. **Advanced Optimization & Hyperparameter Tuning:** \* Focused on scaling and optimizing complex models: **Support Vector Machines (SVM), Random Forest, and advanced KNN**.
   - Implemented **Grid Search** for exhaustive hyperparameter tuning.
   - Utilized **Validation Curves** to visualize model performance and prevent overfitting.
   - Applied **K-Fold Cross-Validation** to ensure the models are robust and generalize well to unseen data.

4. **Ensemble Learning:** \* Constructed a high-performance final model using **Stacking** and **Voting** ensemble techniques, aggregating the predictions of the highly-tuned models to achieve superior accuracy.

## Tech Stack

- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (Linear/Logistic Regression, Ridge, Lasso, Naive Bayes, Polynomial Features)
- **Model Evaluation:** Stratified K-Fold, Cross-Validation, Validation Curves, Confusion Matrix
- **Environment:** Jupyter Notebook

## Repository Structure

- `fifa_analysis.ipynb`: The main Jupyter Notebook containing the full workflow, from data preprocessing to the final ensemble model evaluation.

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/Nour-Ahmed1/fifa-player-performance-analysis.git](https://github.com/Nour-Ahmed1/fifa-player-performance-analysis.git)
   ```
2. Install the necessary dependencies:
   ```bash
   pip install pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook fifa_analysis.ipynb
   ```
