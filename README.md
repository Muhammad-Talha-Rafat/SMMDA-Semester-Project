
---

## 🔍 1. Introduction
This project aims to identify which housing characteristics have the strongest influence on property prices and construct an interpretable regression model grounded in statistical reasoning.

**Techniques used:**
- Exploratory Data Analysis (EDA)
- Hypothesis Testing (t-tests)
- One-way ANOVA
- Multiple Linear Regression (OLS)
- Diagnostic checks (VIF, QQ-Plot, residual analysis)

---

## ⚙️ 2. Dataset Loading
The Ames Housing CSV is loaded into the notebook. Missing values are handled using:

- **Median imputation** for numerical features  
- **"Missing" label** for categorical features  

---

## 🧹 3. Data Cleaning & Preprocessing

- Dropped id columns  
- Handled missing values  
- Converted variables to appropriate types  
- Selected relevant numeric predictors    

---

## 📊 4. Exploratory Data Analysis (EDA)

### 4.1 SalePrice Distribution  
![Figure Placeholder](figures/saleprice_hist.png)

### 4.2 Correlation Analysis  
![Figure Placeholder](figures/saleprice_hist_log.png)

**Strongest correlations with SalePrice include:**
- OverallQual  
- GrLivArea  
- YearBuilt  

---

## 🧪 5. Hypothesis Testing

### 5.1 t-Tests  
Used to compare SalePrice between two independent groups (e.g., high vs low OverallQual).

### 5.2 One-Way ANOVA  
Tests whether mean SalePrice differs across categorical groups (e.g., Neighborhood).

---

## 📈 6. Regression Modeling (OLS)
A multiple regression model is built using predictors such as:

- GrLivArea  
- OverallQual  
- YearBuilt  

Model outputs include:
- Coefficients  
- p-values  
- R² and Adjusted R²  

---

## 🩺 7. Model Diagnostics

### 7.1 Residuals vs Fitted Plot  
![Figure Placeholder](figures/residuals_vs_fitted.png)

### 7.2 QQ Plot  
![Figure Placeholder](figures/qqplot_resid.png)

### 7.3 VIF (Variance Inflation Factor)  
Evaluates multicollinearity.

---

## 🚀 8. Train/Test Split & Predictions
Model is evaluated using:

- **RMSE** (Root Mean Squared Error)  
- **R²** (Coefficient of Determination)

![Figure Placeholder](figures/predicted_vs_actual.png)

---

## 📤 9. Exporting Figures
All generated plots are manually saved in the `figures/` directory and added to reports/presentations.

---

## 📌 10. Conclusion
**Key findings:**
- OverallQual and GrLivArea are the strongest predictors of SalePrice.
- The regression model is interpretable and performs reasonably well.
- Diagnostic results indicate skewness and mild non-normality, suggesting possible improvements (e.g., log transforms).

---

## 📚 Simulation walkthrough
1. Open the notebook in the `notebooks/` folder  
2. Upload `AmesHousing.csv` into Colab
3. Run all cells  
4. Figures get saved directly into `figures/`

---

