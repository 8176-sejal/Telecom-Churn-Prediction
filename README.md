# 📊 Telecom Customer Churn Prediction

## 📌 Project Overview
This project focuses on predicting customer churn in the telecom industry using machine learning techniques. The goal is to identify high-risk customers in advance so that the business can take proactive retention actions and reduce revenue loss.

---

## 🎯 Business Objective
- Identify customers who are likely to churn  
- Maximize detection of high-risk customers (Recall-focused approach)  
- Support business teams in designing targeted retention strategies  

---

## 📂 Dataset Description
The dataset contains customer-level information including:
- Demographics (age, gender, location)
- Telecom partner details
- Usage patterns (calls made, SMS sent, data used)
- Financial attributes (estimated salary)
- Target variable: **Churn (0 = No, 1 = Yes)**  

---

## ⚙️ Approach & Methodology

### 1. Exploratory Data Analysis (EDA)
- Analyzed distribution of numerical and categorical features  
- Compared churn vs non-churn behavior  
- Identified weak feature separation

### 2. Data Preprocessing
- Handled missing values and inconsistencies  
- Encoded categorical variables  
- Performed train-test split  

### 3. Handling Class Imbalance
- Applied **SMOTE (Synthetic Minority Oversampling Technique)**     

### 4. Model Building
Implemented multiple ML models:
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  
- XGBoost  
- Artificial Neural Network (ANN)  

### 5. Evaluation Metrics
Due to business requirements, the focus was on:
- **Recall** → Identify maximum churn customers  
- **F1 Score** → Balance between precision and recall  
- **ROC-AUC** → Model discrimination ability  

---

## 📈 Model Performance Summary

| Model                  | Test Recall (After Tuning) | F1 Score |
|------------------------|---------------------------|----------|
| Decision Tree          | 97.7%                     | 33.1%    |
| Random Forest          | 99.3%                     | 33.2%    |
| XGBoost                | 80.4%                     | 32.1%    |
| ANN                    | 88.5%                     | 32.7%    |

---

## 🔧 Key Techniques Used
- SMOTE for handling class imbalance  
- Threshold tuning (0.5 → 0.2) to improve Recall  
- Cross-validation for model stability  
- Hyperparameter tuning for optimization  

---

## 📊 Key Insights
- Class imbalance significantly impacted model performance  
- Threshold tuning improved Recall up to ~99%  
- Features showed weak separation between churn and non-churn  
- High Recall led to increased false positives (lower precision)  
- ROC-AUC (~0.50) indicates limited feature predictive power  

---

## ⚠️ Challenges
- Imbalanced dataset  
- Overfitting in tree-based models  
- Trade-off between Recall and Precision  
- Limited feature importance  

---

## 💡 Business Recommendations
- Collect richer behavioral data (complaints, service quality, customer interactions)  
- Implement risk-based customer segmentation  
- Use model predictions as an early warning system  
- Provide personalized retention offers  
- Improve customer experience and support systems  

---

## 🚀 Conclusion
The project successfully demonstrates that machine learning models can effectively identify churn customers, achieving up to ~99% Recall after tuning. However, business impact depends not only on model performance but also on data quality, feature engineering, and strategic decision-making.

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- XGBoost  
- Imbalanced-learn (SMOTE)  

---

## 📁 Project Structure
├── data/                     
├── notebooks/                     
├── models/                      
├── README.md                 

---

## 👩‍💻 Author
**Sejal Kumari**  
Aspiring Data Analyst / Data Scientist  

---

## ⭐ If you found this project useful, feel free to give it a star!
