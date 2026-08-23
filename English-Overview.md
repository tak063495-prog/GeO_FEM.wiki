# GeoFEM 2D: English Overview

GeoFEM is a 2D geotechnical finite-element solver with a PySide6 GUI and a command-line interface. The project covers plane-strain static and nonlinear analysis, elastic/plastic materials, strength-reduction analysis (SRM/FOS), consolidation and u-p coupling, large deformation, axisymmetric, dynamic, Riks, MPC/Lagrange, and interface workflows.

## Start Here

1. Read the [English README](https://github.com/tak063495-prog/GeO_FEM/blob/master/README.md).
2. Install the dependencies described in the [installation guide](https://github.com/tak063495-prog/GeO_FEM/blob/master/docs/INSTALL_STARTUP_JA.md).
3. Run a small example before starting a large SRM case.
4. Preserve the YAML, commit, environment, worker policy, stable/failed bracket, and `analysis_log` with every engineering result.

Use the Wiki navigation for the full English documentation path:

- [[Getting Started]] for setup and first runs
- [[Solver and Analysis]] for supported paths and output contracts
- [[SRM and FOS]] for factor search and failure evidence
- [[Validation and Limitations]] for regression and scope
- [[Performance and GUI]] for timing and large-mesh behavior
- [[Development and Versioning]] for source and release workflow

## Accuracy and FOS

`converged=true` means that the numerical iteration met the configured convergence condition. It does not independently validate an engineering FOS. Review the stable/failed bracket, `factor_tol`, failure class, fallback or regularization evidence, residual diagnostics, mesh quality, boundary conditions, load path, and failure definition together.

Published reference values are not guaranteed to match. Differences may come from mesh, constitutive integration, regularization, boundary conditions, load staging, convergence policy, or the definition of failure. Use the [Validation and Limitations](Validation-and-Limitations) page for the current scope.

## Performance and Reproducibility

SRM performance depends strongly on mesh size, factor search policy, worker count, BLAS/Numba warmup, and CPU/memory contention. Compare cold and warm runs separately, record solver/post/I/O timings, and do not claim a speedup without checking numerical diagnostics.

## Development

Use `master` as the source branch. See the repository [contribution guide](https://github.com/tak063495-prog/GeO_FEM/blob/master/CONTRIBUTING.md), [security policy](https://github.com/tak063495-prog/GeO_FEM/blob/master/SECURITY.md), [changelog](https://github.com/tak063495-prog/GeO_FEM/blob/master/CHANGELOG.md), and [citation metadata](https://github.com/tak063495-prog/GeO_FEM/blob/master/CITATION.cff).

## Language Policy

English is the primary public documentation language for the repository and Wiki. Japanese translations and detailed engineering notes remain available in the source repository because the project was developed and validated primarily in Japanese. When a translation differs, the English README and the current source/Wiki page define the public workflow; numerical details should always be checked against the YAML and logs.

## Reproducibility Minimum

For a result that another engineer should be able to review, retain:

- exact YAML and mesh inputs
- source commit and package version
- Python and numerical dependency versions
- CPU, memory, BLAS/Numba thread settings, and SRM worker policy
- `summary.json`, `analysis_log`, and `run.log`
- stable/failed FOS bracket, `factor_tol`, confidence/status, and failure class
- relevant CSV, VTK, HTML, or PDF outputs

This record is more important than a single final scalar, especially when a trial uses regularization, fallback, speculative lookahead, or a non-default convergence policy.
