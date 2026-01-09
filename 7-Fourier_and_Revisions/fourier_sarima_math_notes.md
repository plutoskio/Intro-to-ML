# Chapter 7: Fourier Analysis & Seasonal Modeling (SARIMA)

## 1. Fourier Analysis for Times Series

Fourier analysis rests on the principle that any periodic function can be decomposed into a sum of sine and cosine waves.

### Mathematical Foundation: The DFT
For a discrete time series $x_n$ of length $N$, the **Discrete Fourier Transform (DFT)** converts the signal from the time domain to the frequency domain $X_k$:

$$ X_k = \sum_{n=0}^{N-1} x_n \cdot e^{-i 2\pi k n / N} $$

*   $X_k$: Complex coefficient representing the amplitude and phase of the frequency component $k$.
*   $|X_k|$ (Modulus): Represents the **amplitude** (strength) of the periodic signal at that frequency.

### Identifying Seasonality with FFT
In practice, we use the **Fast Fourier Transform (FFT)** algorithm.
1.  Compute FFT of the series: `fft_vals = np.fft.fft(data)`.
2.  Compute frequencies: `freqs = np.fft.fftfreq(len(data))`.
3.  Compute amplitudes: `amplitude = np.abs(fft_vals)`.
4.  **Dominant Frequencies**: Peaks in the amplitude vs. frequency plot correspond to major periodicities (e.g., peak at $1/365 \approx 0.0027$ implies annual seasonality).

---

## 2. SARIMA (Seasonal ARIMA)

When seasonality exists, standard ARIMA is insufficient. We extend it to SARIMA(p,d,q)(P,D,Q)$_s$.

### Notation
$$ \Phi_P(L^s) \phi_p(L) (1 - L^s)^D (1 - L)^d y_t = \Theta_Q(L^s) \theta_q(L) \epsilon_t $$

#### Components:
1.  **Non-Seasonal Part** $(p, d, q)$:
    *   $\phi_p(L) = 1 - \sum_{i=1}^p \phi_i L^i$: AutoRegressive term.
    *   $(1 - L)^d$: Ordinary differencing to handle trend.
    *   $\theta_q(L) = 1 + \sum_{j=1}^q \theta_j L^j$: Moving Average term.

2.  **Seasonal Part** $(P, D, Q)_s$:
    *   $s$: Seasonality period (e.g., 7 for weekly, 12 for yearly).
    *   $(1 - L^s)^D$: Seasonal differencing (e.g., $y_t - y_{t-s}$).
    *   $\Phi_P(L^s) = 1 - \sum_{i=1}^P \Phi_i L^{s \cdot i}$: Seasonal AR.
    *   $\Theta_Q(L^s) = 1 + \sum_{j=1}^Q \Theta_j L^{s \cdot j}$: Seasonal MA.

### Modeling Strategy
1.  **Analyze Seasonality**: Use FFT or ACFs to find period $s$.
2.  **Stationarize**:
    *   First, apply seasonal difference $(1-L^s)$. Check stationarity.
    *   If needed, apply ordinary difference $(1-L)$.
3.  **Identify Orders**:
    *   **ACF/PACF plots** on stationary series.
    *   Spikes at lags $s, 2s, 3s \dots$ indicate seasonal components ($P, Q$).
    *   Spikes at lags $1, 2, 3 \dots$ indicate non-seasonal components ($p, q$).
4.  **Grid Search**: Minimize AIC for $(p,d,q) \times (P,D,Q)_s$ combinations.

```python
# Example SARIMA(1,1,1)(1,1,1,12)
from statsmodels.tsa.statespace.sarimax import SARIMAX

model = SARIMAX(data,
                order=(1, 1, 1),
                seasonal_order=(1, 1, 1, 12),
                enforce_stationarity=False,
                enforce_invertibility=False)
results = model.fit()
```
