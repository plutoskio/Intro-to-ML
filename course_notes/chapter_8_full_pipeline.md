# Chapter 8: Full Time Series Pipeline & Multivariate Models

## 1. Full Time Series Pipeline (`6.full_ts_pipeline.ipynb`)

This notebook demonstrates how to build a robust, scikit-learn compatible pipeline for time series forecasting using SARIMA.

### Key Components

*   **Custom Estimator (`SARIMAXWrapper`):**
    *   To use `statsmodels` models within `scikit-learn` pipelines (e.g., for GridSearch), a wrapper class is created inheriting from `BaseEstimator` and `RegressorMixin`.
    *   **`fit(X, y)`**: Fits the `SARIMAX` model. Note that SARIMAX primarily uses `y` (target series), while `X` (exogenous variables) is optional or ignored in simple univariate setups.
    *   **`predict(X)`**: Generates forecasts. The wrapper ensures the forecast horizon matches the input `X` or a specified number of steps.

*   **Hyperparameter Tuning (`GridSearchCV`):**
    *   **Cross-Validation**: Uses `TimeSeriesSplit` to strictly respect temporal order during validation (no shuffling).
    *   **Grid**: Searches over `order` (p, d, q) and `seasonal_order` (P, D, Q, s) parameters.
    *   **Scoring**: Optimizes for metrics like **Negative Mean Absolute Error** (neg_MAE) or RMSE.

*   **Workflow**:
    1.  **Define Model**: Instatiate `SARIMAXWrapper`.
    2.  **CV Setup**: Configure `TimeSeriesSplit`.
    3.  **Search**: Run `GridSearchCV` to find the best `order`.
    4.  **Fit & Evaluate**: Retrain the best model on the full training set and evaluate on the test set using RMSE and visualization (Predictions vs True Values).

## 2. Multivariate Statistical Models (`5.modèles_statistiques_multivariés.ipynb`)

This notebook focuses on extending modeling to include multiple variables (exogenous features) to improve predictions of `price actual`.

### Approaches Covered

*   **Multivariate Linear Regression**:
    *   Uses standard Linear Regression using multiple features from the dataset (unlike univariate ARIMA which typically uses only past values of the target).
*   **Regularization (ElasticNet)**:
    *   Compares simple linear regression with **ElasticNet** (combination of L1 and L2 regularization).
    *   **Goal**: To handle potential multicollinearity among features and perform feature selection/shrinkage to improve generalization.
    *   **Process**: Grid search for optimal `alpha` (regularization strength) and `l1_ratio` parameters.

### Vector Autoregression (VAR)
*   *Note*: While the file structure suggests multivariate time series context (often implying VAR), the primary exercises focus on regression-based multivariate approaches. VAR models would treat all variables as endogenous, allowing feedback loops between them, whereas the regression approach treats `price actual` as the target and others as exogenous.
