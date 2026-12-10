# Optimal Likelihood and RNASeq

## EM algorithm

- E-step: $`r_{ni} = \frac{\eta_i^{(t)} P(f_n | t_i)}{\Sigma_{k \in \Omega(f_n)} \eta_k^{(t)} P(f_n|t_k)}`$
- M-step: $`\eta_i^{(t+1)} = \frac{1}{N} \Sigma_n r_{ni}`$
- Jensen's inequality: $`\log L(\theta) = \Sigma_n \log \Sigma_i r_{ni} \frac{\eta_i f(x_n | \theta_i)}{r_{ni}} \ge \Sigma_n \Sigma_i r_{ni} \log \frac{\eta_i f(x_n | \theta_i)}{r_{ni}}`$
- The EM algorithm is a lot like gradient ascent in that it iteratively improves (moves toward a maxima)

### EM for transcript abundances

- Start with a distribution that makes every transcript possible
- Apply EM repeatedly until $`\eta`$ stops changing
  - Usually a stopping condition is chosen rather than waiting for $`\eta`$ to stop changing (i.e. a threshold)
- $`r_{ni}`$ is fragment n's responsibility for transcript i, meaning the chance it came from $`t_i`$ given the current $`\eta`$
- Grouping by type: Fragments have the same type if they map to the same transcript (equivalence classes, or the numbe rof fragments that are equivalent under an equivalence relation)
- In practice, sample sizes are massive, and the EM algorithm becomes computationally burdensome
  - Grouping fragments allows the E-step to run once per group instead of on each alignment
  - E + M: $`\eta_i^{(t+1)} = \frac{1}{N}\Sigma_q N_q * \frac{\eta_i^{}(t) w_{qi}}{\Sigma_{k \in q}} \eta_k^{(t)}w_{qk}`$ runs over classes, weighted by their counts
  - Usually there are two or more orders of magnitude less classes than fragments
