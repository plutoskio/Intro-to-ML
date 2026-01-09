# Chapter 1 & 3: Mathematical Foundations of Linear Models

## 1. Simple Linear Regression (Scalar Form)

**Model**: $y_i = \beta_0 + \beta_1 x_i + \epsilon_i$ for $i=1 \dots n$.
*   $y_i$: Target / Dependent Variable.
*   $x_i$: Feature / Independent Variable.
*   $\beta_0$: Intercept (Bias).
*   $\beta_1$: Slope (Weight).
*   $\epsilon_i$: Error term (Residuals), assumed $\epsilon \sim N(0, \sigma^2)$.

### Ordinary Least Squares (OLS)
We want to minimize the Residual Sum of Squares (RSS), also known as the Cost Function $J(\beta_0, \beta_1)$.

$$J(\beta_0, \beta_1) = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \sum_{i=1}^{n} (y_i - (\beta_0 + \beta_1 x_i))^2$$

To find the minimum, we take partial derivatives set to 0:

1.  **Intercept**: $\frac{\partial J}{\partial \beta_0} = -2 \sum (y_i - \beta_0 - \beta_1 x_i) = 0$
    $$ \implies \sum y_i - n\beta_0 - \beta_1 \sum x_i = 0 $$
    $$ \implies \hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x} $$

2.  **Slope**: $\frac{\partial J}{\partial \beta_1} = -2 \sum x_i (y_i - \beta_0 - \beta_1 x_i) = 0$
    Solving this system yields the closed-form solution:
    $$ \hat{\beta}_1 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n} (x_i - \bar{x})^2} = \frac{\text{Cov}(x, y)}{\text{Var}(x)} $$

---

## 2. Multiple Linear Regression (Matrix Form)

**Model**: $Y = X\beta + \epsilon$
*   $Y$: $n \times 1$ vector of targets.
*   $X$: $n \times (p+1)$ matrix of features (with a column of 1s for the intercept).
*   $\beta$: $(p+1) \times 1$ vector of coefficients.
*   $\epsilon$: $n \times 1$ vector of errors.

### The Cost Function (Matrix Notation)
$$ J(\beta) = ||Y - X\beta||^2 = (Y - X\beta)^T (Y - X\beta) $$

Expanding this:
$$ J(\beta) = Y^T Y - Y^T X \beta - \beta^T X^T Y + \beta^T X^T X \beta $$
Since $Y^T X \beta$ is a scalar, it equals its transpose $\beta^T X^T Y$.
$$ J(\beta) = Y^T Y - 2\beta^T X^T Y + \beta^T X^T X \beta $$

### The Normal Equation
To minimize, take the gradient w.r.t $\beta$:
$$ \nabla_\beta J(\beta) = -2X^T Y + 2X^T X \beta $$

Set to 0:
$$ X^T X \beta = X^T Y $$

**Solution (The OLS Estimator)**:
$$ \hat{\beta} = (X^T X)^{-1} X^T Y $$

*Note: For this solution to exist, $X^T X$ must be invertible (no perfect multicollinearity).*

---

## 3. Statistical Metrics

### R-Squared ($R^2$)
Measures the proportion of variance explained by the model.
$$ R^2 = 1 - \frac{RSS}{TSS} = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2} $$
*   $RSS$: Residual Sum of Squares (Unexplained variance).
*   $TSS$: Total Sum of Squares (Total variance).

### Adjusted $R^2$
Penalizes adding useless features (which always increase $R^2$).
$$ R^2_{adj} = 1 - (1 - R^2) \frac{n - 1}{n - p - 1} $$
*   $n$: Number of samples.
*   $p$: Number of features.

### Gauss-Markov Assumptions
OLS provides the **BLUE** (Best Linear Unbiased Estimator) if:
1.  **Linearity**: Relationship between parameters and target is linear.
2.  **Exogeneity**: $E[\epsilon | X] = 0$ (Errors are not correlated with X).
3.  **Homoscedasticity**: Var($\epsilon$) is constant (Errors have constant variance).
4.  **No Autocorrelation**: Cov($\epsilon_i, \epsilon_j$) = 0.
