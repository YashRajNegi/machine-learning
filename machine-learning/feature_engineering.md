## Feature Engineering

Until now, we have learned how to collect, understand and analyze data.
 Now we'll learn how to prepare that data for Machine Learning models.

Feature engineering is the process of transforming 
raw data into useful features that help ML models learn better.

## Feature scaling
Scaling is particularly useful for distance-based and gradient-based algorithms.

Other transformations include handling outliers, logarithmic transformations and binning.

## What is feature scaling?
Feature scaling brings numerical features onto comparable scales.


Age ranges from 20 to 40, whereas salary ranges from 20,000 to 100,000.

For algorithms that depend on distance, salary could dominate age simply because its numerical values are much larger.


## Types of feature scaling

# Standardization
    Mean = 0
    Standard deviation = 1

# Normalization
    Often scales to 0–1
    MinMaxScaler

Normalization (MinMaxScaler)
- Problem: Features have different numerical scales.
- Solution: Transform features into a common range, usually 0–1.
- Purpose: Improve distance calculations and model optimization.
- Limitation: Sensitive to outliers.
- Rule: Fit only on training data and transform both training and testing data.

