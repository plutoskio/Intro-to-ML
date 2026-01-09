# Chapter 4: Bias-Variance Tradeoff & Model Evaluation

## 1. The Mathematical Decomposition of Error

In supervised learning, we assume $Y = f(X) + \epsilon$, where $E[\epsilon] = 0$ and $Var(\epsilon) = \sigma^2$.
We estimate $f$ with a model $\hat{f}$. We want to minimize the expected test error (Mean Squared Error) at a new point $x_0$.

The expected MSE can be decomposed as follows:

$$E[(y_0 - \hat{f}(x_0))^2] = \text{Bias}(\hat{f}(x_0))^2 + \text{Var}(\hat{f}(x_0)) + \text{Var}(\epsilon)$$

### Definitions

1.  **Bias**: The error introduced by approximating a real-life problem (which may be extremely complicated) by a much simpler model.
    *   **Math**: $\text{Bias}(\hat{f}(x_0)) = E[\hat{f}(x_0)] - f(x_0)$
    *   *Interpretation*: The difference between the **average prediction** of our model (over infinite training sets) and the **true value**.
    *   *High Bias*: Underfitting (e.g., fitting a line to a curve).

2.  **Variance**: The amount by which $\hat{f}$ would change if we estimated it using a different training data set.
    *   **Math**: $\text{Var}(\hat{f}(x_0)) = E[(\hat{f}(x_0) - E[\hat{f}(x_0)])^2]$
    *   *Interpretation*: How sensitive the model is to specific data points in the training set.
    *   *High Variance*: Overfitting (e.g., fitting a high-degree polynomial that wiggles through every point).

3.  **Irreducible Error ($\sigma^2$)**: The variance of the noise $\epsilon$.
    *   This cannot be reduced by any model. It represents missing variables or inherent randomness.

### Derivation (Sketch)

$$
\begin{aligned}
E[(y - \hat{f})^2] &= E[(f + \epsilon - \hat{f})^2] \\
&= E[((f - \hat{f}) + \epsilon)^2] \\
&= E[(f - \hat{f})^2] + E[\epsilon^2] + 2E[(f - \hat{f})\epsilon] \\
&= E[(f - \hat{f})^2] + \sigma^2 + 0 \quad (\text{since } \epsilon \text{ is independent})
\end{aligned}
$$

Analyzing the $E[(f - \hat{f})^2]$ term (Mean Squared Estimation Error):
$$
\begin{aligned}
E[(f - \hat{f})^2] &= E[(f - E[\hat{f}] + E[\hat{f}] - \hat{f})^2] \\
&= (f - E[\hat{f}])^2 + E[(E[\hat{f}] - \hat{f})^2] + \text{cross term} \\
&= \text{Bias}^2 + \text{Variance}
\end{aligned}
$$

---

## 2. Calculation in Practice (Cross-Validation)

We cannot calculate the *true* Bias and Variance because we don't know the true $f(x)$. However, we estimate the **Test Error** to find the optimal balance.

### K-Fold Cross-Validation
To estimate the expected test error and check for overfitting:
1.  Split data into $K$ folds.
2.  For $k=1$ to $K$:
    *   Train on $K-1$ folds.
    *   Validate on fold $k$, calculating $MSE_k$.
3.  Average Performance: $CV_{(K)} = \frac{1}{K} \sum_{k=1}^K MSE_k$

*   **Training Score vs. Validation Score**:
    *   **High Training Error, High Validation Error** $\rightarrow$ High Bias (Underfitting).
    *   **Low Training Error, High Validation Error** $\rightarrow$ High Variance (Overfitting).
    *   **Low Training Error, Low Validation Error** $\rightarrow$ Good Balance.

---

## 3. Polynomial Regression Example

When we increase the polynomial degree $d$:
1.  **Complexity** increases.
2.  **Bias** decreases (model becomes more flexible, fits training data better).
3.  **Variance** increases (model starts capturing noise/wiggles).
4.  **Total Error** follows a U-shape. The optimal $d$ minimizes Bias$^2$ + Variance.

Mathematically, for Linear Regression with polynomial features:
$$ \hat{y} = \beta_0 + \beta_1 x + \beta_2 x^2 + \dots + \beta_d x^d $$
This is still a **linear model** (linear in parameters $\beta$), solved via OLS.
