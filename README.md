# Employee Attrition Prediction using Machine Learning

## 📌 Project Overview

This project predicts employee attrition using Machine Learning techniques. It analyzes employee data, performs preprocessing and exploratory data analysis, builds multiple classification models, and identifies the key factors influencing employee attrition.

---

## 🎯 Objective

The objective of this project is to predict whether an employee is likely to leave the company and identify the major factors contributing to employee attrition. The project helps HR departments make data-driven decisions to improve employee retention.

---

## 📂 Dataset

- **Dataset:** IBM HR Analytics Employee Attrition Dataset
- **Records:** 1,470
- **Features:** 35
- **Target Variable:** Attrition

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Exploratory Data Analysis

The following visualizations were created:

- Employee Attrition by Department
- Employee Attrition by Job Role
- Monthly Income vs Employee Attrition
- Work-Life Balance vs Employee Attrition
- Years at Company vs Employee Attrition
- Confusion Matrix
- Top 10 Important Features

---

## 🤖 Machine Learning Models

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

---

## 📈 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 75.51% |
| Random Forest | 83.33% |
| Gradient Boosting | **85.03%** |

### Best Model

**Gradient Boosting Classifier**

Accuracy: **85.03%**

---

## 🔍 Top Important Features

- Monthly Income
- Age
- OverTime
- Total Working Years
- Number of Companies Worked
- Stock Option Level
- Daily Rate
- Years With Current Manager
- Environment Satisfaction
- Job Involvement

---

## 💡 Business Recommendations

- Improve employee compensation.
- Reduce excessive overtime.
- Enhance work-life balance.
- Increase employee engagement.
- Strengthen onboarding and mentoring.
- Conduct regular employee satisfaction surveys.

---

## 📁 Project Structure

```
Employee_Attrition_Prediction/
│
├── Employee_Attrition_Prediction_BVamshi.ipynb
├── Summary.pdf
├── README.md
├── chart1_department_attrition.png
├── chart2_jobrole_attrition.png
├── chart3_income_attrition.png
├── chart4_worklife_balance.png
├── chart5_years_company.png
├── chart6_confusion_matrix.png
└── chart7_feature_importance.png
```

---

## ✅ Conclusion

This project successfully developed and compared three machine learning models for employee attrition prediction. Gradient Boosting achieved the best overall performance with an accuracy of **85.03%**. The analysis identified Monthly Income, Age, and OverTime as the most important factors influencing employee attrition.

Machine learning can effectively assist HR teams in identifying employees at risk of leaving and support better workforce retention strategies.
