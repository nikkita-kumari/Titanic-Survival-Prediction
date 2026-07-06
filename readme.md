# 🚢 Titanic Survival Prediction (Learning Project)

## 📖 About This Project

This is one of my beginner machine learning projects where I learned how to build a classification model using the Titanic dataset.

The goal of this project was to understand the complete machine learning workflow—from data preprocessing and exploratory data analysis (EDA) to training a Logistic Regression model and evaluating its performance.

---

## 🎯 Objective

Predict whether a passenger survived the Titanic disaster based on features such as:

- Passenger Class
- Age
- Sex
- Fare
- Embarked
- Cabin
- Family Size (SibSp & Parch)
- Passenger Title (Mr, Mrs, Miss, etc.)

---

## 🛠️ What I Learned

While working on this project, I learned:

- Loading datasets using Pandas
- Data cleaning and handling missing values
- Exploratory Data Analysis (EDA)
- Feature engineering
- Working with categorical variables
- One-Hot Encoding
- Train-Test Split
- Logistic Regression
- Confusion Matrix
- Accuracy, Precision, Recall and F1-Score
- Model evaluation using Scikit-Learn

---

## 📚 Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📊 Model Performance

Classification Report

```text
              precision    recall    f1-score    support

0                 0.82       0.91       0.86        163
1                 0.84       0.68       0.75        104

accuracy                                0.82        267
macro avg         0.83       0.80       0.81        267
weighted avg      0.83       0.82       0.82        267
```

### Summary

- ✅ Accuracy: **82%**
- ✅ Precision: **83% (average)**
- ✅ Recall: **80% (macro average)**
- ✅ F1-Score: **81% (macro average)**

---

## 📂 Project Files

```
Titanic-Survival-Prediction/
│
├── eda1.ipynb
├── train.csv
├── test.csv
├── README.md
```

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/nikkita-kumari/Titanic-Survival-Prediction.git
```

2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run all the cells in `eda1.ipynb`.

---

## 🌱 Future Improvements

As I continue learning machine learning, I plan to improve this project by:

- Trying Random Forest and XGBoost
- Performing Hyperparameter Tuning
- Using Cross Validation
- Improving Feature Engineering
- Comparing multiple machine learning models

---

## 💡 Note

This project is part of my machine learning learning journey. I'm continuously improving my skills by building projects, solving problems, and learning new concepts.

Feedback and suggestions are always welcome!

---

