# Chapter 5 & 6: Time Series Analysis (Mathematical Detail)

## 1. Stationarity: Formal Definition

A stochastic process $\{y_t\}$ is **weakly stationary** if:
1.  **Mean is constant**: $E[y_t] = \mu$ for all $t$.
2.  **Variance is constant**: $E[(y_t - \mu)^2] = \sigma^2 < \infty$ for all $t$.
3.  **Autocovariance depends only on lag**: $\gamma_k = Cov(y_t, y_{t-k}) = E[(y_t - \mu)(y_{t-k} - \mu)]$ is independent of $t$.

### Tests for Stationarity: Augmented Dickey-Fuller (ADF)
The ADF test checks for a **Unit Root** (which implies non-stationarity).
It estimates the regression:
$$ \Delta y_t = \alpha + \beta t + \gamma y_{t-1} + \delta_1 \Delta y_{t-1} + \dots + \delta_{p-1} \Delta y_{t-p+1} + \epsilon_t $$
*   **Null Hypothesis ($H_0$)**: $\gamma = 0$ (Unit Root exists, Non-Stationary).
*   **Alternative ($H_1$)**: $\gamma < 0$ (Stationary).
*   The test statistic is compared to critical values (not standard t-distribution).

---

## 2. The Lag Operator ($L$) and Differencing

The Lag Operator $L$ shifts the index back by one time step: $L y_t = y_{t-1}$.
*   $L^k y_t = y_{t-k}$.

**First Difference**:
$$ \Delta y_t = y_t - y_{t-1} = (1 - L)y_t $$

**Second Difference**:
$$ \Delta^2 y_t = \Delta(\Delta y_t) = (1 - L)^2 y_t = (1 - 2L + L^2)y_t = y_t - 2y_{t-1} + y_{t-2} $$

**Seasonal Difference** (period $s$):
$$ \Delta_s y_t = y_t - y_{t-s} = (1 - L^s)y_t $$

---

## 3. Linear Time Series Models

### AutoRegressive Models: AR(p)
$$ y_t = c + \phi_1 y_{t-1} + \phi_2 y_{t-2} + \dots + \phi_p y_{t-p} + \epsilon_t $$
Using the Lag Operator:
$$ (1 - \phi_1 L - \phi_2 L^2 - \dots - \phi_p L^p) y_t = c + \epsilon_t $$
Let $\phi(L) = 1 - \sum_{i=1}^p \phi_i L^i$. Then $\phi(L)y_t = c + \epsilon_t$.

**Stationarity Condition**:
The roots of the characteristic equation $\phi(z) = 1 - \phi_1 z - \dots - \phi_p z^p = 0$ must lie **outside the unit circle** ($|z| > 1$). This ensures the effect of past shocks dies out.

### Moving Average Models: MA(q)
$$ y_t = \mu + \epsilon_t + \theta_1 \epsilon_{t-1} + \dots + \theta_q \epsilon_{t-q} $$
Using the Lag Operator:
$$ y_t = \mu + (1 + \theta_1 L + \dots + \theta_q L^q) \epsilon_t $$
Let $\theta(L) = 1 + \sum_{j=1}^q \theta_j L^j$. Then $y_t = \mu + \theta(L)\epsilon_t$.

**Invertibility Condition**:
While MA processes are always stationary, for the model to be identifying unique parameters, the roots of $\theta(z) = 0$ should lie outside the unit circle.

---

## 4. ARIMA(p, d, q)

Combines AR, Differencing (I), and MA.
$$ \phi(L) (1 - L)^d y_t = c + \theta(L) \epsilon_t $$

*   $(1 - L)^d y_t$: Represents differencing $d$ times to achieve stationarity.
*   Once stationary, the series is modeled by AR and MA components.

### Information Criteria (Model Selection)
Since we want to minimize error but penalize complexity (overfitting):
*   **AIC (Akaike Information Criterion)**: $2k - 2\ln(\hat{L})$
*   **BIC (Bayesian Information Criterion)**: $k\ln(n) - 2\ln(\hat{L})$
    *   $k$: Number of parameters ($p + q + 1$).
    *   $n$: Number of samples.
    *   $\hat{L}$: Likelihood function value.
*   Minimize AIC/BIC to select the best (p, q).

---

## 5. Practical Implementation (Statsmodels)

```python
from statsmodels.tsa.arima.model import ARIMA
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
from statsmodels.tsa.stattools import adfuller

# 1. Check Stationarity
result = adfuller(df['value'])
if result[1] > 0.05:
    df['diff'] = df['value'].diff().dropna()

# 2. Identify p, q (on stationary series)
plot_acf(df['diff'])  # q (MA)
plot_pacf(df['diff']) # p (AR)

# 3. Fit Model
model = ARIMA(df['value'], order=(p, 1, q))
res = model.fit()

# 4. Check Residuals
print(res.summary())
res.plot_diagnostics()
```
