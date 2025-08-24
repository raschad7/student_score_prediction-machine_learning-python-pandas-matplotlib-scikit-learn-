# 🎓 Student Score Prediction

## 📌 Project Overview
This project predicts students' exam scores based on study-related and socio-economic factors using regression models.  
The dataset comes from Kaggle: **Student Performance Factors**.  

We explore, preprocess, train, and evaluate models, starting from a simple baseline up to polynomial regression and regularization.

---

## 🛠 Tools & Libraries
- Python  
- Pandas  
- Matplotlib  
- Scikit-learn  

---

## 📂 Workflow

### 1. Data Acquisition
- Downloaded dataset via `kagglehub`.  
- Split into **train (80%)** and **test (20%)** sets.  

### 2. Data Cleaning & Exploration
- Checked dataset info, missing values, and distributions.  
- Missing values (~1%) handled via imputation:  
  - Teacher_Quality, Parental_Education_Level, Distance_from_Home → most frequent category.  
- **EDA findings:**  
  - Attendance (0.58) and Hours_Studied (0.44) moderately correlated with Exam Score.  
  - Students living **near** school scored slightly higher.  
  - Parental Education: postgraduate parents → slightly higher scores.  
  - Teacher Quality: little difference.

### 3. Feature Engineering
- **Numeric features** → imputed with median.  
- **Ordinal features** → encoded with `OrdinalEncoder`:  
  - Teacher Quality: Low < Medium < High  
  - Distance from Home: Near < Moderate < Far  
  - Motivation Level: Low < Medium < High  
- **Nominal features** → encoded with `OneHotEncoder`.  
- Combined with `ColumnTransformer` preprocessing pipeline.

### 4. Baseline Model
- Baseline = always predict mean exam score.  
- Result:  
  - MAE ≈ 12  
  - R² = 0  

### 5. Linear Regression
- Full preprocessing + Linear Regression pipeline.  
- **Test performance:**  
  - MAE = **0.77**  
  - RMSE = **3.69**  
  - R² = **0.739**  

### 6. Diagnostics
- Predicted vs Actual → close to diagonal (good fit).  
- Residuals → mostly centered near 0; a few outliers (top scorers under-predicted).  
- Residual histogram → bell-shaped with slight right tail.  

### 7. Bonus Experiments
- **Polynomial Regression (degree=2)** → no improvement (linear trend already strong).  
- **Ridge & Lasso** → same results as Linear Regression → confirms no overfitting or high collinearity.

---

## 📊 Key Insights
- **Attendance** and **Hours Studied** are the strongest predictors.  
- Distance from school and parental education add some influence.  
- Teacher quality did not strongly impact exam scores in this dataset.  
- Outliers: model underestimates students who score >90 (likely due to unobserved factors).  

---

## ✅ Conclusion
- A simple **Linear Regression model with preprocessing** explains ~74% of score variance with very low error.  
- Polynomial features & regularization did not add benefit.  
- This highlights that **simple interpretable models** can perform very well with clean data.  

---

## 🚀 Next Steps
- Try **tree-based models** (Random Forest, XGBoost) to capture more non-linear effects.  
- Feature selection experiments (drop weak features like Sleep_Hours, Physical_Activity).  
- Deploy the trained model via Flask / FastAPI for live predictions.  

---
