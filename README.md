# 📈 Customer Churn Prediction

## 🎯 Objective
To build a machine learning model that predicts customer churn for a telecom company, allowing for proactive retention efforts.

## 💾 Dataset
This project uses the *Telco Customer Churn* dataset from Kaggle:
[https://www.kaggle.com/datasets/blastchar/telco-customer-churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## 📊 Project Workflow
1.  *Clean & Explore:* Loaded the data, handled missing TotalCharges, and performed EDA.
2.  *Preprocess:* Scaled numeric features (StandardScaler) and encoded categorical features (OneHotEncoder) using a Pipeline.
3.  *Model:* Trained and compared *Logistic Regression* and a *Random Forest Classifier*.
4.  *Evaluate:* Assessed models using *ROC-AUC* and *F1-Score* due to class imbalance.

## 💡 Key Findings
The *Random Forest* model performed best. The top predictors for churn are:
* *Contract:* Month-to-month contracts
* *Tenure:* Shorter-term customers
* *Tech Support:* Customers without tech support

## 🚀 How to Run

1.  *Clone the repository:*
    bash
    git clone [your-repository-url]
    cd [your-project-directory]
    

2.  *Install dependencies:*
    (Ensure you have Python 3)
    bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    

3.  *Run the notebook:*
    bash
    jupyter notebook
    
    Then, open the .ipynb file and run the cells.
