# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts house prices using the **Kaggle House Prices** dataset. The project follows a complete machine learning workflow including data preprocessing, exploratory data analysis (EDA), model training, model evaluation, and comparison of multiple regression algorithms.

Three regression models were implemented and compared:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

The models were evaluated using **Root Mean Squared Error (RMSE)** and **5-Fold Cross Validation**, with **Gradient Boosting** achieving the best overall performance.

---

## 📂 Dataset

**Dataset:** House Prices – Advanced Regression Techniques (Kaggle)

The dataset contains residential house information such as:

- Lot Area
- Overall Quality
- Year Built
- Ground Living Area
- Garage Capacity
- Basement Area
- Sale Price (Target Variable)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure

```
house-price-prediction/
│
├── data/
│   └── train.csv
│
├── notebook/
│   └── house_price_prediction.ipynb
│
├── images/
│   ├── model_comparison.png
│   ├── feature_importance.png
│   └── residual_plot.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Model Performance

| Model | Test RMSE | 5-Fold CV RMSE |
|-------------------------|-----------:|---------------:|
| **Gradient Boosting** | **27,483.10** | **26,552.75** |
| Random Forest | 28,352.11 | 30,066.71 |
| Linear Regression | 31,932.44 | 36,377.89 |

Gradient Boosting achieved the lowest prediction error and was selected as the best-performing model.

---

## 📈 Results

### Model Comparison

![Model Comparison](images/model_comparison.png)

---

### Feature Importance

![Feature Importance](images/feature_importance.png)

---

### Residual Plot

![Residual Plot](images/residual_plot.png)

---

## 📝 Conclusion

This project demonstrates the complete machine learning workflow for a regression problem. After performing exploratory data analysis, data preprocessing, feature encoding, and model evaluation, **Gradient Boosting** achieved the best predictive performance among the three models based on both Test RMSE and 5-Fold Cross Validation.

The project highlights the importance of comparing multiple regression models and using cross-validation to evaluate their performance before selecting the best model.

---

## 💡 Reflection

This project helped me understand the complete machine learning workflow for a regression problem, including data preprocessing, feature encoding, model training, model evaluation using RMSE and 5-Fold Cross Validation, and comparing multiple regression models to identify the best-performing model.