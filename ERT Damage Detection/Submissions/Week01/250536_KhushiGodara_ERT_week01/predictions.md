# Part D Prediction

**Prediction:** If the probe noise doubled, the spread (standard deviation) of my estimate of $\sigma_1$ would **double** (grow by a factor of 2).

**Reasoning:** In linear least squares, the parameter covariance matrix is $\text{Cov}(\hat{\boldsymbol{\theta}}) = \sigma_{\text{noise}}^2 (A^T A)^{-1}$, so the standard error of $\hat{\rho}_1$ scales linearly with the noise standard deviation $\sigma_{\text{noise}}$. By first-order error propagation ($\Delta \sigma_1 \approx \Delta \rho_1 / \rho_1^2$), the spread of $\hat{\sigma}_1$ also doubles.
