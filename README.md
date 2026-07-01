# Earthquake Tsunami Prediction using Machine Learning

This project applies **Machine Learning** techniques to predict the occurrence of **tsunamis** based on earthquake characteristics. It combines **feature engineering**, **exploratory data analysis (EDA)**, and a **Multilayer Perceptron (MLP) Neural Network** to build and evaluate a binary classification model.

## Project Objectives

* Analyze seismic data through exploratory data analysis.
* Engineer meaningful features to better represent earthquake risk.
* Train a neural network to predict whether an earthquake may generate a tsunami.
* Evaluate the model using stratified cross-validation.

## Technologies

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn

## Feature Engineering

Several new features were created to improve the predictive performance of the model:

* **Magnitude Category** – Categorizes earthquakes based on magnitude.
* **Depth Category** – Classifies earthquakes as shallow, intermediate, or deep.
* **Risk Score** – A custom risk index combining magnitude, depth, significance (SIG), and Modified Mercalli Intensity (MMI).
* **Risk Level** – Categorizes the calculated risk score into five levels.
* **Season** – Extracted from the event month.
* **Is Recent** – Indicates whether the earthquake occurred in or after 2020.

## Exploratory Data Analysis (EDA)

The project includes multiple visualizations to better understand the dataset, such as:

* Earthquake magnitude distribution
* Earthquake depth distribution
* Tsunami occurrence distribution
* Average magnitude trend over time
* Annual earthquake frequency
* Earthquake risk level distribution
* Geographic distribution of earthquakes
* Magnitude vs. depth relationship
* Monthly earthquake occurrence

All visualizations are automatically saved as high-resolution figures.

## Machine Learning Model

A Scikit-learn pipeline was implemented containing:

* **StandardScaler** for feature normalization.
* **MLPClassifier** (Multilayer Perceptron Neural Network) for binary classification.

Model configuration:

* Hidden layer: **17 neurons**
* Maximum iterations: **5000**
* Random state: **42**

## Model Evaluation

The model was evaluated using **10-fold Stratified Cross-Validation**, providing a robust estimate of its generalization performance.

Evaluation metrics include:

* Maximum Accuracy
* Minimum Accuracy
* Mean Accuracy
* Standard Deviation

## Future Improvements

* Compare performance with other algorithms such as Random Forest, XGBoost, Support Vector Machines, and Logistic Regression.
* Perform hyperparameter optimization using Grid Search or Random Search.
* Address class imbalance with techniques such as SMOTE.
* Apply feature selection methods.
* Evaluate additional metrics including Precision, Recall, F1-Score, and ROC-AUC.
* Deploy the trained model using Flask or FastAPI.

## Author

This project was developed as a Machine Learning case study focused on earthquake analysis and tsunami prediction, demonstrating feature engineering, exploratory data analysis, neural network modeling, and model evaluation using best practices in data science.
