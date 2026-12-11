# Car Mileage and Diamond Price Prediction — Regression

A beginner-friendly regression project demonstrating how machine learning models predict continuous numerical values through two separate examples: vehicle fuel efficiency (MPG) and diamond price.

> **Data transparency:** The reproducible evaluation notebook generates both datasets synthetically from illustrative formulas. These are teaching examples, not real vehicle records or real diamond-market transactions. Their metrics must not be interpreted as real-world predictive performance.

## Project objectives

- Build regression workflows for two different target variables.
- Split data into training and holdout sets.
- Compare regression approaches using consistent evaluation metrics.
- Visualize actual versus predicted values for the synthetic diamond-price example.
- Document the assumptions and limitations of generated data.

## Notebooks

| Notebook | Purpose |
|---|---|
| [Original IBM regression notebook](IBM_1_Regression_CarMileage_DiamondPrice.ipynb) | Original learning exercise covering car mileage and diamond price regression. |
| [Reproducible regression evaluation](Regression_Car_Mileage_Diamond_Price_Evaluation.ipynb) | Self-contained synthetic examples with holdout evaluation and regression metrics. |

## Workflow

### 1. Car mileage (MPG)

The notebook generates 600 illustrative records using:
- Vehicle weight
- Horsepower
- Number of cylinders
- Model year

It creates an 80/20 train-test split and compares:
- Linear Regression
- Ridge Regression with feature standardization

### 2. Diamond price

The notebook generates 1,200 illustrative records using:
- Carat
- Cut
- Color
- Clarity

Categorical features are one-hot encoded. A polynomial-feature pipeline (degree 2), standardization, and Ridge Regression (alpha = 10) are evaluated on an 80/20 holdout split. An actual-versus-predicted plot is produced for this synthetic example.

## Evaluation metrics

The notebook reports:
- **R²:** proportion of target variance explained by the model on the holdout set.
- **MAE:** average absolute prediction error, in the target variable's units.
- **RMSE:** square root of mean squared prediction error; larger errors receive greater weight.

The notebook currently contains no saved execution outputs. Therefore, this README intentionally does not publish numerical scores. Run all notebook cells to generate the metrics; do not copy illustrative or assumed values into this section.

## Run the project

1. Open the evaluation notebook in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Run the installation cell for NumPy, Pandas, Matplotlib, and scikit-learn.
3. Select **Runtime → Run all** in Colab, or run all cells in Jupyter.
4. Review the printed metric tables and the diamond-price holdout plot.

Both datasets are generated inside the notebook, so no external dataset download is required for this demonstration.

## Limitations and responsible interpretation

- The generated values follow simplified formulas and added random noise; they do not represent the full complexity of real vehicle or diamond data.
- A random holdout score on synthetic data measures how the model behaves on that simulation only.
- These results do not establish generalization to real vehicles, real fuel economy, or actual diamond-market prices.
- For real-world claims, replace the generated examples with appropriately licensed, documented public datasets, record their source and version, and rerun the complete evaluation.

## Tools

Python · NumPy · Pandas · Matplotlib · scikit-learn

## Repository note

This project is intended for learning and portfolio demonstration of regression concepts, model evaluation, and transparent documentation.
