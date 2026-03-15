# Titanic Survival Prediction

A machine learning project where I built a model to predict which passengers survived the Titanic disaster. This is a classic Kaggle competition dataset that I used to practice data cleaning, exploratory analysis, and classification modeling.

## What it does

The model takes passenger data like age, sex, ticket class, and fare and predicts whether they survived. I used a random forest classifier and got 81% accuracy on cross-validation.

## What I found

- Women survived at nearly 4x the rate of men (74% vs 19%)
- 1st class passengers survived at more than double the rate of 3rd class (63% vs 24%)
- Fare, sex, and age were the three most important predictors, roughly equal in weight
- Class mattered less than expected once fare was accounted for, since the two are heavily correlated

## How to run it

You'll need Python and Jupyter installed. Then:

```
pip install jupyter notebook pandas numpy scikit-learn matplotlib seaborn
```

Open the notebook:
```
jupyter notebook titanic_survival.ipynb
```

Run all cells from top to bottom.

## File structure

```
titanic-ml/
├── titanic_survival.ipynb    main notebook with all code and analysis
├── train.csv                 training data (891 passengers)
├── test.csv                  test data (418 passengers)
├── submission.csv            final predictions
├── exploration.png           survival by gender, class, and age charts
└── feature_importance.png    which features the model weighted most
```

## Tech used

- Python
- pandas (data cleaning)
- scikit-learn (random forest model)
- matplotlib + seaborn (visualizations)
- Jupyter Notebook

## What I learned

How to handle missing data, encode categorical variables, engineer new features like family size, and evaluate a model using cross-validation. Also learned that more features don't always mean better accuracy. the three strongest predictors did most of the work.
