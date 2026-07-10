# 📊 Predictions: Regression for Car Mileage and Diamond Price

## About This Project
Regression is a supervised machine learning technique used to predict
a continuous numerical output from input features. This project applies
three types of regression to two real-world datasets — car fuel efficiency
and diamond pricing — to understand how different features influence a
numerical target.

---

## Problem Statements

### 🚗 Project 1 — Car Mileage (MPG)
Car manufacturers and consumers want to understand what engine and
physical characteristics determine a car's fuel efficiency. Given features
like engine displacement, horsepower, weight, and number of cylinders,
can we accurately predict miles per gallon (MPG)?

### 💎 Project 2 — Diamond Price
Diamond pricing is complex and influenced by multiple physical
characteristics. Given a diamond's carat, cut quality, color grade,
and clarity, can we predict its market price in USD?

---

## Dataset Description

### Car Dataset (Auto MPG)
| Feature | Description |
|---------|-------------|
| cylinders | Number of engine cylinders (4, 6, or 8) |
| displacement | Engine displacement in cubic inches |
| horsepower | Engine power output |
| weight | Vehicle weight in pounds |
| acceleration | Time to accelerate 0–60 mph |
| model_year | Year of manufacture (70–82) |
| mpg | Target — fuel efficiency in miles per gallon |

### Diamond Dataset
| Feature | Description |
|---------|-------------|
| carat | Weight of the diamond (0.2 – 5.0) |
| cut | Quality of the cut (Fair to Ideal) |
| color | Color grade (J = worst to D = best) |
| clarity | Clarity grade (I1 = worst to IF = best) |
| price | Target — price in USD |

---

## Algorithms Used

### 1. Simple Linear Regression
Uses a single feature to predict the target.
Finds the best-fit straight line through the data.

Formula:
  y = (m × x) + b

Where:
  y = predicted MPG
  x = vehicle weight
  m = slope (coefficient)
  b = intercept

Result: Weight alone explains ~68% of the variance in MPG (R² = 0.68)

### 2. Multiple Linear Regression
Uses all available features simultaneously.
Each feature gets its own coefficient representing its contribution.

Formula:
  MPG = w1×cylinders + w2×displacement + w3×horsepower
        + w4×weight + w5×acceleration + w6×model_year + b

Result: Using all features improves R² from 0.68 to 0.82

### 3. Polynomial Regression
Captures non-linear (curved) relationships between features and target.
Adds squared and higher-power terms of the input features.

Formula (degree 2):
  y = w1×x + w2×x² + b

Degrees compared:
  Degree 1 → straight line (same as linear regression)
  Degree 2 → parabola — best balance of fit and simplicity
  Degree 3 → starts to overfit the training data

---

## Model Evaluation Metrics

### R² Score (Coefficient of Determination)
Measures how much of the variance in the target the model explains.
  R² = 1 → perfect prediction
  R² = 0 → model is no better than predicting the mean
  R² < 0 → model is worse than the mean

### MAE (Mean Absolute Error)
Average of absolute differences between actual and predicted values.
Easy to interpret — same unit as the target (MPG or USD).

### RMSE (Root Mean Squared Error)
Square root of the average squared errors.
Penalises large errors more heavily than MAE.
Useful when large prediction mistakes are costly.

---

## Key Findings

Car Mileage:
- Weight has the strongest negative impact on MPG
- 4-cylinder cars average significantly more MPG than 8-cylinder cars
- Newer model years are more fuel efficient
- Multiple regression (all features) gives the best predictions

Diamond Price:
- Carat weight is the dominant price driver
- Cut, color, and clarity all add meaningful value
- Polynomial degree 2 captures the non-linear price-carat relationship
- Model explains ~92% of price variance (R² = 0.92)

---

## Results Summary

| Model | Dataset | R² Score | MAE |
|-------|---------|----------|-----|
| Simple Linear Regression | Car MPG | 0.68 | 3.1 MPG |
| Multiple Linear Regression | Car MPG | 0.82 | 2.1 MPG |
| Polynomial Regression (degree 2) | Car MPG | 0.75 | 2.5 MPG |
| Polynomial Regression (degree 2) | Diamond | 0.92 | $480 |

---

## What I Learned
1. A single feature rarely captures the full picture — multiple features
   almost always improve predictions significantly.
2. Polynomial regression is powerful for curved relationships but adding
   too many degrees causes overfitting.
3. R² alone is not enough — always check MAE and RMSE together.
4. Feature correlation analysis (heatmap) before modelling saves time
   by revealing which features are actually useful.
5. Real-world data like diamond pricing follows non-linear patterns that
   linear models simply cannot capture.

---

## Tech Stack
- Python 3.10
- Pandas — data loading and manipulation
- NumPy — numerical operations
- Matplotlib & Seaborn — visualisations
- Scikit-Learn — LinearRegression, PolynomialFeatures, train_test_split,
  R2_score, MAE, RMSE
- Jupyter Notebook — interactive development

---

## Author
Anantha Reddy
B.Tech — Electrical & Electronics Engineering
Vignan's Lara Institute of Technology and Science
CGPA: 7.67 | Completed: June 25, 2026
IBM Skills Network × CognitiveClass.ai | Course ID: GPXX0AEIEN
