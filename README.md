# 🚀 XylofyAI - Employee Attrition Prediction using Machine Learning

## 📌 Project Overview

Employee attrition is a major challenge for organizations as it leads to increased recruitment costs, reduced productivity, and loss of experienced employees. This project develops a Machine Learning model to predict whether an employee is likely to leave the company based on various personal and professional factors.

The project includes data preprocessing, exploratory data analysis (EDA), machine learning model development, model evaluation, feature importance analysis, and HR recommendations to support data-driven employee retention strategies.

---

# 🎯 Objective

The objective of this project is to predict employee attrition using Machine Learning and identify the key factors influencing employee turnover. The insights generated can help HR departments take proactive measures to improve employee retention and organizational performance.

---

# 📂 Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition Dataset

- Total Records: **1,470**
- Total Features: **35**
- Target Variable: **Attrition**

---

# 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 📋 Project Workflow

## ✅ Data Loading & Exploration

- Loaded the dataset
- Displayed first 10 rows
- Checked dataset dimensions
- Identified numerical and categorical columns
- Calculated employee attrition rate

---

## ✅ Data Preprocessing

- Checked missing values
- Removed unnecessary columns
- Converted Attrition (Yes/No → 1/0)
- Applied One-Hot Encoding
- Standardized numerical features using StandardScaler

---

## ✅ Exploratory Data Analysis (EDA)

### Employee Attrition by Department

![Department Attrition](chart1_department_attrition.png)

Research & Development and Sales departments show higher employee attrition compared to other departments.

---

### Employee Attrition by Job Role

![Job Role Attrition](chart2_jobrole_attrition.png)

Sales Executives and Laboratory Technicians have comparatively higher employee turnover.

---

### Monthly Income vs Employee Attrition

![Monthly Income](chart3_income_attrition.png)

Employees with lower monthly income are more likely to leave the organization.

---

### Work-Life Balance vs Employee Attrition

![Work-Life Balance](chart4_worklife_balance.png)

Employees reporting poor work-life balance show higher attrition.

---

### Years at Company vs Employee Attrition

![Years at Company](chart5_years_company.png)

Employees in their early years at the company are more likely to leave.

---

# 🤖 Machine Learning Models

The following machine learning algorithms were implemented:

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

---

# 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------|---------:|----------:|--------:|---------:|---------:|
| Logistic Regression | 75.51% | 35.63% | **65.96%** | 46.27% | **71.64%** |
| Random Forest | 83.33% | 37.50% | 6.38% | 10.91% | 52.18% |
| **Gradient Boosting** | **85.03%** | **58.82%** | 21.28% | 31.25% | 59.22% |

---

# 📈 Confusion Matrix

![Confusion Matrix](chart6_confusion_matrix.png)

The confusion matrix illustrates the prediction performance of the Gradient Boosting model and shows the number of correctly and incorrectly classified employees.

---

# ⭐ Top 10 Important Features

![Feature Importance](chart7_feature_importance.png)

The most influential factors affecting employee attrition are:

1. Monthly Income
2. Age
3. OverTime
4. Total Working Years
5. Number of Companies Worked
6. Stock Option Level
7. Daily Rate
8. Years With Current Manager
9. Environment Satisfaction
10. Job Involvement

---

# 💼 Business Insights

- Research & Development and Sales departments experience higher employee attrition.
- Sales Executives and Laboratory Technicians show higher employee turnover.
- Employees with lower monthly income are more likely to leave.
- Poor work-life balance contributes significantly to employee attrition.
- Employees in their early years at the company have a higher likelihood of leaving.

---

# 💡 HR Recommendations

- Improve employee compensation policies.
- Reduce excessive overtime.
- Promote better work-life balance.
- Increase employee engagement through career development programs.
- Conduct regular employee satisfaction surveys.
- Strengthen onboarding and mentoring initiatives.

---

# 🏆 Best Performing Model

**Gradient Boosting Classifier**

- Accuracy: **85.03%**
- Precision: **58.82%**

Gradient Boosting achieved the highest overall prediction accuracy and was selected as the best-performing model.

---

# 📁 Project Structure

```
XylofyAI-Employee-Attrition-Prediction
│
├── README.md
├── Employee_Attrition_Prediction_BVamshi.ipynb
├── Summary.pdf
├── chart1_department_attrition.png
├── chart2_jobrole_attrition.png
├── chart3_income_attrition.png
├── chart4_worklife_balance.png
├── chart5_years_company.png
├── chart6_confusion_matrix.png
└── chart7_feature_importance.png
```

---

# 🎯 Conclusion

This project successfully developed and evaluated multiple machine learning models to predict employee attrition using the IBM HR Analytics dataset. Among the three models, **Gradient Boosting** achieved the highest overall accuracy (**85.03%**) and was selected as the best-performing model.

Feature importance analysis revealed that **Monthly Income, Age, OverTime, Total Working Years, and Number of Companies Worked** are the primary factors influencing employee attrition.

The insights generated from this project can help HR departments proactively identify employees who are at risk of leaving and implement effective retention strategies. This project demonstrates the practical application of Machine Learning in solving real-world Human Resource challenges.

---

## 👨‍💻 Author

**B VAMSHI**

Machine Learning | Data Science | Python | HR Analytics
