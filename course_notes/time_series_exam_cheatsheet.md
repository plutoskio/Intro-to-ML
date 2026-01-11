# Time Series - Exam Cheat Sheet: The Pipeline Approach

This guide follows the **Exact Chronological Order** you should use in an exam.

---

## 1. PRE-FLIGHT (Preprocessing & Stationarity)

**Goal**: Transform raw, messy data into a **Stationary Series** (constant mean, variance, autocovariance).

**Who Fixes What?**
| Problem | Who Fixes It? | Parameter? | Input to Model |
| :--- | :--- | :--- | :--- |
| **Variance** (Funnel) | **YOU** (Manual) | None | Logged Data |
| **Trend** (Slope) | **MODEL** (Auto) | `d=1` | Logged Data |
| **Seasonality** (Waves) | **MODEL** (Auto) | `D=1` | Logged Data |

### Step 1: Check Variance (Heteroscedasticity)

* **The Fix**: **Power Transform** (Compresses large values).
  * **Log Transform** (`np.log(y)`): Best when variability grows proportionally with level.
  * **Box-Cox**: Automatically finds best power parameter $\lambda$.
* **Process**:
  1. Plot data. **Funnel?** $\to$ Apply Log.
  2. Check result. **Tube shape?** $\to$ Good. Proceed.

### Step 2: Check Seasonality (Periodic Patterns)

* **Concept**: Repeating cycles at fixed intervals ($m$). Violates stationarity because mean changes by season.
* **Visual Check**: Regular, repeating waves or spikes at fixed intervals (e.g., every 12 months).
* **The Fix**: **Seasonal Differencing ($D=1$)**.
  * Formula: $y_t' = y_t - y_{t-m}$ (e.g., "This July minus Last July").
* **Process**:
  1. **Visual**: See waves?
  2. **ACF Plot**: Spikes at $m, 2m, 3m$?
  3. **Fourier**: Peaks in periodogram?
  4. **Action**: Apply `data.diff(m)`.

### Step 3: Check Trend (Mean Stationarity)

* **Concept**: The series shouldn't grow or shrink over time. Mean must be constant.
* **Visual Check**: Line goes Up or Down?
* **The Fix**: **Regular Differencing ($d=1$)**.
  * Formula: $y_t' = y_t - y_{t-1}$ (Change from yesterday to today).
* **Process**:
  1. **Visual**: Trending?
  2. **ADF Test**: Is p-value > 0.05? (Non-stationary).
  3. **Action**: Apply `data.diff()`.
  4. **Re-Test**: Is p-value < 0.05? $\to$ Stationary!

### ⚠️ Common Pitfall: Curved Trend vs. Funnel
Don't confuse **Acceleration** ($d=2$) with **Variance** (Box-Cox).
*   **Funnel Shape** (Waves get bigger) $\to$ **Box-Cox/Log** (Fixes Variance).
*   **Curved Trend** (Line goes parabolic) $\to$ **Diff twice ($d=2$)** (Fixes Trend).
*   *Rule*: If you diff twice on a funnel, you just get a flat funnel. You MUST transform first!


---

## 2. IDENTIFICATION (Finding p, d, q, P, D, Q)

**Goal**: Use the **Stationary Series** (after all transformations above) to pick model orders.

### The Toolkit

| Tool           | Purpose            | What to look for                                               |
| :------------- | :----------------- | :------------------------------------------------------------- |
| **ACF**  | Total Correlation  | **MA(q)** (Lags 1,2..) & **SMA(Q)** (Lags m, 2m..) |
| **PACF** | Direct Correlation | **AR(p)** (Lags 1,2..) & **SAR(P)** (Lags m, 2m..) |

### The "Cutoff" Rule (Interpretation Table)

| ACF Pattern                          | PACF Pattern                         | Model Component  | Intuition                       |
| :----------------------------------- | :----------------------------------- | :--------------- | :------------------------------ |
| **Cuts off** after $q$       | Decays / Sine Wave                   | **MA(q)**  | Shocks die after$q$ steps.    |
| Decays / Sine Wave                   | **Cuts off** after $p$       | **AR(p)**  | Direct memory lasts$p$ steps. |
| **Cuts off** at $Q \times m$ | Decays at seasonal lags              | **SMA(Q)** | Seasonal shock effect.          |
| Decays at seasonal lags              | **Cuts off** at $P \times m$ | **SAR(P)** | Seasonal value memory.          |

**Process**:

1. Plot ACF/PACF of your **fully differenced** data (d=1, D=1).
2. Count significant spikes (outside blue zone) at start (for p, q).
3. Count significant spikes at seasonal lags $12, 24, 36...$ (for P, Q).

### Backup: Grid Search

If plots are unclear, try all combinations and pick the lowest **AIC**.

```python
# Try (0,1,1), (1,1,1), (1,1,0)... pick min(AIC)
```

---

## 3. THE MODELS (Building the Equation)

### AR(p) - AutoRegressive

* **Concept**: "History predicts Future".
* Equation: $y_t = \phi_1 y_{t-1} + \dots + \epsilon_t$
* **Stability**: Roots of polynomial must be outside unit circle.

### MA(q) - Moving Average

* **Concept**: "Recent Shocks predict Future".
* Equation: $y_t = \epsilon_t + \theta_1 \epsilon_{t-1} + \dots$

### ARIMA(p,d,q)

* Combines AR + MA + Differencing (d).
* **Integration**: Model differences internally, fits AR/MA, then *integrates* (sums) predictions back to original scale.

### SARIMA(p,d,q)(P,D,Q)$_m$

* Adds Seasonal AR/MA terms.
* **Example**: SARIMA(1,1,1)(1,1,1)$_{12}$ means:
  * 1 past month affects today.
  * 1 month *last year* affects today.

### SARIMAX (X for Exogenous)

* **Concept**: Adds external predictors (Temperature, Holiday, etc.).
* **Rule**: You must have future values of X to forecast y!

---

## 4. DIAGNOSTICS (The Health Check)

**Goal**: Prove your residuals (errors) are **White Noise** (Random).

### Visual Checks

1. **Time Plot**: Does it look like random static/fuzz? (No trends/waves).
2. **ACF Plot**: Are ALL spikes inside the blue cone (95% CI)?
   * *If spike at lag 1*: You missed an AR/MA term.
   * *If spike at lag 12*: You missed a Seasonal term.
3. **Histogram**: Is it a Bell Curve centered at 0?

### Statistical Check

* **Ljung-Box Test**:
  * $H_0$: Residuals are independent (Good).
  * $H_a$: Residuals are correlated (Bad).
  * **Rule**: We want **p-value > 0.05** (Fail to reject $H_0$).

---

## 5. FORECASTING & EVALUATION

### Back-Transformation

* If you log-transformed, you predict $\ln(y)$.
* **Must do**: `np.exp(forecast)` to get real dollars/units back.

### Metrics (How wrong are we?)

* **MAE** (Mean Absolute Error): Average miss in real units. "Off by 5 widget sales". **(Most Interpretable)**
* **RMSE** (Root Mean Sq Error): Penalizes BIG misses more.
* **MAPE** (% Error): "Off by 5%". Good for comparing different scales.

### Validation Strategy

* **NEVER Shuffle data**. Time order matters.
* Use **Rolling Origin** split:
  * Train: Jan-Dec 2020 $\to$ Test: Jan 2021
  * Train: Jan-Jan 2021 $\to$ Test: Feb 2021

---

A

## 6. PYTHON QUICK REF

```python
# 1. Pipeline
df['log_y'] = np.log(df['y'])                  # Variance
df['diff'] = df['log_y'].diff().dropna()       # Trend
df['seas_diff'] = df['diff'].diff(12).dropna() # Seasonality

# 2. ADF Test
from statsmodels.tsa.stattools import adfuller
adfuller(df['diff'].dropna())[1]  # p-value

# 3. Plots
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
plot_acf(df['diff'])

# 4. Model
from statsmodels.tsa.statespace.sarimax import SARIMAX
model = SARIMAX(train, order=(p,d,q), seasonal_order=(P,D,Q,m))
res = model.fit()

# 5. Diagnostics
res.plot_diagnostics()
acorr_ljungbox(res.resid, return_df=True)

# 6. Forecast
pred = res.forecast(steps=12)
pred_real = np.exp(pred)  # If logged
```

---

## 7. THE EXAM PROTOCOL (TL;DR)
**Do exactly this, in this order:**

1.  **Plot Raw Data**: Look for funnel (Variance) and waves (Seasonality).
2.  **Fix Variance**: If funnel $\to$ `np.log()`.
3.  **Fix Seasonality**: If waves $\to$ `diff(m)`.
4.  **Fix Trend**: Run ADF on result. If p > 0.05 $\to$ `diff(1)`. Repeat until p < 0.05.
5.  **Identify Orders**: Plot ACF/PACF on the **stationary** data.
    *   **p**: PACF cutoff (first lags).
    *   **q**: ACF cutoff (first lags).
    *   **P**: PACF cutoff (seasonal lags 12, 24..).
    *   **Q**: ACF cutoff (seasonal lags 12, 24..).
6.  **Fit Model**: `SARIMAX(order=(p,d,q), seasonal_order=(P,D,Q,m))`.
7.  **Check Residuals**:
    *   **Visual**: No patterns, histogram is bell curve.
    *   **Stat**: Ljung-Box p-value > 0.05.
    *   *If bad*: Go back to Step 5 (Increase p/q orders).
8.  **Forecast**: `get_forecast()`.
9.  **Revert**: `np.exp()` if you used Log.
