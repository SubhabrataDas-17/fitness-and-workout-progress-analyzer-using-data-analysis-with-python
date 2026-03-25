# 🧠 Fitness Data Analysis & Machine Learning System

## 📌 Overview
This project applies data analysis and machine learning techniques to fitness datasets to extract insights and build predictive models for:

- 🔥 Calorie burn prediction  
- 🧬 BMI-based health classification  
- 🏋️ Workout plan prediction  

It demonstrates end-to-end implementation of a data science pipeline, from preprocessing to model evaluation.

---

## ⚙️ Tech Stack
- Languages: Python  
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  

### Concepts Used:
- Data Cleaning & Preprocessing  
- Exploratory Data Analysis (EDA)  
- Regression & Classification  
- Feature Engineering  

---

## 📊 Key Features

### 🔹 Data Preprocessing
- Handled missing values using median  
- Encoded categorical variables using Label Encoding  
- Cleaned and structured datasets  

---

### 🔹 Exploratory Data Analysis
- Visualized relationships:
  - Duration vs Calories Burned  
  - Heart Rate vs Calories  
- Used heatmaps and boxplots  

---

### 🔹 Calorie Prediction (Regression)
Models used:
- Linear Regression  
- Random Forest Regression  

Performance:
- R² ≈ 0.98 (Linear Regression)  
- Session duration identified as most important feature  

---

### 🔹 Health Classification (BMI-Based)
- Model: Decision Tree Classifier  
- Categories:
  - Underweight  
  - Normal Weight  
  - Overweight  
  - Obese  

---

### 🔹 Workout Plan Prediction
Models used:
- Logistic Regression  
- K-Nearest Neighbors  
- Random Forest  

Compared models using accuracy metrics.

---

## 📈 Key Insights
- Workout duration strongly affects calorie burn  
- Heart rate and intensity are key factors  
- Regression models performed better than classification  

---

## 🚀 How to Run

> This project is implemented using Jupyter Notebook.

```bash
# Clone the repository
git clone https://github.com/subhabratadas-17/fitness-and-workout-progress-analyzer-using-data-analysis-with-python.git

# Navigate to project folder
cd fitness-and-workout-progress-analyzer-using-data-analysis-with-python

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook main.ipynb
