# 🎓 Predict a Student's Exam Marks out of 100

This project uses **Machine Learning (Linear Regression)** to predict a student's exam marks out of 100, based on their study hours and attendance percentage.

## 📌 Problem Statement
Given a student's:
- Study hours per day
- Class attendance percentage

...can we **predict** what marks they will score in the exam?

## 📊 Dataset
A synthetic dataset of **20 students** was created with the following columns:

| Column | Description |
|---|---|
| `Study_Hours` | Number of hours studied per day |
| `Attendance_Percentage` | Class attendance in percentage |
| `Exam_Marks` | Final exam marks out of 100 (Target) |

## 🤖 Model Used
**Linear Regression** — a simple and effective algorithm for predicting continuous values.

## ⚙️ Steps Followed

1. **Data Preparation** — Created a dummy dataset with 20 students
2. **Data Preprocessing** — Separated features (X) and target (y)
3. **Train-Test Split** — 80% training, 20% testing
4. **Model Training** — Fitted a Linear Regression model
5. **Evaluation** — Measured accuracy using MAE and MSE
6. **Prediction** — Predicted marks for a new student

## 📈 Results

| Metric | Value |
|---|---|
| Mean Absolute Error (MAE) | **5.78** |
| Mean Squared Error (MSE) | **40.27** |

> A MAE of 5.78 means the model is off by only ~6 marks on average — quite good!

## 🔮 Sample Prediction
```
Input  → Study Hours: 6, Attendance: 85%
Output → Predicted Marks: 59.78 / 100
```

## 🛠️ Libraries Used
```
pandas
numpy
scikit-learn
```

## 🚀 How to Run
```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook "Predict a student's exam marks out of 100..ipynb"
```
