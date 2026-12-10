# Gene Expression Estimation From RNA-Seq

## Transcripts

- About 95% of human multi-exon genes are alternatively spliced
- Isoforms of one gene can have different functions, localisation, or stability
- Isoforms share most of their sequence, so a short read usually cannot say which one it came from

## Parameter estimation

- Given independent samples $`x_1,..., x_n`$ from a distribution $`f(x | \theta)`$ of known form, estimate the parameter(s) $`\theta`$

### Maximum likelihood

- $`L(\theta)=\Pi_n f(x_n | \theta), \theta = argmax_\theta L(\theta) = argmax_\theta log L(\theta)`$
- Work with log L: The log is increasing so the maximiser is the same. Products become sums, and no underflow
- For continuous data use the normal density: $`f(x | \mu, \theta^2)=\frac{1}{\sqrt{2 \pi \theta^2}}exp(-\frac{(x-\mu)^2}{2\theta^2})`$
- Maximizing likelihood means maximizing probability given the parameters
- The MLE of mu is the sample mean
