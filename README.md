# 💳 Credit Risk Prediction using Machine Learning

An end-to-end machine learning project that predicts whether a loan applicant is a **Good** or **Bad** credit risk based on demographic and financial information.

The project compares multiple classification algorithms, tunes their hyperparameters, and uses the best-performing model in an interactive Streamlit application.

---

## 📌 Project Overview

Financial institutions need to assess the risk associated with lending money to applicants. This project builds a machine learning model that analyzes applicant information and predicts their credit risk.

The complete workflow includes:

* Exploratory Data Analysis (EDA)
* Data preprocessing
* Categorical feature encoding
* Model training and comparison
* Hyperparameter tuning
* Model evaluation
* Model serialization using Joblib
* Interactive prediction interface using Streamlit

---

## 📊 Dataset

The project uses the **German Credit Risk Dataset**, which contains demographic and financial information about loan applicants.

### Features Used

| Feature          | Description                           |
| ---------------- | ------------------------------------- |
| Age              | Age of the applicant                  |
| Sex              | Gender of the applicant               |
| Job              | Job category from 0 to 3              |
| Housing          | Housing status: own, rent, or free    |
| Saving accounts  | Applicant's savings account category  |
| Checking account | Applicant's checking account category |
| Credit amount    | Amount of credit requested            |
| Duration         | Loan duration in months               |

### Target Variable

The model predicts:

* **Good Credit Risk**
* **Bad Credit Risk**

---

## 🔍 Exploratory Data Analysis

The dataset was analyzed to understand:

* Dataset structure and feature types
* Missing values
* Target class distribution
* Numerical feature distributions
* Relationships between applicant characteristics and credit risk

The insights from the analysis were used to guide preprocessing and model development.

---

## ⚙️ Data Preprocessing

The preprocessing workflow includes:

* Handling missing values
* Removing unnecessary columns
* Encoding categorical variables
* Splitting the dataset into training and testing sets
* Saving trained encoders for consistent predictions

The same encoders used during model training are loaded by the Streamlit application to transform new user inputs.

---

## 🤖 Model Comparison

Multiple classification algorithms were trained and compared:

| Model         | Test Accuracy |
| ------------- | ------------: |
| Decision Tree |         58.1% |
| Random Forest |         61.9% |
| Extra Trees   |         64.8% |
| **XGBoost**   |     **69.5%** |

Hyperparameter tuning was performed using **GridSearchCV**.

XGBoost achieved the highest test accuracy and was selected as the final model.

---

## 🏆 Final Model

**Model:** XGBoost Classifier
**Test Accuracy:** 69.5%

The trained model is saved using Joblib and loaded into the Streamlit application to make predictions on new applicant data.

---

## 🖥️ Interactive Streamlit Application

The project includes a local Streamlit interface that allows users to enter applicant information and generate a credit risk prediction.

### User Inputs

* Age
* Sex
* Job category
* Housing status
* Saving account status
* Checking account status
* Credit amount
* Loan duration

### Prediction Output

The model classifies the applicant as:

* 🟢 **GOOD Credit Risk**
* 🔴 **BAD Credit Risk**

---

## 🛠️ Tech Stack

* Python
* Pandas
* Scikit-learn
* XGBoost
* Joblib
* Streamlit
* Jupyter Notebook

---

## 📁 Project Structure

```text
credit-risk-model/
│
├── analysis_model.ipynb
├── app.py
├── german_credit_data.csv
├── xgb_model.pkl
│
├── Sex_encoder.pkl
├── Housing_encoder.pkl
├── Saving accounts_encoder.pkl
├── Checking account_encoder.pkl
├── target_encoder.pkl
│
├── requirements.txt
└── README.md
```

---

## ▶️ Run the Project Locally

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd credit-risk-prediction
```

### 2. Install the required libraries

```bash
pip install -r requirements.txt
```

### 3. Launch the application

```bash
streamlit run app.py
```

The Streamlit application will open in your browser.

---

## 📦 Requirements

```text
streamlit
pandas
scikit-learn
xgboost
joblib
```

---

## 🔮 Future Improvements

* Improve missing-value handling instead of dropping incomplete records
* Evaluate precision, recall, F1-score, and ROC-AUC
* Add confusion matrix visualization
* Compare models using cross-validation scores
* Display credit risk probabilities
* Explore additional feature engineering
* Build a complete preprocessing and modeling pipeline

---

## 📚 Key Learnings

Through this project, I gained practical experience in:

* Building an end-to-end machine learning classification workflow
* Performing exploratory data analysis
* Comparing multiple classification algorithms
* Hyperparameter tuning with GridSearchCV
* Encoding categorical features
* Saving and loading trained models
* Connecting a machine learning model to a Streamlit interface

---

## 👤 Author

**Aman Kumar**
