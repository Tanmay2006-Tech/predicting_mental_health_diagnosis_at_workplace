<p align="center">
  <h1 align="center">🧠 Predicting Mental Health Diagnosis at Workplace</h1>
  <p align="center">
    Machine Learning project for predicting workplace mental health diagnosis using XGBoost, Random Forest, and other ML models.
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn" />
  <img src="https://img.shields.io/badge/XGBoost-Boosting-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Accuracy-96.8%25-success?style=for-the-badge" />
</p>

---

# 📸 Project Preview

## 📊 Model Performance
![Model Performance](Model_Performance.png)

---

## 📈 Confusion Matrix & ROC Curve
![Confusion Matrix and ROC](Confusion_Matrix_and_ROC.png)

---

# 🚀 Live Highlights

- ✅ 96.8% Accuracy using XGBoost
- ✅ 10,000 Employee Records
- ✅ End-to-End ML Pipeline
- ✅ Feature Engineering + EDA
- ✅ ROC Curve & Feature Importance
- ✅ Google Colab Ready Notebook

---

# 📌 Project Overview

Mental health issues in workplaces are becoming increasingly important across industries worldwide.

This project builds a complete Machine Learning pipeline to predict whether an employee has a mental health diagnosis based on workplace-related factors such as:

- Stress levels
- Burnout risk
- Work-life balance
- Employer support
- Productivity
- Sleep habits
- Overtime hours
- EAP availability
- Workplace stigma

The project compares multiple ML classification models and achieves approximately **96.8% accuracy** using **XGBoost**.

---

# 🎯 Objective

The goal of this project is to:

- Analyze workplace mental health data
- Identify important contributing factors
- Train and compare multiple ML models
- Predict mental health diagnosis accurately
- Visualize insights using EDA and feature importance analysis

---

# 📂 Dataset Information

## Dataset Use

**https://www.kaggle.com/datasets/hamnamunir/mental-health-in-the-workplace-2020-2024**

## Dataset Features

- 10,000 employee records
- 34 workplace-related features
- Employees from multiple countries and industries

## 🎯 Target Variable

| Column | Description |
|---|---|
| `has_diagnosis` | Whether the employee has a mental health diagnosis (Yes / No) |

---

# ⚠️ Why `intention_to_leave` Was NOT Used

Initially, the project attempted to predict:

```python
intention_to_leave
```

However:

- The target had 5 weakly separated classes
- Models achieved only ~25% accuracy
- The column showed almost no predictive signal

This often happens in synthetic datasets where the target is generated independently of the features.

Therefore, the project switched to:

```python
has_diagnosis
```

which contains meaningful real-world patterns and strong predictive signals.

---

# 🛠️ Tech Stack

## Languages & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

# 📑 Project Workflow

## 1️⃣ Data Exploration

- Loaded and inspected dataset
- Checked dataset shape and column types
- Analyzed missing values
- Generated statistical summaries

---

## 2️⃣ Exploratory Data Analysis (EDA)

Performed multiple visual analyses including:

- Target distribution
- Stress level vs diagnosis
- Burnout analysis
- Employer support comparison
- Correlation heatmaps
- Productivity & absenteeism trends

---

## 3️⃣ Data Preprocessing

### Removed Leaky Features

```python
record_id
year
mental_health_condition
treatment_type
intention_to_leave
```

### Handling Missing Values

| Data Type | Strategy |
|---|---|
| Numeric | Median Imputation |
| Categorical | Most Frequent Imputation |

### Feature Engineering

- OneHotEncoding for categorical features
- StandardScaler for numeric features

---

## 4️⃣ Model Training

The following models were trained and compared:

| Model |
|---|
| Logistic Regression |
| Decision Tree |
| Random Forest |
| Gradient Boosting |
| XGBoost |

---

# 📊 Model Performance

| Model | Test Accuracy | ROC-AUC |
|---|---|---|
| ⚡ XGBoost | **96.8%** | **0.995** |
| 📈 Gradient Boosting | 96.6% | 0.994 |
| 📐 Logistic Regression | 96.5% | 0.995 |
| 🌲 Random Forest | 95.6% | 0.990 |
| 🌳 Decision Tree | 94.8% | 0.972 |

---

# 🏆 Best Performing Model

## ⚡ XGBoost

### Performance

```text
Accuracy  : 96.8%
ROC-AUC   : 0.995
```

### Why It Performed Best

- Handles non-linear relationships effectively
- Strong boosting capability
- Works well with mixed feature types
- Robust against overfitting

---

# 🔍 Key Insights

The most influential features were:

| Feature | Importance |
|---|---|
| Absenteeism Days Per Year | Highest |
| Stress Level (Very Severe) | Very High |
| Productivity Score | High |
| Weekly Overtime Hours | High |
| Burnout Risk Score | High |

## 📌 Observations

- Employees with higher stress are more likely to have diagnoses
- Burnout strongly correlates with diagnosis probability
- Higher absenteeism is a major signal
- Employer support impacts mental health outcomes
- Productivity decreases with increasing burnout

---

# 📈 Visualizations Included

The notebook contains:

- Boxplots
- Heatmaps
- Bar charts
- ROC Curves
- Confusion Matrix
- Feature Importance Graphs

---

# 📁 Project Structure

```bash
predicting_mental_health_diagnosis_at_workplace/
│
├── mental_health_colab_ready.ipynb
├── mental_health_workplace.csv
├── Model_Performance.png
├── Confusion_Matrix_and_ROC.png
├── README.md
└── assets/
```

---

# 🚀 How to Run

## 1️⃣ Clone Repository

```bash
git clone https://github.com/Tanmay2006-Tech/predicting_mental_health_diagnosis_at_workplace.git
```

---

## 2️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

---

## 3️⃣ Run Jupyter Notebook

```bash
jupyter notebook
```

or open directly in **Google Colab**.

---

# 📥 Dataset Setup (Google Colab)

1. Upload:

```text
mental_health_workplace.csv
```

2. Run all notebook cells sequentially.

---

# 💡 Future Improvements

- Hyperparameter tuning with Optuna
- SHAP explainability
- Deep Learning models
- Streamlit deployment
- Real-time prediction API
- Industry-wise prediction analysis

---

# 📚 Learning Outcomes

This project demonstrates:

- End-to-end ML workflow
- Feature preprocessing pipelines
- Model comparison techniques
- Cross-validation
- Performance evaluation
- Explainable AI concepts

---

# 👨‍💻 Author

## Tanmay Tripathi

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository  
🍴 Fork the project  
📢 Share it with others

---

# 📜 License

This project is licensed under the MIT License.
