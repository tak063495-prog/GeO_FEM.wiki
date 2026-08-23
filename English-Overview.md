# GeoFEM 2D: English Overview

GeoFEM is a 2D geotechnical finite-element solver with a PySide6 GUI and a command-line interface. The project covers plane-strain static and nonlinear analysis, elastic/plastic materials, strength-reduction analysis (SRM/FOS), consolidation and u-p coupling, large deformation, axisymmetric, dynamic, Riks, MPC/Lagrange, and interface workflows.

## Start Here

1. Read the [English README](https://github.com/tak063495-prog/GeO_FEM/blob/master/README.md).
2. Install the dependencies described in the [installation guide](https://github.com/tak063495-prog/GeO_FEM/blob/master/docs/INSTALL_STARTUP_JA.md).
3. Run a small example before starting a large SRM case.
4. Preserve the YAML, commit, environment, worker policy, stable/failed bracket, and `analysis_log` with every engineering result.

## Accuracy and FOS

`converged=true` means that the numerical iteration met the configured convergence condition. It does not independently validate an engineering FOS. Review the stable/failed bracket, `factor_tol`, failure class, fallback or regularization evidence, residual diagnostics, mesh quality, boundary conditions, load path, and failure definition together.

Published reference values are not guaranteed to match. Differences may come from mesh, constitutive integration, regularization, boundary conditions, load staging, convergence policy, or the definition of failure. Use the [Validation and Limitations](Validation-and-Limitations) page for the current scope.

## Performance and Reproducibility

SRM performance depends strongly on mesh size, factor search policy, worker count, BLAS/Numba warmup, and CPU/memory contention. Compare cold and warm runs separately, record solver/post/I/O timings, and do not claim a speedup without checking numerical diagnostics.

## Development

Use `master` as the source branch. See the repository [contribution guide](https://github.com/tak063495-prog/GeO_FEM/blob/master/CONTRIBUTING.md), [security policy](https://github.com/tak063495-prog/GeO_FEM/blob/master/SECURITY.md), [changelog](https://github.com/tak063495-prog/GeO_FEM/blob/master/CHANGELOG.md), and [citation metadata](https://github.com/tak063495-prog/GeO_FEM/blob/master/CITATION.cff).

The detailed Wiki pages are currently maintained primarily in Japanese. Use this page and the English repository README as the public English entry points.
