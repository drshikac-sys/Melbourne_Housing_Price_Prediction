# Melbourne Housing Price Prediction

## Machine Learning Project – CS 6375

### 1. Project Overview

This project investigates the application of machine learning algorithms to predict residential property sale prices in Melbourne, Australia.

The objective is to compare different regression models, evaluate preprocessing and feature engineering strategies, and identify the factors that contribute most to residential property price prediction.

The final selected model is a tuned Random Forest Regressor.

### 2. Dataset Information

- **Dataset:** Melbourne Housing Market
- **Source:** Kaggle
- **Dataset URL:** [Melbourne Housing Market](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market)
- **Dataset file:** `Melbourne_housing_FULL.csv`
- **Original dataset size:** 34,857 observations and 21 variables
- **Target variable:** `Price` (Australian dollars, AUD)

**Note:** The dataset is not included in this repository. Download it from the Kaggle link above and place the CSV file in the location expected by the notebook.

### 3. Project Contents

- **Jupyter Notebook:** Complete Python implementation, including data exploration, preprocessing, feature engineering, model development, hyperparameter tuning, and final evaluation. (https://colab.research.google.com/drive/1x5gQGeCnG-hXMdg6bwPv61KRUD-wc7cO?usp=sharing)
- **README.md:** Project description and execution instructions.
- **requirements.txt:** Python libraries required to run the project.

### 4. Machine Learning Models

The following regression approaches were evaluated:

1. Mean Baseline
2. Median Baseline
3. Linear Regression
4. Ridge Regression
5. Lasso Regression
6. Decision Tree Regressor
7. Random Forest Regressor

Random Forest was selected for further hyperparameter optimization because it achieved the strongest initial cross-validation and validation performance.

### 5. Final Model Results

The tuned Random Forest model was evaluated on the untouched test dataset.

| Metric | Test Result |
|---|---:|
| RMSE | AUD 271,235.66 |
| MAE | AUD 161,005.41 |
| R-squared | 0.8255 |

The model explained approximately **82.55%** of the variation in residential property sale prices within the test dataset.

### 6. Requirements

The project uses Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

Install the required libraries using:

```bash
pip install -r requirements.txt
```

### 7. How to Run the Project

1. Download the Melbourne Housing Market dataset from Kaggle using the link provided above.
2. Extract the dataset if it is downloaded as a compressed file.
3. Place `Melbourne_housing_FULL.csv` in the location expected by the notebook.
4. Install the required Python libraries.
5. Open the Jupyter Notebook using Jupyter Notebook or JupyterLab.
6. Run the notebook cells sequentially from beginning to end.

The notebook includes data analysis, preprocessing, model comparisons, hyperparameter optimization, feature importance analysis, and final test evaluation.

### 8. Evaluation Methodology

The dataset was divided into training, validation, and test partitions using an approximate 70%/15%/15% split.

A group-aware splitting strategy was used with `Property_ID` to reduce potential data leakage between partitions.

Five-fold group-aware cross-validation was used during model development. The validation dataset was used for model selection and hyperparameter tuning, while the test dataset was reserved for final evaluation.

### 9. Project Notes

- A fixed random seed of 42 was used for reproducibility.
- `Property_ID` was used only for grouping and was excluded from predictive features.
- Missing numerical and categorical values were handled within preprocessing pipelines.
- The final model was retrained using the combined training and validation datasets before testing.
- The dataset represents historical Melbourne property transactions from January 2016 to March 2018.

### 10. Author and Course Information

- **Course:** CS 6375 – Machine Learning
- **Project Type:** Type 1 – ML Problem and Solution
- **Project Title:** Comparative Analysis of Machine Learning Models for Residential Property Price Prediction: A Study of the Melbourne Housing Market
