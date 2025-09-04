Decision Tree — Classification & Regression 🌳

This project applies Decision Tree algorithms to two tasks on two different datasets:

Classification: predict whether a mushroom is edible or poisonous

Regression: predict car prices from vehicle attributes

The goal is to demonstrate how Decision Trees behave across both classification and regression problems.

📂 Dataset

1) Mushroom Classification

File: mushrooms.csv

Features: all categorical attributes (e.g., cap-shape, cap-color, odor, gill-size, …)

Target: class (binary: edible vs. poisonous)

Preprocessing: categorical encoding (LabelEncoder / OneHot), train/test split

2) Car Price Regression

File: Car_Price_Prediction.csv

Features: vehicle characteristics (e.g., name/brand, year/age, mileage, engine, etc.)

Target: continuous price

Preprocessing: missing-value checks, encoding for categorical columns, train/test split

🔎 Workflow

EDA

head(), info(), describe()

Distribution and count plots for key features

Correlation / relationship checks

Preprocessing

Encode categorical features

Train/test split (train_test_split)

Modeling

DecisionTreeClassifier (Mushrooms)

Hyperparameters: criterion (gini / entropy / log_loss), max_depth, min_samples_split, min_samples_leaf, max_features

DecisionTreeRegressor (Car Prices)

Hyperparameters: criterion="squared_error", max_depth, min_samples_split, min_samples_leaf

Evaluation

Classification: Accuracy, Confusion Matrix, Classification Report (precision / recall / f1)

Regression: MAE, MSE, R² Score

📊 Results (Summary)

Mushroom (Classifier):
Achieved high accuracy, largely because features like odor are strongly discriminative.

Car Price (Regressor):
Produced reasonable price predictions, with performance depending on feature quality (year, mileage, engine).
Hyperparameters (max_depth, min_samples_leaf) help control overfitting.

The notebooks print all metrics and generate visualizations for interpretability.

🛠️ Tech Stack

Python, NumPy, Pandas

Matplotlib, Seaborn

scikit-learn (DecisionTreeClassifier, DecisionTreeRegressor, metrics)

📂 Files

DecisionTreeClassifierHW.ipynb → Mushroom classification

DecisionTreeRegressor.ipynb → Car price regression
