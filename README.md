
# Traffic Demand Prediction

## Overview

Developed a machine learning model to predict traffic demand using road infrastructure, weather conditions, location information, and temporal features. The project focuses on feature engineering and model optimization using CatBoost Regressor.

## Dataset Features

* Geohash location identifiers
* Road type information
* Number of lanes
* Large vehicle indicators
* Weather conditions
* Temperature measurements
* Timestamp-based traffic information

## Feature Engineering

* Hour and minute extraction from timestamps
* Minute-of-day representation
* Cyclic time encoding using `time_sin` and `time_cos`
* Rush hour identification
* Geohash frequency encoding
* Missing value handling for weather, road type, and temperature features

## Model

* CatBoost Regressor
* 5-Fold Cross Validation
* Feature importance analysis for model interpretation

## Performance

* Mean Cross-Validation R² Score: **95%**
* Best Leaderboard Score: **90.797**

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* CatBoost

## Key Learnings

* Cyclic time encoding significantly improved predictive performance.
* Location and road-related features contributed most to traffic demand prediction.
* Feature importance analysis helped identify impactful and redundant features.
* Simpler feature sets generalized better than several complex engineered features.

## Future Improvements

* Advanced geospatial feature engineering
* Hyperparameter optimization
* Ensemble-based approaches
* Time-series aware validation strategies
