# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project is part of my **Data Analyst Internship - Task 5**, where I perform **Exploratory Data Analysis (EDA)** on the Titanic dataset.  
The aim is to extract insights, identify patterns, and summarize findings using visual and statistical exploration.

---

## 🛠 Tools & Libraries Used
- **Python** (Pandas, NumPy)
- **Matplotlib** & **Seaborn** (for visualizations)
- **Jupyter Notebook**

---

## 📂 Dataset
- **Source:** [Kaggle - Titanic Dataset](https://www.kaggle.com/c/titanic/data?select=train.csv)
- **Description:** The dataset contains details of passengers on the Titanic, including demographic information, ticket details, and survival status.

---

## 📊 Steps Performed
1. **Data Loading & Overview**
   - Used `.info()`, `.describe()`, `.value_counts()` to understand the dataset.
2. **Data Cleaning**
   - Handled missing values in `Age` and `Embarked`.
   - Dropped irrelevant columns such as `Cabin` (due to excessive missing values).
3. **Univariate Analysis**
   - Histograms & countplots for Age, Gender, Fare, Embarked.
4. **Bivariate Analysis**
   - Survival rate by Gender, Class, Age, and Embarkation port.
5. **Multivariate Analysis**
   - Correlation heatmap & pairplot for numerical relationships.
6. **Insights & Summary**
   - Key findings documented after each visual.
   - Final summary compiled into PDF.

---

## 📈 Key Insights
- **Gender Impact:** Females had a much higher survival rate than males.
- **Passenger Class:** First-class passengers had the highest survival chances.
- **Fare Influence:** Higher ticket fares were positively correlated with survival.
- **Age Factor:** Younger children and middle-aged passengers showed better survival rates.
- **Embarkation:** Passengers from Cherbourg had higher survival probabilities.

---

## 📜 Files in this Repository
- `EDA_Codes.ipynb` → Jupyter Notebook with full analysis.
- `Titanic_EDA_Summary.pdf` → Final summary of findings.
- `train.csv` → Titanic dataset (from Kaggle).
- `README.md` → This documentation.
  
---
**Author**: **Abhi Singh Yadav**
**Date-** 11-08-2025
