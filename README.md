# Cybersecurity Incident Classification using Machine Learning

This project presents an end-to-end machine learning solution for classifying cybersecurity incidents into **False Positive**, **Benign Positive**, and **True Positive** categories. The objective is to assist Security Operations Centers (SOC) in automatically prioritizing security alerts, reducing false positives, and improving incident response efficiency.

The project begins with **Exploratory Data Analysis (EDA)** to understand the dataset, identify missing values, analyze feature distributions, detect class imbalance, and examine relationships between features and the target variable. Data preprocessing includes semantic handling of missing values and an additional **model-based imputation** approach using **Iterative Imputer** with **ExtraTreesRegressor** to estimate missing values more accurately.

To enhance model performance, several **feature engineering** techniques are applied, including time-based features, frequency-based features, and security-specific attributes. High-cardinality categorical features are encoded using **CatBoost Encoder**, while class imbalance is addressed through **SMOTE**. Rather than applying SMOTE by default, the project validates whether oversampling improves the **Macro F1 Score** and selects the better-performing dataset for further training.

Multiple machine learning algorithms, including **Logistic Regression, Decision Tree, Random Forest, XGBoost, LightGBM, CatBoost,** and **Neural Network**, are trained and compared using **Accuracy**, **Macro F1 Score**, and **Weighted F1 Score**. The best-performing model is further optimized using **RandomizedSearchCV** with **Stratified K-Fold Cross Validation**.

Finally, the project includes comprehensive **error analysis** through confusion matrices, misclassification summaries, and per-class error rates, providing insights into model performance and prediction errors. This project demonstrates a complete machine learning workflow, from data preprocessing and feature engineering to model optimization and evaluation, making it a practical solution for cybersecurity incident classification.
