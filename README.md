Decision Tree — Classification & Regression 🌳

This project applies Decision Tree algorithms to two tasks on two different datasets:

Classification: predict whether a mushroom is edible or poisonous.

Regression: predict car prices from vehicle attributes.

The goal is to show how a single model family (Decision Trees) behaves across classification and regression problems with clear, reproducible steps.

Dataset

1) Mushroom Classification

File: mushrooms.csv

Features: all categorical attributes (e.g., cap-shape, cap-color, odor, gill-size, …)

Target: class (binary: edible vs. poisonous)

Preprocessing: encode categorical features (LabelEncoding / One-Hot as needed), train/test split

2) Car Price Regression

File: Car_Price_Prediction.csv

Features: vehicle characteristics (e.g., name/brand, year/age, mileage, engine, etc.)

Target: continuous price

Preprocessing: missing-value checks, basic cleaning/encoding for categorical columns, train/test split

Workflow

EDA

head(), info(), describe()

Distribution and count plots for key features

Correlation/relationship checks (where applicable)

Preprocessing

Categorical encoding (Mushrooms + Car Price)

Train/test split (train_test_split)

Optional feature selection based on information gain or correlation

Modeling

DecisionTreeClassifier (Mushrooms)

Typical hyperparameters: criterion (gini / entropy / log_loss), max_depth, min_samples_split, min_samples_leaf, max_features

DecisionTreeRegressor (Car Price)

Typical hyperparameters: criterion="squared_error", max_depth, min_samples_split, min_samples_leaf

Evaluation

Classification

Accuracy

Confusion Matrix

Classification Report (precision / recall / f1)

Regression

MAE (Mean Absolute Error)

MSE (Mean Squared Error)

R² score

Results (Summary)

Mushroom (Classifier):
Decision Trees achieve high accuracy because certain categorical features (e.g., odor) are highly informative for separating edible vs. poisonous classes.

Car Price (Regressor):
Produces reasonable price predictions given proper encoding and relevant features (e.g., year/age, mileage). Depth and regularization hyperparameters (max_depth, min_samples_leaf) help control overfitting.

The notebooks print metrics (accuracy / confusion matrix / classification report for classification; MAE / MSE / R² for regression) and display visualizations for interpretability.

Tech Stack

Python, NumPy, Pandas

Matplotlib, Seaborn (visualization)

scikit-learn (DecisionTreeClassifier, DecisionTreeRegressor, metrics)

Files

DecisionTreeClassifierHW.ipynb — Mushroom classification

DecisionTreeRegressor.ipynb — Car price regression
