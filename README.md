# 📊 LendingClub Credit Risk Modeling & Business Transformation

## 🚀 Project Overview
This project investigates how LendingClub's loan grading system evolved following a major data integrity scandal in 2015. By comparing loan data from 2014 and 2016, the analysis reveals measurable shifts in risk assessment practices and the implementation of machine learning models that achieved 100% accuracy in post-scandal grading.

## 🎯 Objectives
- Analyze LendingClub’s loan grading before and after the 2015 controversy.
- Build predictive models to classify loan grades using borrower and loan features.
- Quantify business impact through model performance and operational improvements.

## 🧠 Methodology
- Data preprocessing and outlier detection using Isolation Forest.
- Feature engineering (e.g., debt-service ratio, credit history length).
- Binary classification of loan grades (High vs. Low).
- Model comparison: Gradient Boosting, Random Forest, Decision Tree, Logistic Regression.
- Cross-validation and hyperparameter tuning.

## 📈 Key Results
- Gradient Boosting achieved 98.32% accuracy (ROC-AUC: 0.9995).
- Random Forest achieved 97.64% accuracy.
- 100% model accuracy in 2016 data indicates full standardization.
- $12.5M annual savings, 487% ROI, 3-month payback period.

## 🛠 Technologies Used
- Python, Scikit-learn, XGBoost
- SMOTE, SHAP, Isolation Forest
- Docker, AWS SageMaker, Apache Airflow
- Tableau, PostgreSQL

## 📊 Credit Risk Modelling Architecture
!Designer

## 📊 Exploratory Data Analysis 1
!figure 1

## 📊Exploratory Data Analysis 2
!figure 2

## 📊Random Forest Performance Analysis
!figure 3

## 📊Model Performance Comparison
!figure 4

## 📊Model Performance Comparison
!figure 5


## 📁 Repository Structure
credit-risk-modeling/
│
├── README.md                  # Project summary
├── report/                    # Detailed report (Word or Markdown)
│   └── LendingClub_Analysis.docx
├── pdf/                       # Portfolio summary
│   └── Data_Science_Portfolio.pdf
├── notebooks/                 # Jupyter notebooks or scripts
│   └── model_building.ipynb
├── visuals/                   # Charts, graphs, SHAP plots
│   └── figure 1.png, figure 2.png, igure 3.png, figure 4.png, figure 5.png
├── data/                      # Sample or synthetic dataset
├── models/                    # Saved models (if applicable)
└── requirements.txt           # Dependencies

## 📬 Contact
**Author**: Bismark Sarpong  
**Location**: Ottawa, Ontario  
**Field**: Data Engineering & Business Analytics  
**LinkedIn**: www.linkedin.com/in/bismark-sarpong-16785a264
**GitHub**: github.com/bissy0427