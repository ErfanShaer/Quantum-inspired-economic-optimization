[README.md](https://github.com/user-attachments/files/36217037/README.md)
# BLS-ES on flat posteriors

Julia experiments with Batched Line Search with Evolutionary Selection (BLS-ES), a gradient-free optimizer borrowed from variational quantum algorithms, applied to weakly identified posteriors of the kind found in macroeconomic models.

Both test problems are synthetic. Nothing here estimates a DSGE model on data.

## Contents

| Path | What it does |
|---|---|
| `experiments/synthetic_benchmark.jl` | 36-parameter two-mode posterior with flat directions. Compares BLS-ES, Nelder-Mead and differential evolution. |
| `experiments/mps_variational.jl` | Gaussian variational approximation whose mean and covariance are built from a matrix product state. Compares BLS-ES, L-BFGS and XNES. |
| `results/` | Output of the two scripts. |

## Running

Julia 1.10 or newer. From the repository root:

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. experiments/synthetic_benchmark.jl
julia --project=. experiments/mps_variational.jl
```

The second script is slow, mostly in the L-BFGS and XNES baselines.

## Results

### Synthetic benchmark

Medians over 10 random starts, 50,000 evaluations each. Lower is better.

| Method | Objective | Distance to true mode |
|---|---|---|
| BLS-ES | 0.66 | 4.19 |
| Nelder-Mead | 4.05 | 6.90 |
| Differential evolution | 8.08 | 24.92 |

The baselines are short implementations with default-style settings and were not tuned.

### MPS variational inference

![MPS experiment](results/mps_variational.png)

The best ELBO (up to an additive constant) is about -91.5 for BLS-ES, -91.35 for XNES and -94.0 for L-BFGS. XNES does slightly better than BLS-ES here. L-BFGS uses finite differences on a noisy objective, which puts it at a disadvantage.

## Limitations

- In the MPS script, the variance floor is set separately for sharp and flat dimensions, so most of the variance pattern in the figure is built in.
- The variational mean is restricted to [0.5, 1.5], close to where the true values were drawn. The mean absolute error on the sharp dimensions (about 0.14) is only a little better than guessing 1.0 everywhere.
- The map from MPS tensors to a Gaussian is a heuristic. It is not a Born machine or an exact MPS marginal.
- The line search in the MPS script maps the fitted angle back to the search interval incorrectly. It still keeps the best of the evaluated points, but it is not the exact sinusoidal step.
- The reported ELBO is the maximum over noisy Monte Carlo estimates, so it is biased upward.

## License

MIT
