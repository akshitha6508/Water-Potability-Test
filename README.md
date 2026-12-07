# Water-Quality-Prediction-and-Analysis
Machine Learning project for water quality prediction and analysis using Python.
# Water Quality Prediction and Analysis

## 1. Project Overview
This project uses Machine Learning algorithms to predict whether water is potable (safe for drinking) or non-potable based on its physical and chemical properties.

## 2. Problem Statement
Determining water quality through manual testing can be time-consuming and requires laboratory facilities. This project uses machine learning to analyse water quality parameters and predict water potability.

## 3. Dataset Description
- Dataset: Water Potability Dataset
- Total records: 3,276
- Input features: 9
- Target column: Potability
- 0 – Non-potable water
- 1 – Potable water
- Duplicate rows: 0

### Missing Values
- pH: 491
- Sulfate: 781
- Trihalomethanes: 162

Missing values were handled using median imputation.

## 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 5. Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest

Class-balanced versions of these models were also trained using class weights.

## 6. Model Evaluation

### Original Models

| Model | Accuracy |
|---|---:|
| Logistic Regression | 60.98% |
| Decision Tree | 59.60% |
| Random Forest | 66.31% |

### Class-Balanced Models

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 52.44% | 41.46% | 53.13% | 46.58% |
| Decision Tree | 59.45% | 47.97% | 46.09% | 47.01% |
| Random Forest | 66.62% | 66.67% | 28.91% | 40.33% |

## 7. Project Files
- Water_Quality_Prediction.ipynb – Project notebook
- water_potability.csv – Dataset
- logistic_regression.pkl – Trained model
- decision_tree.pkl – Trained model
- random_forest.pkl – Trained model
- balanced_logistic_regression.pkl – Balanced model
- balanced_decision_tree.pkl – Balanced model
- balanced_random_forest.pkl – Balanced model

## 8. Future Scope
- Collect more water quality data.
- Improve model performance.
- Integrate real-time water quality sensors.
- Develop a web-based prediction application.
- Validate predictions using laboratory testing.

## 9. Conclusion
The project demonstrates how machine learning algorithms can be used to predict water potability. Among the original models, Random Forest achieved the highest accuracy of 66.31%.

## 10. Disclaimer
This project is developed for educational purposes. Machine learning predictions are not a substitute for certified laboratory water quality testing.
