Breast Cancer Classification — Model Comparison & Tuning
A comparative analysis of classical machine learning classifiers on the Wisconsin Breast Cancer dataset, evaluating Decision Tree and Random Forest models with hyperparameter tuning and ROC analysis.
Objective
Compare classical ML classifiers on a binary classification task (benign vs. malignant tumors) and analyze how hyperparameters affect performance. Models are evaluated using 5-fold cross-validation with accuracy and sensitivity (recall) as key metrics.
Dataset
The project uses the Wisconsin Breast Cancer dataset containing 699 samples with 9 numeric features derived from cell nuclei measurements. The target variable is binary: benign (class 2, mapped to 0) or malignant (class 4, mapped to 1), with a class distribution of 458 benign and 241 malignant samples.
Preprocessing steps include filling 16 missing values in feature column 6 with the mode and converting the target labels to binary (0/1).
Models & Results
5-Fold Cross-Validation Performance
| Model | Mean Accuracy | Mean Sensitivity |
|-------|--------------|-----------------|
| Decision Tree | 93.1% | 92.3% |
| Random Forest | 96.6% | 96.2% |
Random Forest outperforms Decision Tree on both metrics by roughly 3–4 percentage points.
Hyperparameter Sensitivity Analysis
n_estimators (number of trees): Accuracy improves as tree count increases from 1 to 50–100, plateauing around 96.6%. Using more than 100 estimators provides no additional benefit.
max_features (features per split): Performance is relatively stable across values 1–9, with a slight peak at 1–3 features and marginal decline at higher values.
ROC Analysis
A Logistic Regression model is also fitted to generate an ROC curve, achieving an AUC score of 0.993, indicating excellent discrimination between benign and malignant tumors.
Visualizations
The notebook includes plots for Random Forest accuracy vs. n_estimators, accuracy vs. max_features, and a Logistic Regression ROC curve.
Dependencies
Python 3.x
scikit-learn
pandas
numpy
matplotlib
Usage
Open the notebook and run all cells sequentially. The breast cancer CSV file must be available at the path specified in the data loading cell, or update the path to match your local setup.
