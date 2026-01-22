
### Python method

For python simply use the numpy np.std for the uncertainty upon each measurement alongside the rest of the formulas above. 
the [[Uncertainties package python]] can be used for following calculations.



Updated version:
### Definition
When recording a measurement series $\{x_{1}\dots x_{N}\}$ the data *usually* follows: $x_i \sim \mathcal{N}(\mu,\;\sigma^2)$ and the average will therefore follow : $\bar{x} \sim \mathcal{N}\!\left(\mu,\sigma_{\bar{x}}=\;\frac{\sigma^2}{N}\right)$.

Note that due to the Central Limit Theorem (CLT), $\bar{x}$ will always follow a normal distribution even if $x_{i}$ doesn't, if $N$ is large enough.

In these relationships we use the *sample variance* as the *best estimate* for the true noise $\sigma$ of the individual measurement distribution, and $\frac{s}{\sqrt{ N }}$ as the *best estimate* for the noise/uncertainty $\sigma_{\bar{x}}$ of the distribution of the mean $\bar{x}$

### Formulae
Due to the above definitions, to derive the uncertainty simply calculate the sample variance:
$$
s=\sqrt{ \frac{\sum_{i=0}^{n}(x_{i}-\bar{x})}{N-1} }
$$
And then use that to calculate the SEM:
$$
\sigma_{\bar{x}}=\frac{s}{\sqrt{ N }}
$$

Which gives the result:
$$
\bar{x}\pm\sigma_{\bar{x} }
$$

### Interpretation
$\sigma_{\bar{x}}$ is the SEM (Standard Error of the Mean), which assuming the mean to be a normal distribution centered around the true value, will give the 68% confidence interval for the mean as the best estimate of the true value

The sample variance, will give the uncertainty upon