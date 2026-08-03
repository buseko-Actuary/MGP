# Music Genre Predictor

A step-by-step teaching notebook: predicting a listener's preferred music genre from age and gender with a **Decision Tree Classifier**, with every line explained.

## What this covers

- Importing and inspecting the dataset, separating input features from the target variable
- Building and training a Decision Tree Classifier
- Splitting data into training and test sets and evaluating accuracy
- Using the trained model to make predictions on new input

## A caveat that matters more than the result

The notebook reports **100% accuracy**. That number means nothing, and the notebook now says so explicitly rather than leaving it to look impressive.

The dataset has **18 rows**. A 20% test split leaves **4 rows**. Scoring 4 out of 4 cannot distinguish a good model from a lucky split from a model that simply memorised the training data.

Re-running across 10 different random splits makes the point:

| | Accuracy |
|---|---|
| Best split | 1.00 |
| Worst split | 0.50 |
| Mean | 0.85 |

The same model on the same data ranges from perfect to coin-flip depending on which four rows happen to land in the test set. The data is also perfectly separable by construction, with age and gender mapping to genre in clean blocks and no noise, so a tree can partition it exactly. Real data never looks like this.

## Why it's here

This is a foundational exercise, kept for the mechanics rather than the result. The workflow it demonstrates, load → separate → train → split → evaluate → predict, is correct and worth having written out line by line.

For modelling on data that actually pushes back, see [Insurance](https://github.com/buseko-Actuary/Insurance), [HDP](https://github.com/buseko-Actuary/HDP), and [Confusion-Matrix](https://github.com/buseko-Actuary/Confusion-Matrix).

## Stack

Python · pandas · scikit-learn (DecisionTreeClassifier, train_test_split, accuracy_score)

## Files

- `Music_genre_predictor.ipynb`
- `music.csv` — committed so the notebook reproduces
