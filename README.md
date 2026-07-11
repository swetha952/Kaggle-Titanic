# 🚢 Titanic Survival Prediction using Machine Learning

A complete end-to-end Machine Learning project that predicts whether a passenger survived the Titanic disaster using the Kaggle Titanic dataset.

## 📌 Project Overview

The goal of this project is to build a classification model that predicts passenger survival based on demographic and travel information. The project follows a complete machine learning workflow, from data preprocessing and exploratory data analysis (EDA) to feature engineering, model building, evaluation, and hyperparameter tuning.

---

## 📂 Dataset

* **Source:** Kaggle Titanic - Machine Learning from Disaster
* **Training Dataset:** `train.csv`
* **Testing Dataset:** `test.csv`

Target Variable:

* `Survived`

  * `0` → Did Not Survive
  * `1` → Survived

---

## 📊 Exploratory Data Analysis (EDA)

Performed detailed data analysis to understand the dataset:

* Checked missing values
* Generated descriptive statistics
* Analyzed feature distributions
* Created correlation matrix
* Studied survival rates by:

  * Gender
  * Passenger Class
  * Age
  * Fare
  * Embarkation Port
  * Family Size

---

## 🛠 Data Preprocessing

* Filled missing values

  * Age → Median
  * Embarked → Mode
  * Cabin → Extracted Deck information
* Removed unnecessary features
* Encoded categorical variables using One-Hot Encoding
* Created training and validation datasets

---

## ⚙ Feature Engineering

Created additional features to improve model performance:

* **FamilySize**
* **IsAlone**
* **Deck** (Extracted from Cabin)
* **Title** (Extracted from Name)

These engineered features significantly improved the predictive capability of the model.

---

## 🤖 Machine Learning Models

The following models were implemented and compared:

* Logistic Regression
* Random Forest Classifier

Model evaluation included:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Cross Validation
* Hyperparameter Tuning

---

## 📈 Results

| Model               | Accuracy              |
| ------------------- | --------------------- |
| Logistic Regression | **81.0%**             |
| Random Forest       | Improved after tuning |

---

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Kaggle Notebook

---

## 📁 Project Structure

```text
Titanic-Survival-Prediction/
│
├── train.csv
├── test.csv
├── submission.csv
├── Titanic_Survival_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/your-username/Titanic-Survival-Prediction.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## 🎯 Future Improvements

* XGBoost
* LightGBM
* CatBoost
* Ensemble Learning
* SHAP Explainability
* Automated Hyperparameter Optimization
* Model Deployment using Flask or FastAPI

---

## 👤 Author

**Swetha C R**

B.Tech Artificial Intelligence & Data Science

---

## ⭐ Acknowledgements

* Kaggle Titanic Competition
* Scikit-learn Documentation
* Pandas Documentation
* NumPy Documentation

If you found this project helpful, consider giving this repository a ⭐.
