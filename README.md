# 🚢 Titanic Survival Prediction: Machine Learning Pipeline

### 🤖 Project Overview
This project applies **Supervised Machine Learning** to predict passenger survival on the Titanic. It demonstrates a production-ready workflow using **Scikit-Learn Pipelines** to handle data preprocessing, imputation, and model training efficiently.

### 🔧 Tech Stack
* **Python 3.10+**
* **Scikit-Learn:** `Pipeline`, `ColumnTransformer`, `RandomForestClassifier`
* **Pandas & NumPy:** Data manipulation
* **Seaborn & Matplotlib:** EDA

### 📊 Methodology
1.  **EDA:** Analyzed survival rates by Class, Sex, and Age.
2.  **Preprocessing:** Imputed missing values and applied OneHotEncoding.
3.  **Model:** Random Forest Classifier (~82% Accuracy).

### 🚀 How to Run
1.  Clone the repo:
    ```bash
    git clone [https://github.com/mohmedtarig/Titanic-Project.git](https://github.com/mohmedtarig/Titanic-Project.git)
    ```
2.  Install requirements:
    ```bash
    pip install pandas numpy scikit-learn seaborn matplotlib
    ```
3.  Run the notebook:
    ```bash
    jupyter notebook predicting-titanic-survivors.ipynb
    ```