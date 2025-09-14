# 🏦 Bank Churn Prediction – Neural Networks Project  

## 📌 Overview  
Customer churn is a critical challenge for service-based industries like banking. This project builds a **neural network classifier** to predict whether a customer will leave the bank within the next six months. The solution emphasizes **recall** to proactively identify at-risk customers and minimize revenue loss.  

---

## 🎯 Objectives  
- Predict if a customer will churn within the next 6 months  
- Identify the key features driving churn  
- Build and evaluate multiple neural network architectures  
- Provide actionable recommendations for customer retention  

---

## 📂 Dataset  
⚠️ *Dataset not included due to university policy*  
- Notebook is designed to run with a CSV dataset (`bank_churn_data.csv`)  
- A dummy dataset with the same schema can be used for demo purposes  

---

## 🛠️ Tech Stack / Libraries  
- **Python**  
- **NumPy / Pandas** – data processing & analysis  
- **Matplotlib / Seaborn** – data visualization  
- **Scikit-learn** – preprocessing, evaluation metrics  
- **TensorFlow / Keras** – neural network models  
- **Imbalanced-learn (SMOTE)** – class imbalance handling  

---

## 📊 Key Steps  
1. **Exploratory Data Analysis (EDA):** Profiled distributions, identified class imbalance, and studied churn drivers  
2. **Data Preprocessing:** Handled missing values, encoded categorical variables, scaled numerical features  
3. **Model Development:** Built multiple NN architectures with dropout, regularization, and optimizer tuning  
4. **Model Selection:** Identified **NN L1 Regularized (Model 20)** as the best performer with high recall  
5. **Evaluation:** Metrics included Accuracy, Precision, Recall, F1-score, ROC-AUC, and Confusion Matrix  
6. **Business Insights:** Provided retention strategies based on feature importance and churn drivers  
