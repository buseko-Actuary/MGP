# Music Genre Predictor

A machine learning model that predicts a listener's preferred music genre from basic demographic input (age and gender), built with a **Decision Tree Classifier**.

## What this covers

- Importing and inspecting the dataset, separating input features from the target variable
- Building and training a Decision Tree Classifier
- Splitting data into training/test sets (with a fixed `random_state` for reproducible results) and evaluating accuracy
- Using the trained model to make predictions on new input

## Why it's here

This is a foundational classification exercise — the kind of clean, end-to-end supervised learning workflow (load → clean → split → train → evaluate → predict) that underpins the more complex modeling in the [Insurance](https://github.com/buseko-Actuary/Insurance) and [HDP](https://github.com/buseko-Actuary/HDP) projects in this profile.

## Stack

Python · pandas · scikit-learn (DecisionTreeClassifier, train_test_split, accuracy_score)

## File

`Music_genre_predictor.ipynb`
