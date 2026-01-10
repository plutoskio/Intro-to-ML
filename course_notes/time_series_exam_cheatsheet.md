# Time Series - Exam Cheat Sheet

## 1. Core Concepts

* **Stationarity**: Statistical properties (Mean, Var) are constant. Most models **require** this.
* **Differencing**: Used to "Stationarize" data by removing trends. 
  * Intuition: Instead of looking at the **Altitude** (level), look at the **Step Size** (change).
  * Formula: $\Delta y_t = y_t - y_{t-1}$
* **ADF Test**: The "Green Light" sensor for modeling. Checks for a **Unit Root** (Non-Stationarity).
  * **P-value**: Look for **< 0.05**. (Small P = Reject Non-Stationarity = **Stationary**).
  * **ADF Statistic**: Look for **Very Negative** (e.g., -4.0). Measures how hard data "fights" the trend.
  * **Rule**: If P > 0.05, you **must difference** ($d=1$) and re-test.

---

## 2. Identification (What model do I need?)

Use these tools to "see" the data patterns before building a model.

| Tool     | Purpose                          | Math Method              | Signal                                   |
| :------- | :------------------------------- | :----------------------- | :--------------------------------------- |
| **ACF**  | Measures **total** correlation.  | Simple Pearson Corr      | **Cuts off** $\rightarrow$ **MA(q)**     |
| **PACF** | Measures **direct** correlation. | Multiple Regression Beta | **Cuts off** $\rightarrow$ **AR(p)**     |

**The Key Difference**: ACF captures the **total relationship** (including echoes from intermediate steps), while PACF isolates the **direct link** by stripping away the effects of all previous lags via multiple regression.

* **ACF** is also the best tool to spot **Seasonality** (repeating spikes at lags $m, 2m, 3m\dots$).
* **PACF** removes "indirect" chain reactions (the telephone game).

---

## 3. Prediction Models (How to forecast?)

* **AR(p)**: Forecasts today using last $p$ values.
  * Formula: $y_t = c + \phi_1 y_{t-1} + \dots + \phi_p y_{t-p} + \epsilon_t$
* **MA(q)**: Forecasts today using last $q$ error terms (shocks).
  * Formula: $y_t = \mu + \epsilon_t + \theta_1 \epsilon_{t-1} + \dots + \theta_q \epsilon_{t-q}$
* **ARIMA(p, d, q)**: The "All-in-One" model.
  * $p$: AR order (from PACF)
  * $d$: Integrated (Differencing). Built-in "trend-killer" to make data stationary.
  * $q$: MA order (from ACF)
* **SARIMA(p, d, q)(P, D, Q)m**: The Seasonal model.
  * $m$: Seasonal period (e.g., 12 for monthly, 4 for quarterly).
  * $P, D, Q$: Work exactly like $p, d, q$, but for **seasonal lags** (skipping $m$ steps at a time).
  * **Seasonal Differencing ($D$)**: $\Delta_m y_t = y_t - y_{t-m}$ (Subtracts same point in the previous cycle).

### Model Diagnosis Table

| ACF Pattern              | PACF Pattern             | Model to Use | Intuition                                                            |
| :----------------------- | :----------------------- | :----------- | :------------------------------------------------------------------- |
| **Cuts off** at lag $q$  | Decays slowly            | **MA(q)**    | After $q$ steps, no shared shocks $\rightarrow$ correlation = 0.     |
| Decays slowly            | **Cuts off** at lag $p$  | **AR(p)**    | Direct memory only goes back $p$ steps.                              |
| Spikes at $m, 2m\dots$   | Decays at $m, 2m\dots$   | **SMA(Q)**   | Seasonal Moving Average (Shock from last year echoes today).         |
| Decays at $m, 2m\dots$   | Spikes at $m, 2m\dots$   | **SAR(P)**   | Seasonal AutoRegression (Value from last year predicts today).        |
| Both decay slowly        | Both decay slowly        | **ARMA**     | Mixed behavior (Value memory AND shock persistence).                 |
| Both cut off sharply     | Both cut off sharply     | **ARMA**     | Specific low-order ARMA (small $p$ and $q$).                         |
| All spikes inside blue   | All spikes inside blue   | **White Noise** | No pattern—data is random!                                        |

**Why MA(q) has decaying PACF**: The true mechanism is through shocks, but PACF tries to explain it using past values. This indirect approximation creates a messy decay instead of a clean cutoff.

---

## 4. Stability and Requirements

### AR Stability (Stationarity)
* **Requirement**: $|\phi| < 1$.
* **Intuition**: Shocks must eventually die out. If $|\phi| \geq 1$, the series "explodes" or becomes a Random Walk (non-stationary).

### MA Stability (Invertibility)
* **Requirement**: $|\theta| < 1$.
* **Intuition**: Ensures that current shocks can be uniquely determined from past values. It allows the model to "learn" the errors correctly from the history.

---

## 5. Evaluation & Selection

* **Information Criteria**: Minimize **AIC** or **BIC**. 
  * BIC penalizes complexity more than AIC (prefers simpler models).
  * Goal: Best fit with fewest parameters.
* **Residual Diagnostics**: After fitting, residuals **must be White Noise**.
  * No significant spikes in ACF/PACF of residuals.
  * Ljung-Box test p-value > 0.05.
* **Cross-Validation**: Use **Sliding Window**. Never shuffle or use standard K-Fold (prevents data leakage from future).

---

## 6. Rapid Workflow

1. **Test Stationarity**: Run ADF on raw data.
   * p-value > 0.05: $d=1$ (Trend exists $\rightarrow$ Difference).
2. **Check Seasonality**: Plot ACF. Look for spikes at multiples of $m$ (e.g., 12, 24).
   * If seasonality exists: Use Seasonal Differencing ($D=1$).
3. **Identify Orders**:
   * Short-term $(p, q)$: Look at lags 1, 2, 3...
   * Seasonal $(P, Q)$: Look at lags $m, 2m, 3m...$
4. **Estimate & Validate**: Fit SARIMA and ensure residuals are White Noise.
5. **Forecast**: Project future values including seasonal cycles.
