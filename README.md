Project Overview:
This project aims to predict the presence of heart disease using a machine learning approach. A Decision Tree Classifier is implemented to analyze patient medical data and classify whether a person is likely to have heart disease.
Heart disease is one of the leading causes of death worldwide, and early prediction can help in better diagnosis and treatment. This project demonstrates how data-driven techniques can support healthcare decision-making.

Objective:
- To build a machine learning model for heart disease prediction  
- To perform Exploratory Data Analysis (EDA)  
- To preprocess and clean the dataset  
- To apply Decision Tree Classification  
- To evaluate model performance using standard metrics  

Dataset Description:
The dataset contains medical information of patients, including:
- Age  
- Sex  
- Chest Pain Type (cp)  
- Resting Blood Pressure (trestbps)  
- Cholesterol (chol)  
- Fasting Blood Sugar (fbs)  
- Resting ECG (restecg)  
- Maximum Heart Rate (thalach)  
- Exercise Induced Angina (exang)  
- Oldpeak  
- Slope  
- Thal  
- Target Variable (num) → 0 (No Disease), 1 (Disease)

Technologies Used:
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn

Project Workflow:
1. Data Preprocessing
- Loaded dataset  
- Checked for missing values  
- Encoded categorical variables  
- Prepared data for model training  
2. Exploratory Data Analysis (EDA)
- Analyzed data distributions  
- Visualized relationships using plots  
- Identified important features  
3. Model Building
- Split dataset into training and testing sets (80-20)  
- Implemented Decision Tree Classifier  
4. Hyperparameter Tuning
- Tuned parameters like:
  - max_depth  
  - min_samples_split  
  - criterion  
5. Model Evaluation
- Evaluated using:
  - Accuracy  
  - Precision  
  - Recall  
  - F1-Score  
  - ROC-AUC
Results:
The model successfully predicts heart disease based on input features.

Accuracy: 49.45%

Conclusion:
The Decision Tree model provides a simple and interpretable method for predicting heart disease. With proper tuning and feature selection, it can be useful for real-world healthcare applications.
