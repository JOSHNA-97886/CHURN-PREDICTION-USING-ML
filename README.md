# 🏦 Bank Customer Churn Prediction using Machine Learning

## 📌 Project Overview
This project predicts whether a bank customer is likely to leave the bank (customer churn) using Machine Learning techniques.

The main objective is to help banks identify customers who may leave their services and take suitable steps to improve customer retention.

## 🎯 Objectives
- Analyse bank customer information.
- Identify factors related to customer churn.
- Build a machine learning classification model.
- Predict whether a customer will stay or leave the bank.
- Evaluate model performance using accuracy and a confusion matrix.

## 📂 Dataset Information
The project uses the **Churn_Modelling.csv** dataset.

- Total records: 10,000
- Total columns: 14
- Target column: `Exited`

### Important Features
- CreditScore
- Geography
- Gender
- Age
- Tenure
- Balance
- NumOfProducts
- HasCrCard
- IsActiveMember
- EstimatedSalary

**Target Variable:**
- `Exited = 1` – Customer left the bank.
- `Exited = 0` – Customer stayed with the bank.

## 🛠️ Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Machine Learning

## ⚙️ Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Exploration:** Examined dataset shape, columns, data types and statistical information.
3. **Data Cleaning:** Checked for missing values.
4. **Feature Preparation:** Prepared the input features and target variable for modelling.
5. **Feature Importance:** Used Extra Trees Regressor to examine feature importance.
6. **Data Splitting:** Split the dataset into 80% training data and 20% testing data using `random_state=42`.
7. **Feature Scaling:** Applied StandardScaler to standardize the training and testing features.
8. **Model Building:** Trained a Random Forest Classifier.
9. **Model Evaluation:** Evaluated predictions using accuracy score and confusion matrix.
10. **Model Saving:** Saved the trained model using Pickle.

## 🤖 Machine Learning Algorithm
**Random Forest Classifier**

Random Forest is a supervised machine learning algorithm that combines multiple decision trees to make predictions. It is used here to classify customers into two categories: stayed or exited.

## 📊 Model Performance

The recorded model evaluation results are:

| Metric | Result |
|---|---:|
| Accuracy | **86.90%** |
| True Negatives | 1549 |
| False Positives | 58 |
| False Negatives | 204 |
| True Positives | 189 |

The model achieved an accuracy of **86.90%** on the test dataset.

## 📁 Project Files

- `churnusingML.ipynb` – Jupyter Notebook containing the complete implementation.
- `Churn_Modelling.csv` – Dataset used for training and testing.
- `Customer_Churn_Prediction.pkl` – Saved Random Forest model.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload `churnusingML.ipynb`.
4. Upload `Churn_Modelling.csv` to your working environment.
5. Update the dataset path if required.
6. Run all notebook cells.
7. View the model predictions and evaluation results.

## 💾 Save the Trained Model

The trained Random Forest model is saved using Pickle:

```python
import pickle

with open('Customer_Churn_Prediction.pkl', 'wb') as file:
    pickle.dump(rf, file)
```

## 🚀 Future Improvements
- Compare Random Forest with other classification algorithms.
- Improve model performance through hyperparameter tuning.
- Build a simple web application for customer churn prediction.
- Provide customer retention recommendations based on predictions.

## 👩‍💻 Author

**Joshna**

GitHub: [JOSHNA-97886](https://github.com/JOSHNA-97886)

---

⭐ If you find this project useful, please consider giving it a star!
