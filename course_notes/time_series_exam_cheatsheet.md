# Time Series Analysis - Exam Cheat Sheet

## 📊 Core Concepts

### Lag
A **lag** is a previous time step of your data.
- **Lag 1** ($y_{t-1}$): Previous value
- **Lag k** ($y_{t-k}$): Value from $k$ steps ago
- **Python**: `df['lag_1'] = df['value'].shift(1)`

### Stationarity
A series is **stationary** if its statistical properties don't change over time.

**3 Requirements:**
1. **Constant Mean**: No trend (data hovers around same average)
2. **Constant Variance**: Volatility stays the same
3. **Constant Autocorrelation**: Patterns don't change

**Why it matters**: Most models assume the "rules don't change"

**Test**: Augmented Dickey-Fuller (ADF)
- $H_0$: Unit root exists (Non-Stationary)
- $H_1$: Stationary
- If p-value > 0.05 → Non-stationary → Need differencing

### Making Data Stationary

**Differencing**:
- **First Difference**: $\Delta y_t = y_t - y_{t-1} = (1-L)y_t$
- **Second Difference**: $\Delta^2 y_t = (1-L)^2 y_t$
- **Seasonal Difference**: $\Delta_s y_t = y_t - y_{t-s}$

---

## 📈 Correlation Analysis

### Autocorrelation (ACF)
Correlation between a variable and its **own past**.
- Measures **total** relationship (direct + indirect)
- **Use**: Identify seasonality and patterns
- **For MA(q)**: ACF cuts off after lag $q$

### Partial Autocorrelation (PACF)
Correlation after **removing** influence of intermediate lags.
- Measures **direct** relationship only
- Removes "chain reaction" effects
- **For AR(p)**: PACF cuts off after lag $p$

**Rule of Thumb**:
- **ACF spikes → MA process**
- **PACF spikes → AR process**

---

## 🔢 Time Series Models

### AR(p) - AutoRegressive
Today depends on previous $p$ values.

$$y_t = c + \phi_1 y_{t-1} + \phi_2 y_{t-2} + \dots + \phi_p y_{t-p} + \epsilon_t$$

- **Identifies**: PACF cuts off at lag $p$
- **Condition**: Roots outside unit circle ($|z| > 1$)
- **Interpretation**: "Memory" of past values

### MA(q) - Moving Average
Today depends on previous $q$ error terms.

$$y_t = \mu + \epsilon_t + \theta_1 \epsilon_{t-1} + \dots + \theta_q \epsilon_{t-q}$$

- **Identifies**: ACF cuts off at lag $q$
- **Always stationary**
- **Interpretation**: Impact of past shocks

### ARMA(p,q)
Combines AR and MA.

$$y_t = c + \sum_{i=1}^p \phi_i y_{t-i} + \epsilon_t + \sum_{j=1}^q \theta_j \epsilon_{t-j}$$

### ARIMA(p,d,q)
ARMA on differenced data.

$$\phi(L)(1-L)^d y_t = c + \theta(L)\epsilon_t$$

- **p**: AR order (use PACF)
- **d**: Differencing order (make stationary)
- **q**: MA order (use ACF)

### SARIMA(p,d,q)(P,D,Q,s)
ARIMA + Seasonal component.
- **s**: Seasonal period (12 for monthly, 7 for daily)
- **P,D,Q**: Seasonal AR, I, MA orders

---

## 🎯 Model Selection

### Information Criteria
**Lower is better** - balances fit vs complexity.

- **AIC**: $2k - 2\ln(\hat{L})$
- **BIC**: $k\ln(n) - 2\ln(\hat{L})$
  - $k$: # parameters
  - $n$: # samples
  - $\hat{L}$: Likelihood

**BIC** penalizes complexity more → simpler models

---

## 🔄 Cross-Validation for Time Series

### ❌ Don't Use: Standard K-Fold
Cannot shuffle! Would use "future to predict past"

### ✅ Use: Time-Based Splitting

**Expanding Window**:
```
Train: [1,2,3]     | Test: [4]
Train: [1,2,3,4]   | Test: [5]
Train: [1,2,3,4,5] | Test: [6]
```
- Training set grows
- Good when you have little data

**Sliding Window** (Rolling):
```
Train: [1,2,3] | Test: [4]
Train: [2,3,4] | Test: [5]
Train: [3,4,5] | Test: [6]
```
- Training set size fixed
- **Advantages**:
  - Handles concept drift (forgets old patterns)
  - Constant computational cost
  - Simulates production environment

---

## 🛠️ Practical Workflow

### 1. Exploratory Analysis
```python
# Plot the series
df['value'].plot()

# Check stationarity
from statsmodels.tsa.stattools import adfuller
result = adfuller(df['value'])
print(f"p-value: {result[1]}")  # > 0.05 → non-stationary
```

### 2. Transform to Stationary
```python
# Difference if needed
df['diff'] = df['value'].diff().dropna()

# Or log transform first if variance increases
df['log_value'] = np.log(df['value'])
df['log_diff'] = df['log_value'].diff()
```

### 3. Identify p and q
```python
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

plot_acf(df['diff'])   # Look for cutoff → q
plot_pacf(df['diff'])  # Look for cutoff → p
```

### 4. Fit Model
```python
from statsmodels.tsa.arima.model import ARIMA

model = ARIMA(df['value'], order=(p, d, q))
results = model.fit()
print(results.summary())
```

### 5. Validate Residuals
```python
# Should be white noise (no pattern)
results.plot_diagnostics()

# Check if residuals are uncorrelated
from statsmodels.stats.diagnostic import acorr_ljungbox
lb_test = acorr_ljungbox(results.resid, lags=[10])
# p-value > 0.05 → residuals are white noise ✓
```

### 6. Forecast
```python
forecast = results.forecast(steps=10)
```

---

## 🧠 Quick Decision Tree

**Start Here:**
1. Is data stationary? (ADF test)
   - No → Difference until stationary (d=1 or 2)
   
2. Look at ACF/PACF:
   - ACF cuts off at lag q, PACF decays → **MA(q)**
   - PACF cuts off at lag p, ACF decays → **AR(p)**
   - Both decay → **ARMA(p,q)**
   
3. Seasonal pattern visible?
   - Yes → Use **SARIMA**
   - s = 12 (monthly), 7 (daily), 4 (quarterly)

4. Select best (p,q) using AIC/BIC

5. Validate: Residuals should be white noise

---

## 📝 Exam Tips

✅ **Remember**:
- Stationarity = constant mean, variance, autocorrelation
- ACF → MA order (q)
- PACF → AR order (p)
- Lower AIC/BIC = better model
- Always check residuals are white noise

⚠️ **Common Mistakes**:
- Using regular K-Fold CV (must preserve time order!)
- Forgetting to difference non-stationary data
- Not checking residual diagnostics
- Overfitting (too many parameters)

🎯 **If Stuck on Exam**:
1. ADF test → stationary?
2. Plot ACF/PACF → identify p, q
3. Fit ARIMA(p,d,q)
4. Check residuals
5. Forecast
