
# Predicting the Age of Abalone Using Neural Networks

## Project Summary

This project explores the use of a multi-layer perceptron (MLP) neural network to predict the age of abalone based on their physical measurements. Traditionally, determining abalone age is a manual and time-consuming process involving shell cutting and microscopic analysis. This project demonstrates a machine learning approach that leverages easily obtained physical features to automate and accelerate age prediction, achieving a best model accuracy of approximately 64% on both training and test data.

---

## What's in This Repo

- **Predicting-Abalone-Age.ipynb** – Jupyter Notebook containing the complete analysis, including data loading, preprocessing, exploratory visualisations, MLP model training with hyperparameter tuning, and performance evaluation
- **Predicting-Abalone-Age-Report.pdf** – Detailed project report documenting the methodology, experiments, and results
- **README.md** – Project documentation and summary

---

## Dataset

- **Source:** UCI Machine Learning Repository ([Abalone Dataset](https://archive.ics.uci.edu/dataset/1/abalone))
- **Samples:** 4,177 abalone records
- **Features:**
  - Sex (encoded as: 0 = Male, 1 = Female, 2 = Infant)
  - Length (mm)
  - Diameter (mm)
  - Height (mm)
  - Whole weight (g)
  - Shucked weight (g)
  - Viscera weight (g)
  - Shell weight (g)
- **Target:** Ring age class (1: 0–7 years, 2: 8–10 years, 3: 11–15 years, 4: >15 years)

---

## Technology Stack

- **Programming Language:** Python
- **Libraries:**
  - scikit-learn (MLPClassifier)
  - NumPy, pandas (for data manipulation)
  - Matplotlib, seaborn (for visualisation)
- **Development Environment:** Jupyter Notebook or any Python IDE

---

## Process and Methodology

### 1. Data Preparation

- Transformed categorical features (Sex, Ring Age) into numerical classes.
- Randomly split data into training (60%) and testing (40%) sets.

### 2. Model Design

- **Base Model:** Multi-layer perceptron (MLP) classifier using scikit-learn’s `MLPClassifier`.
- **Input:** 8 physical features.
- **Output:** 4 classes (ring age categories).

### 3. Experimental Approach

A systematic grid search was performed to optimise the following parameters:

| Parameter         | Values Explored                |
|-------------------|-------------------------------|
| Hidden Neurons    | 5, 10, 15, 20                 |
| Learning Rate     | 0.0001, 0.001, 0.01, 0.03, 0.05, 0.1 |
| Hidden Layers     | 1, 2                          |
| Optimizer         | SGD, Adam                     |

- For each parameter, 10 experiments were run and mean accuracy was calculated.
- Early stopping was enabled to prevent overfitting (training stopped if loss did not improve by 0.00005 for 50 iterations).
- Random seed initialisation ensured robustness to weight initialisation[1](https://microsoftapc-my.sharepoint.com/personal/nidhiwadhwa_microsoft_com/Documents/Microsoft%20Copilot%20Chat%20Files/2700079_Nidhi_Wadhwa_Assignment_3_-_Foundations_of_Neural_Networks_-_Report_6630019_1298248589.pdf).

### 4. Evaluation

- Accuracy measured on both training and testing sets.
- 95% confidence intervals calculated for each experiment.
- Confusion matrices and ROC/AUC plots used for detailed performance analysis.

---

## Results

- **Best Model Parameters:**
  - Hidden Neurons: 20
  - Learning Rate: 0.05
  - Hidden Layers: 1
  - Optimizer: Adam
- **Performance:**
  - Training Accuracy: 0.6424
  - Testing Accuracy: 0.6423
- **Key Insights:**
  - More hidden neurons and a higher learning rate improved accuracy.
  - Adding more hidden layers did not improve performance.
  - Adam optimizer performed slightly better and trained faster than SGD.
  - The model classified younger abalone (classes 1 and 2) more accurately than older ones (classes 3 and 4)
