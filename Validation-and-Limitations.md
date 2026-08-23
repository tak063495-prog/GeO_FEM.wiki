# Validation and Limitations

## Regression Suite

Run the full Python regression suite from the repository root:

```powershell
python -W error::ResourceWarning -m unittest discover -s tests -p "test_*.py" -v
```

Also run the standard checks when the environment or packaging changes:

```powershell
python -m geofem_app.cli doctor --out runs\startup_check
python -m geofem_app.cli api-contracts --out runs\api_contracts
python -m geofem_app.cli benchmarks --out runs\geofem_standard_benchmarks
```

Targeted tests are appropriate for a narrow change. Solver, GUI, output, input-contract, or public API changes should trigger a broader regression review. Record the exact commands and commit in the change or result archive.

## Case1-4 Comparison Protocol

When comparing the SRM examples, hold these constant:

- Git commit or tag
- YAML input and mesh
- Python, NumPy, SciPy, Numba, and PySide6 versions
- BLAS/Numba thread settings
- SRM worker policy and worker count
- output/report policy
- boundary conditions, materials, load staging, and failure definition

Separate cold start, warmup, solver, postprocess, report/I/O, and total elapsed time. If cases run concurrently, individual elapsed time includes CPU and memory contention and is not equivalent to a single-case benchmark.

For FOS, report the final value with the stable/failed bracket and `factor_tol`. A bracket outside a published value is a signal for investigation, not proof that the code or paper is wrong.

## Numerical Review Checklist

For every important result, review:

- stage and trial convergence
- residual norms and reduction ratios
- Newton iterations, cutbacks, and line-search reductions
- plastic ratio, equivalent plastic strain, and cluster continuity
- fallback and regularization evidence
- minimum Jacobian determinant and displacement increments
- reaction or work balance
- mesh quality, boundary conditions, and load path

## Known Limitations

- The implementation is centered on 2D geotechnical workflows; 3D capability is outside the current scope.
- Complete compatibility with commercial GeoFEAS/VGFlow workflows is not claimed.
- Matching a published value is not automatically guaranteed because the mesh, constitutive update, staging, boundaries, and failure definition may differ.
- FOS results involving constitutive fallback or regularization require additional confirmation.
- Large-mesh GUI responsiveness depends on the machine, display backend, mesh complexity, and result size.
- PyInstaller distributions and external conversion tools have platform and dependency constraints.
- Native DWG decoding is not provided; the documented external conversion policy applies.

## Reporting a Problem

Use the repository Issue forms for reproducible bugs and feature requests. Remove confidential inputs and credentials. Include the OS, Python/dependency versions, commit, YAML or minimized input, command, expected behavior, actual behavior, and the relevant log or summary fields.

For security-sensitive issues, follow the repository [Security Policy](https://github.com/tak063495-prog/GeO_FEM/blob/master/SECURITY.md) instead of posting details publicly.

The repository also contains the [development failure archive](https://github.com/tak063495-prog/GeO_FEM/tree/master/development_history_failures_20260821) for historical lessons and known failure classes.
