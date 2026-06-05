# Traffic Demand Prediction Hackathon – Solution Description

## Overview

This solution predicts traffic demand using a CatBoost Regression model trained on historical traffic, road, weather, and spatial data. The objective was to accurately estimate traffic demand by capturing temporal patterns, geographical characteristics, road infrastructure, and environmental conditions.

The final approach combines extensive feature engineering with CatBoost's native handling of categorical variables to model complex interactions within the traffic network.

---

## Data Preparation

The following preprocessing steps were performed before model training:

### Temporal Feature Extraction

Time information was extracted and transformed into multiple representations:

* Day
* Hour
* Minute

### Cyclical Time Encoding

To preserve the cyclical nature of time, sine and cosine transformations were applied:

* hour_sin
* hour_cos
* minute_sin
* minute_cos

These features help the model understand that values near the beginning and end of a cycle are closely related (e.g., 23:00 and 00:00).

### Peak Hour Indicator

A binary peak-hour feature was created to distinguish high-traffic periods from normal traffic periods.

---

## Feature Engineering

Several domain-specific features were engineered to improve predictive performance.

### Geographical Hierarchy Features

The geohash location identifier was decomposed into multiple hierarchical levels:

* geo2
* geo3
* geo4
* geo5
* geo6

These features allow the model to learn both coarse and fine-grained spatial patterns.

### Spatial–Temporal Interaction Features

To capture location-specific traffic behavior over time, interaction features were created:

* geo_hour
* geo_day
* weather_hour

These features help identify recurring demand patterns associated with specific locations, days, and weather conditions.

### Spatial Context Features

Additional location-based interaction features were generated:

* geo_weather
* geo_road
* geo_landmark

These features allow the model to learn how traffic demand varies across different road types, landmarks, and weather conditions within specific geographical regions.

### Traffic Intensity Feature

A composite feature was created to represent traffic carrying capacity:

* lanes_vehicle

This feature combines road lane information with heavy vehicle presence to capture road utilization patterns.

### Target Encoding Features

Out-of-fold target encoding was applied to reduce noise while preventing target leakage:

* geo_mean_oof
* hour_mean_oof
* road_mean_oof

These features provide historical demand information for key categorical variables.

---

## Final Feature Set

The final model was trained using the following features:

### Spatial Features

* geohash
* geo2
* geo3
* geo4
* geo5
* geo6

### Interaction Features

* geo_hour
* geo_day
* weather_hour
* geo_weather
* geo_road
* geo_landmark

### Road and Infrastructure Features

* RoadType
* NumberofLanes
* LargeVehicles
* Landmarks

### Environmental Features

* Temperature
* Weather

### Temporal Features

* day
* hour
* minute
* hour_sin
* hour_cos
* minute_sin
* minute_cos
* is_peak

### Statistical Features

* lanes_vehicle
* geo_mean_oof
* hour_mean_oof
* road_mean_oof

---

## Model

### Algorithm

CatBoostRegressor

CatBoost was selected because it:

* Handles categorical variables natively
* Captures complex non-linear relationships
* Requires minimal preprocessing
* Performs well on mixed numerical and categorical datasets

### Hyperparameters

* iterations = 5000
* learning_rate = 0.02
* depth = 10
* loss_function = RMSE
* eval_metric = RMSE
* random_seed = 42

---

## Training Strategy

The model was trained on the complete training dataset using the engineered feature set and CatBoost's native categorical feature handling.

Categorical features included:

* geohash
* geo2
* geo3
* geo4
* geo5
* geo6
* geo_hour
* geo_day
* weather_hour
* RoadType
* LargeVehicles
* Landmarks
* Weather
* geo_weather
* geo_road
* geo_landmark

---

## Tools and Libraries

### Programming Language

* Python 3.x

### Libraries

* pandas
* numpy
* catboost
* scikit-learn

### Development Environment

* Jupyter Notebook


## Final Approach Summary

The final solution combines spatial hierarchy modeling, temporal encoding, target encoding, and interaction-based feature engineering within a CatBoost regression framework. Multiple feature combinations and model configurations were explored throughout the competition, with the final model selected based on its leaderboard performance and generalization capability.

By leveraging geographical structure, traffic characteristics, environmental factors, and temporal patterns simultaneously, the model effectively captures the complex dynamics influencing traffic demand and delivers strong predictive performance for the Gridlock – Flipkart Traffic Demand Prediction Hackathon.
