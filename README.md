# Traffic Demand Prediction Hackathon – Solution Description

## Overview

This solution predicts traffic demand using a CatBoost regression model trained on the provided traffic dataset. The objective was to estimate demand levels based on spatial, temporal, environmental, and road-related features.

## Data Preparation

The following preprocessing steps were performed:

1. Extracted temporal information:

   * Hour
   * Minute

2. Created cyclical time features:

   * hour_sin
   * hour_cos

   These features help represent the cyclic nature of time.

3. Handled categorical variables directly using CatBoost:

   * geohash
   * RoadType
   * LargeVehicles
   * Landmarks
   * Weather

## Feature Engineering

Final features used:

* geohash
* day
* RoadType
* NumberofLanes
* LargeVehicles
* Landmarks
* Temperature
* Weather
* hour
* minute
* hour_sin
* hour_cos

### Time Encoding

To preserve the cyclical nature of hours:

hour_sin = sin(2π × hour / 24)

hour_cos = cos(2π × hour / 24)

These transformations help the model understand that 23:00 and 00:00 are temporally close.

## Model

Model Used:

* CatBoostRegressor

Hyperparameters:

* iterations = 1000
* depth = 8
* learning_rate = 0.05
* loss_function = RMSE
* random_seed = 42

CatBoost was selected because it handles categorical variables effectively without requiring extensive preprocessing.

## Tools and Libraries

Python Libraries:

* pandas
* numpy
* catboost
* scikit-learn

Development Environment:

* Jupyter Notebook
* Python 3.x

## Files Included

* train_model.py : Model training and prediction script
* submission.csv : Final prediction file
* requirements.txt : Python dependencies

## Final Approach Summary

The final model combines spatial information (geohash), road characteristics, weather conditions, and cyclical time features within a CatBoost regression framework. Multiple alternative feature engineering approaches were explored; however, the selected model provided the best leaderboard performance and was therefore chosen as the final solution.
# Gridlock-flipkart-hackathon
