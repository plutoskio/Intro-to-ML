# Time Series - Exam Cheat Sheet

## 📊 1. Core Concepts

* **Stationarity**: Statistical properties (Mean, Var) are constant. Most models **require** this.
* **Stationarize**: If data has a trend, use **Differencing** ($y_t - y_{t-1}$).
* **ADF Test**: Checks for stationarity. If **p-value < 0.05**, data is Stationary.

---

## 🔍 2. Identification (What model do I need?)

Use these tools to "see" the data patterns before building a model.

| Tool           | Purpose                               | Math Method              | Signal                                             |
| :------------- | :------------------------------------ | :----------------------- | :------------------------------------------------- |
| **ACF**  | Meaures**total** correlation.   | Simple Pearson Corr      | **Cuts off** $\rightarrow$ **MA(q)** |
| **PACF** | Measures**direct** correlation. | Multiple Regression Beta | **Cuts off** $\rightarrow$ **AR(p)** |

**The Key Difference**: ACF captures the **total relationship** (including echoes from intermediate steps), while PACF isolates the **direct link** by stripping away the effects of all previous lags.

* **ACF** is also the best tool to spot **Seasonality** (repeating spikes).
* **PACF** removes "indirect" chain reactions.

---

## 🔮 3. Prediction Models (How to forecast?)

These are the mathematical formulas used to generate future values.

* **AR(p)**: Forecasts today using last **$p$ values**. Predicts current term using previous terms.
* **MA(q)**: Forecasts today using last **$q$ error terms**.
* **ARIMA(p, d, q)**: The "All-in-One" model.
  * $q$: MA order (from ACF)

### 📋 Model Diagnosis Table

Look at your ACF and PACF plots, then use this table to choose the right model:

| ACF Pattern | PACF Pattern | Model to Use | Why? |
| :--- | :--- | :--- | :--- |
| **Cuts off** at lag $q$ | Decays slowly | **MA(q)** | Shocks persist for $q$ steps, then vanish. |
| Decays slowly | **Cuts off** at lag $p$ | **AR(p)** | Values have "memory" of last $p$ steps. |
| Decays slowly | Decays slowly | **ARMA(p,q)** | Both value memory AND shock persistence. |
| All spikes inside blue | All spikes inside blue | **White Noise** | No model needed—data is random! |

---

## ✅ 4. Evaluation & Selection

* **Model Selection**: Minimize **AIC** or **BIC**. Lower is better.
* **Residuals**: After prediction, residuals must be **White Noise** (random). No patterns left!
* **Cross-Validation**: Use **Sliding Window**. Never shuffle time data!

---

## 🛠 5. Rapid Workflow

1. **Stationary?** ADF Test. If no $\rightarrow$ Difference.
2. **Identify**: Look at ACF/PACF graphs.
3. **Fit**: Pick p, d, q and run the model.
4. **Check**: Ensure residuals are random.
5. **Forecast**: Project into the future.
