# Heart Disease Prediction

## Objective

The objective of this project is to build a machine learning model that predicts whether a patient is at risk based on heart failure clinical records.

The target variable used in this project is `DEATH_EVENT`, where:

- `0` means the patient survived
- `1` means the patient experienced a death event

## Dataset

The dataset used is a heart failure clinical records dataset.

It contains patient health-related features such as:

- Age
- Anaemia
- Creatinine phosphokinase
- Diabetes
- Ejection fraction
- High blood pressure
- Platelets
- Serum creatinine
- Serum sodium
- Sex
- Smoking
- Follow-up time
- Death event

## Models Applied

Two classification models were trained:

- Logistic Regression
- Decision Tree Classifier

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset using Pandas
- Checked dataset shape, column types, and summary statistics
- Checked for missing values
- Removed missing values if present
- Split the dataset into training and testing sets
- Applied feature scaling for Logistic Regression

## Exploratory Data Analysis

EDA was performed using visualizations such as:

- Target variable count plot
- Correlation heatmap
- Age distribution by death event
- Ejection fraction vs death event
- Serum creatinine vs death event

## Model Evaluation

The models were evaluated using:

- Accuracy score
- Classification report
- Confusion matrix
- ROC curve
- ROC-AUC score

## Key Findings

The models were able to identify patterns related to patient risk based on medical features.

Important features affecting prediction included:

- Follow-up time
- Serum creatinine
- Ejection fraction
- Age
- Serum sodium

The Decision Tree model provided feature importance values, while Logistic Regression helped understand the effect of each feature through coefficients.

## Important Note

The `time` column represents the follow-up period of the patient. This feature can strongly influence prediction results, so it should be discussed carefully when explaining the model.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

