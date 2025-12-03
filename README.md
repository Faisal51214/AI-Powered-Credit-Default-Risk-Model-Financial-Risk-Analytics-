# AI-Powered-Credit-Default-Risk-Model-Financial-Risk-Analytics-
AI-powered model for predicting customer credit default risk using synthetic financial data. Includes full ML pipeline, data generation, preprocessing, model training, evaluation, and visualizations for fintech risk analytics.
# Overview
The notebook generates a synthetic dataset of 20,000 customers with multiple financial features such as:
	•	income
	•	credit score
	•	loan amount
	•	utilization rate
	•	payment history
	•	debt-to-income ratio
	•	savings balance
	•	interest rate
	•	past late payments
	•	age, spending behaviour, etc.

The target variable is:
default (1 = customer defaults, 0 = customer pays)

The dataset shows a default rate of:
22.23%
This means about 1 in 5 customers default — consistent with real-world risk patterns.
# Goals of the Project
	•	Build a realistic synthetic financial dataset
	•	Train two machine learning models (Logistic Regression, Random Forest)
	•	Compare performance of both models
	•	Understand feature importance in predicting default
	•	Visualize patterns related to financial risk
	•	Demonstrate fintech-focused applied AI work
# Machine Learning Models Used

Logistic Regression
	•	Interpretable
	•	Baseline probability model
	•	Performs well on simple patterns

Random Forest Classifier
	•	Handles non-linear financial relationships
	•	Usually provides stronger predictive power
	•	Highlights key risk factors with feature importance

Both models trained successfully on:
	•	16,000 training rows
	•	4,000 testing rows
	•	14 financial features
# Key Results
Deafault Rate 22.23%
Model Outputs

The notebook includes:
	•	Model training
	•	Predictions
	•	Probability outputs
	•	Performance comparisons

Visualizations (8 total)
	•	Distribution plots
	•	Correlation heatmap
	•	ROC curves
	•	Confusion matrices
	•	Feature importance charts
	•	Default vs non-default behaviour patterns

These explain how financial behaviours influence credit risk.
# Interpretation of Results

The model shows:
	•	Customers with low credit score, high utilization, poor payment history, and high debt-to-income ratio are more likely to default.
	•	Random Forest identifies these variables as the strongest predictors.
	•	The model successfully separates risky customers from safe ones.

This aligns with how real financial institutions assess creditworthiness.
