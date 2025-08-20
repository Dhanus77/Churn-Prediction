# Customer Churn Prediction in Banking Sector

## Project Overview

Customer churn poses a significant challenge to the banking industry, where retaining clients is crucial for revenue stability. This project implements a **Dynamic Predictive Analytics Framework** that uses **Machine Learning models** to predict customer churn and help banks take proactive retention measures.

By leveraging historical data (demographics, transaction history, credit score, account activity, etc.), the system identifies customers likely to leave and enables banks to design personalized interventions.

---

## Features

* Data preprocessing and feature engineering (handling missing values, encoding, scaling).
* Implementation of multiple ML models:

  * Logistic Regression
  * Decision Trees
  * Random Forest Classifier
  * Gradient Boosting Classifier
  * Support Vector Classifier (SVC)
  * K-Nearest Neighbors (KNN)
* Handling imbalanced data using SMOTE.
* Model evaluation with accuracy, precision, recall, F1-score, and confusion matrix.
* Comparison of models with performance visualization.
* Tkinter-based GUI for real-time churn prediction.

---

## System Architecture

1. Data Collection & Preprocessing – Cleaning, feature engineering, and handling imbalance.
2. Model Training – Multiple ML classifiers trained and tuned.
3. Evaluation – Performance measured using validation metrics.
4. Deployment – GUI-based system for customer churn prediction.

---

## Requirements

### Hardware

* CPU: Intel Core i7 / AMD Ryzen 7 (or equivalent)
* RAM: 8 GB or higher
* Storage: 60+ GB free

### Software / Libraries

* Python 3.8+
* Jupyter Notebook / VS Code
* NumPy, Pandas, Scikit-learn
* TensorFlow / PyTorch (for advanced extensions)
* Seaborn & Matplotlib (for visualization)
* imbalanced-learn (for SMOTE)
* Tkinter (for GUI)

---

## Dataset

* Dataset used: **Bank Customer Churn Dataset** (Churn\_Modelling.csv).
* Features include: `CreditScore`, `Age`, `Tenure`, `Balance`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, `EstimatedSalary`, `Geography`, `Gender`, etc.
* Target variable: `Exited` (1 = customer left, 0 = retained).

---

## Results

* Multiple models were trained and compared.
* Ensemble methods like Random Forest and Gradient Boosting achieved the best accuracy.
* GUI application enables user-friendly prediction.

---

## Future Enhancements

* Integration with CRM systems for real-time alerts.
* Use of Explainable AI (XAI) for transparency.
* Real-time churn detection with automated customer retention actions.
* Deep Learning models (LSTMs) for sequential customer behavior analysis.

---

## Author

* Dhanus D (221501502)

Contact: **[ddhanus047@gmail.com](mailto:ddhanus047@gmail.com)**



---

Do you also want me to add a **"Project Structure" section** (with folders like `data/`, `notebooks/`, `models/`, `gui/`) so your GitHub repo looks more organized and professional?
