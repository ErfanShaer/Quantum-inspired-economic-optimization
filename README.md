# Quantum-inspired-economic-optimization
Quantum-inspired optimization using Batched Line Search and Evolutionary Selection (BLS-ES), Matrix Product States, and variational inference.
# Quantum-Inspired Economic Optimization

**Author:** Erfan Shaer  
**Language:** Julia  
**Status:** Research prototype; manuscript in preparation.

This repository contains an experimental implementation combining a Matrix Product State (MPS)-parameterized variational distribution with a Batched Line Search and Evolutionary Selection (BLS-ES) optimizer. It also runs BFGS and XNES benchmark routines against the same synthetic objective.

The current experiment uses a 36-dimensional synthetic log-posterior with two groups of coordinates:

- Coordinates 1–8 have relatively concentrated distributions.
- Coordinates 9–36 have broader, heavy-tailed distributions.

The script reports the best objective values, elapsed times, posterior-mean estimates, and diagnostic plots.

## Repository layout

```text
quantum-inspired-economic-optimization/
├── .github/
│   └── workflows/
│       └── julia-ci.yml
├── results/
│   └── .gitkeep
├── scripts/
│   └── run_experiment.jl
├── .gitignore
├── Project.toml
└── README.md
```

## Requirements

- Julia 1.9 or later
- Internet access for the first dependency installation
- A working graphics backend supported by `Plots.jl`

## Run the experiment

From the repository root:

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. scripts/run_experiment.jl
```

The script writes its diagnostic figure to:

```text
results/mps_result_improved.png
```

The experiment is computationally nontrivial. The default configuration evaluates a population over multiple generations and also runs two benchmark optimizers. For a quick local check, reduce `generations`, `popsize`, `n_elbo_samples`, and `max_evals` in the experiment configuration near the end of `scripts/run_experiment.jl`.

## Methods represented in the implementation

### MPS parameterization

The script represents a variational parameter vector as a sequence of rank-3 MPS tensors. The bond dimension controls the size of the internal tensor indices. A helper converts between the tensor representation and a flattened optimization vector.

### Variational objective

The code constructs a Gaussian approximation from the MPS tensors and estimates an evidence lower bound (ELBO) using Monte Carlo samples. The synthetic log-posterior is used as the target density.

### BLS-ES

The optimizer uses a population of candidate MPS parameter vectors. At each generation it samples a sparse coordinate direction, performs a one-dimensional search, selects candidates according to changes in objective value, and applies mutation to lower-performing candidates. It also includes a cosine mutation schedule and restart logic.

### Benchmarks

The script includes an L-BFGS implementation through `Optim.jl` and an XNES implementation through `BlackBoxOptim.jl`.

## Important scientific and implementation limitations

This repository is an experimental research implementation, not a validated reproduction of a published result. In particular:

1. The MPS-to-Gaussian mapping is a heuristic construction. The local tensor norms and singular values used in the code should not be interpreted as a generally derived reduced density matrix or a rigorously established posterior covariance.
2. The objective uses Monte Carlo sampling and adds noise to the synthetic log-posterior. The current benchmark calls therefore do not compare optimizers under a fully controlled common random-number protocol.
3. The evaluation counter is an approximation in parts of the line-search implementation. Do not use it as evidence for an exact function-evaluation reduction.
4. The sinusoidal line-search model is an approximation to the objective along a search direction. Its fit quality should be tested against direct evaluations before making claims about its reliability.
5. The reported synthetic experiment does not by itself establish performance on real DSGE calibration, tax-policy optimization, or empirical macroeconomic data.

Before using numerical comparisons in a paper, the optimizer should be tested on deterministic objectives and standard benchmark functions, objective evaluations should be counted exactly, and all methods should use comparable evaluation budgets and random seeds. The MPS parameterization and its induced covariance should also be justified mathematically and tested independently.

## Reproducibility

The script sets a fixed random seed at startup. Because several optimization routines consume random numbers and the objective itself is stochastic, exact numerical output can still depend on package versions, execution environment, and changes to the code.

For a reproducible research release, commit a Julia `Manifest.toml` generated in the target environment:

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'
git add Manifest.toml
git commit -m "Add Julia environment manifest"
```

## Current scope

The current code is a synthetic proof-of-concept. The repository does not yet include real economic datasets, calibrated DSGE models, empirical policy experiments, or an independently validated comparison against established optimizers.

## Contact

For academic correspondence, use the email address listed on the author's CV.
