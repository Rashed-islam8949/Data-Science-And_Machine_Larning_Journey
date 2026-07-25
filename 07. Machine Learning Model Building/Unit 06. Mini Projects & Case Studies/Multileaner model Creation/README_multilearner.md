# 🧠 Multi-Learner Model Creation

This project demonstrates the creation of a **Multi-Learner (Ensemble) Machine Learning Model** — where multiple algorithms are combined to improve prediction accuracy.

## 📌 Problem Statement
Instead of relying on a single model, this project uses **multiple learning algorithms** together to get better, more robust predictions.

## 🤖 Models / Learners Used

| Model | Type | Purpose |
|---|---|---|
| Linear Regression | Regression | Baseline predictor |
| Decision Tree | Tree-based | Captures non-linear patterns |
| Random Forest | Ensemble | Multiple decision trees combined |
| Gradient Boosting | Boosting | Learns from previous errors |

## ⚙️ Concept: What is a Multi-Learner Model?

A **Multi-Learner** (also called Ensemble Learning) is a technique where:
- **Multiple models** are trained on the same data
- Their predictions are **combined** (by voting or averaging)
- The final result is usually **more accurate** than any single model

```
Data → Model 1 → Prediction 1 ─┐
Data → Model 2 → Prediction 2 ─┼─→ Final Combined Prediction
Data → Model 3 → Prediction 3 ─┘
```

## 📊 Evaluation Metrics Used

| Metric | Description |
|---|---|
| **MAE** | Mean Absolute Error — average prediction error |
| **MSE** | Mean Squared Error — penalizes large errors |
| **R² Score** | How well the model explains variance in data |

## 📈 Why Multi-Learner?
- ✅ Reduces overfitting
- ✅ More stable predictions
- ✅ Combines the strengths of different algorithms
- ✅ Better accuracy on unseen data

## 🛠️ Libraries Used
```
pandas
numpy
scikit-learn
matplotlib
```

## 🚀 How to Run
```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook "Multileaner model Creation.ipynb"
```
