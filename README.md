# 🎓 Student Exam Score Classification using Perceptron Learning Algorithm

## 📌 Project Overview

This project implements the **Perceptron Learning Algorithm**, one of the fundamental Machine Learning and Neural Network algorithms, to classify student performance based on study-related features.

The goal is to predict whether a student will score:

- **Class 0:** Exam Score < 35
- **Class 1:** Exam Score ≥ 35

using features such as study hours, sleep hours, attendance percentage, and previous academic scores.

---

## 🎯 Objective

To build a binary classification model that predicts whether a student will score below 35 or 35 and above using the Perceptron Learning Algorithm.

---

## 📂 Dataset Information

The dataset contains **200 student records** with the following attributes:

| Feature | Description |
|----------|------------|
| student_id | Unique Student ID |
| hours_studied | Number of study hours |
| sleep_hours | Average sleep duration |
| attendance_percent | Attendance percentage |
| previous_scores | Previous academic score |
| exam_score | Final exam score |

### Target Variable

A binary target variable is created:

```python
df['target'] = (df['exam_score'] >= 35).astype(int)
```

| Class | Meaning |
|---------|----------|
| 0 | Score Below 35 |
| 1 | Score 35 and Above |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## ⚙️ Project Workflow

### 1. Data Loading
- Loaded the student exam score dataset.
- Explored dataset structure and feature information.

### 2. Target Creation
Converted continuous exam scores into binary classes.

```python
df['target'] = (df['exam_score'] >= 35).astype(int)
```

### 3. Feature Selection

Selected the following input features:

- hours_studied
- sleep_hours
- attendance_percent
- previous_scores

### 4. Data Standardization

Applied StandardScaler to normalize feature values.

```python
from sklearn.preprocessing import StandardScaler
```

### 5. Train-Test Split

```text
Training Data : 75%
Testing Data  : 25%
```

Training Samples: 150

Testing Samples: 50

### 6. Model Training

Implemented the Perceptron Classifier:

```python
from sklearn.linear_model import Perceptron
```

### 7. Model Evaluation

Evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### 8. New Student Prediction

Predicted student performance using the trained Perceptron model.

---

## 📊 Dataset Distribution

| Class | Students |
|---------|-----------|
| Below 35 | 109 |
| 35 and Above | 91 |

The dataset is reasonably balanced for binary classification.

---

## 📈 Model Performance

### Classification Report

| Metric | Value |
|----------|----------|
| Accuracy | 94% |
| Precision | 94% |
| Recall | 94% |
| F1 Score | 94% |

### Confusion Matrix

```text
[[21  2]
 [ 1 26]]
```

### Interpretation

- 21 students correctly classified as Below 35
- 26 students correctly classified as 35 and Above
- Only 3 students were misclassified

---

## 🔍 Learned Feature Importance

| Feature | Weight |
|----------|----------|
| hours_studied | 0.6515 |
| previous_scores | 0.1741 |
| attendance_percent | 0.0751 |
| sleep_hours | 0.0521 |

### Feature Influence Order

```text
hours_studied
      ↓
previous_scores
      ↓
attendance_percent
      ↓
sleep_hours
```

### Observation

Study hours have the strongest influence on student performance prediction.

---

## 🧠 Perceptron Learning Rule

The Perceptron updates weights only when a prediction is incorrect.

### Weight Update

w = w + ηex

### Bias Update

b = b + ηe

Where:

- e = y - ŷ
- η = Learning Rate

---

## 🚀 Sample Prediction

### Input

```text
Hours Studied      = 8
Sleep Hours        = 7
Attendance         = 85%
Previous Score     = 72
```

### Output

```text
Predicted: Score ≥ 35
```

---

## 📁 Project Structure

```text
Student-Exam-Perceptron/
│
├── student_exam_scores.csv
├── perceptron_student_exam.ipynb
├── README.md
├── screenshots/
│   ├── dataset.png
│   ├── class_distribution.png
│   ├── feature_importance.png
│   ├── confusion_matrix.png
│
└── report.pdf
```

---

## 🔮 Future Improvements

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Gradient Boosting
- Artificial Neural Networks

---

## 📌 Conclusion

This project successfully demonstrates the implementation of the **Perceptron Learning Algorithm** for student performance classification.

Using four study-related features:

- Hours Studied
- Sleep Hours
- Attendance Percentage
- Previous Scores

the model achieved **94% accuracy** in classifying students into:

- Score Below 35
- Score 35 and Above

The results show that **Hours Studied** is the most influential factor affecting student performance.

---

⭐ If you found this project useful, don't forget to give it a Star on GitHub! ⭐
