# Time Series - Exam Cheat Sheet

## 1. Core Concepts

* **Stationarity**: Statistical properties (Mean, Var) are constant. Most models **require** this.
  * **Mean Stationarity**: Handled by **Differencing** (Trend/Seasonality).
  * **Variance Stationarity**: Handled by **Power Transforms** (Heteroskedasticity).
* **Variance Stabilization (Log / Box-Cox)**:
  * **Problem**: "Trumpet Effect" (fluctuations get larger over time).
  * **Log Transform**: $y'_t = \ln(y_t)$. Converts multiplicative/percentage growth into linear.
  * **Box-Cox**: Generalized power transform using $\lambda$. 
    * $\lambda=0$ (Log), $\lambda=0.5$ (Sqrt).
    * **Note**: Always transform **before** differencing.
* **Differencing**: Used to "Stationarize" data by removing trends. 
  * Intuition: Instead of looking at the **Altitude** (level), look at the **Step Size** (change).
  * Formula: $\Delta y_t = y_t - y_{t-1}$
* **ADF Test**: The "Green Light" sensor for modeling. Checks for a **Unit Root** (Trend Non-Stationarity).
  * **Critical Note**: ADF mostly measures **Trend**. A series can pass ADF but **still be non-stationary due to Seasonality** (check ACF!).
  * **P-value**: Look for **< 0.05**. (Small P = Reject Non-Stationarity = **Stationary**).
  * **ADF Statistic**: Look for **Very Negative** (e.g., -4.0). Measures how hard data "fights" the trend.
  * **Rule**: If P > 0.05, you **must difference** ($d=1$) and re-test.

---


## 2. Identification (What model do I need?)

Use these tools to "see" the data patterns before building a model.

| Tool       | Purpose                          | Math Method              | Signal                                   |
| :--------- | :------------------------------- | :----------------------- | :--------------------------------------- |
| **ACF**    | Measures **total** correlation.  | Simple Pearson Corr      | **Cuts off** $\rightarrow$ **MA(q)**     |
| **PACF**   | Measures **direct** correlation. | Multiple Regression Beta | **Cuts off** $\rightarrow$ **AR(p)**     |
| **Fourier**| Identifies **cycles**.           | Sine/Cosine Periodogram  | **Spikes** $\rightarrow$ **Seasonality** |

**The Key Difference**: ACF captures the **total relationship** (including echoes from intermediate steps), while PACF isolates the **direct link** by stripping away the effects of all previous lags via multiple regression.

* **ACF** is also the best tool to spot **Seasonality** (repeating spikes at lags $m, 2m, 3m\dots$).
* **PACF** removes "indirect" chain reactions (the telephone game).
* **Fourier Transform (Periodogram)** untangles **multiple/complex seasonalities**.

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
  * **Seasonal Differencing ($D$)**: $\Delta_m y_t = y_t - y_{t-m}$
    * **Goal**: Removes seasonality by comparing $y_t$ to the same point in the previous cycle (e.g., "This July" - "Last July").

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

1. **Data Prep**: Load data, set index to DateTime, define frequency (`asfreq`). Plot the series.
2. **Variance Check**: If you see a "Trumpet" (expanding oscillations) $\rightarrow$ **Log** or **Box-Cox**.
3. **Stationarity Check (d)**:
   * **Visual**: Is mean/variance constant?
   * **Test**: Run ADF. If p-value > 0.05 $\rightarrow$ Non-Stationary.
   * **Action**: Difference ($d=1$) and re-test. Repeat until stationary.
3. **Seasonality Check (D, m)**:
   * **Simple**: Visual plot + ACF spikes at lag $m$.
   * **Advanced (Fourier)**: Run Periodogram for multiple or complex cycles (DNA evidence).
   * **Action**: If yes, use Seasonal Differencing ($D=1$) or **Fourier Exogenous Variables**.
4. **Order Identification (p, q, P, Q)**:
   * **Manual**: Use ACF/PACF table on stationary data.
     * lags 1,2,3 for $p, q$
     * lags $m, 2m, 3m$ for $P, Q$
   * **Grid Search (Auto-ARIMA)**: Try all combinations of $(p,d,q)(P,D,Q)$ and pick lowest **AIC**.
5. **Fit Model**: Train SARIMA on training set.
6. **Diagnostics (CRITICAL)**:
   * **Residuals must be White Noise** (No patterns in ACF/PACF).
   * **Ljung-Box Test**: p-value must be > 0.05 (Fail to reject Null = Random Residuals).
   * **Histogram**: Residuals should be Normally Distributed (Mean 0).
7. **Forecasting**: Predict future (or test set) and compare/visualize.

---

## 7. Advanced: Fourier & Multiple Cycles

Use Fourier Analysis when data has **overlapping cycles** (e.g., daily + weekly) where a single SARIMA $m$ is not enough.

* **The Prism Analogy**: Splitting a messy signal (white light) into its pure frequencies (colors).
* **Multiple Seasonality**: Handled by adding **Fourier Terms (Sine/Cosine)** as $X$ variables in an ARIMA model.
* **Fourier vs ACF**:
  * **ACF**: Best for 1 cycle (Visual).
  * **Fourier**: Best for "waves inside waves" (Mathematical).
