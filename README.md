# 🏡 Boston Housing Price Prediction (Regression Project)

## 📌 Project Overview
This project aims to develop a machine learning regression model to predict housing prices in Boston based on various socio-economic and environmental factors. The analysis focuses on understanding key drivers of house prices and building an accurate predictive model to support data-driven decision making.

---

## 🎯 Business Problem
Real estate companies often need accurate house price estimation to support pricing strategies, investment decisions, and market analysis. Manual estimations can be subjective and inconsistent.

This project helps solve this problem by building a data-driven regression model capable of predicting housing prices based on multiple influencing factors.

---

## 📊 Dataset Description
The dataset used in this project is the **Boston Housing Dataset**, which contains information collected by the U.S. Census Service.

### Key Characteristics:
- **Total Records:** 506 observations
- **Total Features:** 14 variables
- **Target Variable:** MEDV (Median House Value)

### Feature Examples:
- CRIM → Crime rate
- RM → Average number of rooms
- LSTAT → % lower status population
- PTRATIO → Pupil-teacher ratio
- DIS → Distance to employment centers

---

## 🔍 Data Understanding & Cleaning
Steps performed:
- Checked missing values → No missing data found
- Verified data types and structure
- Identified outliers using visualization
- Ensured dataset consistency before modeling

---

## 📈 Exploratory Data Analysis (EDA)

Key insights discovered:

### 1️⃣ Strong Positive Correlation
- Average number of rooms (RM) has a strong positive correlation with house price.

### 2️⃣ Strong Negative Correlation
- Lower status population percentage (LSTAT) significantly reduces house value.

### 3️⃣ Socioeconomic Influence
- Crime rate and accessibility to highways also influence pricing patterns.

---

## 🤖 Machine Learning Process

### Model Used:
- Linear Regression

### Workflow:
1. Data splitting (Train-Test)
2. Feature selection
3. Model training
4. Performance evaluation

---

## 📊 Model Evaluation

### Metrics Used:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### Results:
- Model shows strong predictive performance
- Captures major price influencing factors effectively

---

## 💡 Key Insights

- Number of rooms is the most influential feature.
- Areas with higher poverty levels tend to have significantly lower property values.
- Accessibility to infrastructure impacts housing prices.

---

## 📌 Business Recommendations

Based on the analysis:

1. Real estate agencies should prioritize property features like room capacity when pricing.
2. Investment decisions should consider socio-economic conditions.
3. Urban planning improvements can significantly impact property value.

---

## 🛠️ Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure
