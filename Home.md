# GeoFEM 2D Wiki

GeoFEM is a 2D geotechnical finite-element solver with a PySide6 GUI and a command-line interface. This Wiki is the English documentation hub for the current `v0.1.0` baseline.

The repository is an active engineering and research project. It is useful for reproducible numerical experiments and workflow development, but it does not claim commercial solver parity or automatic agreement with published FOS values.

## Start Here

- [[Getting Started]]: install dependencies and run the first small analysis
- [[Solver and Analysis]]: supported elements, materials, analysis paths, and outputs
- [[SRM and FOS]]: strength reduction, adaptive search, failure evidence, and FOS review
- [[Validation and Limitations]]: regression checks, reproducibility, and known scope limits
- [[Performance and GUI]]: timing methodology, solver acceleration, and large-mesh GUI behavior
- [[Development and Versioning]]: branches, testing, releases, and contribution workflow

## Current Baseline

- Version: `v0.1.0`
- Public source branch: `master`
- Baseline commit: `dc7249e18e7fb4e7730f9282bdce590a43727fca`
- Source repository: [GeO_FEM](https://github.com/tak063495-prog/GeO_FEM)
- English source README: [README.md](https://github.com/tak063495-prog/GeO_FEM/blob/master/README.md)
- Japanese source README: [README.ja.md](https://github.com/tak063495-prog/GeO_FEM/blob/master/README.ja.md)

## Accuracy Rule

`converged=true` means that the configured numerical iteration converged. It is not, by itself, proof that an engineering FOS is correct. Always review the stable/failed bracket, `factor_tol`, failure class, residual diagnostics, material fallback or regularization evidence, mesh quality, boundary conditions, load path, and failure definition together.

For every important result, preserve the YAML, commit, dependency versions, worker and thread policy, `summary.json`, `analysis_log`, and the relevant output files.

## Project Documents

- [Changelog](https://github.com/tak063495-prog/GeO_FEM/blob/master/CHANGELOG.md)
- [Contribution guide](https://github.com/tak063495-prog/GeO_FEM/blob/master/CONTRIBUTING.md)
- [Security policy](https://github.com/tak063495-prog/GeO_FEM/blob/master/SECURITY.md)
- [Citation metadata](https://github.com/tak063495-prog/GeO_FEM/blob/master/CITATION.cff)
- [Case1-4 YAML files](https://github.com/tak063495-prog/GeO_FEM/tree/master/examples)
- [Development failure archive](https://github.com/tak063495-prog/GeO_FEM/tree/master/development_history_failures_20260821)

The repository also contains detailed Japanese engineering notes under `docs/` and a Japanese README for local users.
