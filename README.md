# CodeAlpha_CreditScoringModel
# Credit Scoring Model

## Project Overview
This project predicts whether a customer is likely to default on a loan using machine learning. It analyzes financial information such as income, age, and loan amount to classify customers into default and non-default categories.

## Objective
To build a credit scoring model that helps financial institutions assess customer creditworthiness using historical financial data.

## Features
- Data preprocessing
- Missing value handling
- Label encoding for categorical data
- Train-test data splitting
- Random Forest Classifier for prediction
- Performance evaluation using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - ROC-AUC Score
  - Confusion Matrix

## Dataset
The dataset contains the following attributes:
- Client ID
- Income
- Age
- Loan Amount
- Default (Target Variable)

Target Variable:
- 0 = No Default
- 1 = Default

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab / Jupyter Notebook

## Machine Learning Algorithm
- Random Forest Classifier

## Project Workflow
1. Import required libraries.
2. Load the dataset.
3. Clean and preprocess the data.
4. Encode categorical variables (if any).
5. Split the dataset into training and testing sets.
6. Train the Random Forest model.
7. Predict customer creditworthiness.
8. Evaluate model performance using multiple metrics.

## Evaluation Metrics
- Accuracy Score
- Precision Score
- Recall Score
- F1-Score
- ROC-AUC Score
- Confusion Matrix

## How to Run
1. Clone or download the repository.
2. Install the required libraries.
3. Place the dataset (`credit_data.csv`) in the project directory.
4. Run the Python notebook or script.
5. View the evaluation metrics and predictions.

## Future Improvements
- Hyperparameter tuning
- Feature engineering
- Cross-validation
- Compare multiple machine learning algorithms
- Deploy the model using Flask or Streamlit

## Conclusion
This project demonstrates how machine learning can be applied to credit risk assessment. The Random Forest model predicts loan default based on customer financial information, helping support more informed lending decisions.
