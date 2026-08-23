# Solver and Analysis

## Supported Elements and Integration

The current 2D element families are:

| Family | Typical use | Notes |
| --- | --- | --- |
| `TRI3` | simple triangular meshes | linear triangle |
| `TRI6` | higher-order triangular meshes | quadratic triangle |
| `QUAD4` | general structured or unstructured meshes | bilinear quadrilateral |
| `QUAD8` | higher-order quadrilateral meshes | quadratic quadrilateral |

Supported integration choices include `FULL`, `SRI`, and `B-bar`. The material model, integration rule, mesh quality, and load path must be considered together when comparing results.

## Analysis Paths

GeoFEM contains paths for:

- small-deformation plane-strain static and nonlinear analysis
- large-deformation incremental analysis
- elastic and plastic constitutive response
- strength-reduction analysis (SRM/FOS)
- consolidation and u-p coupling
- axisymmetric analysis
- dynamic Newmark analysis
- Riks, MPC/Lagrange, and interface workflows
- geostatic/K0 loading, excavation, and element death workflows

Not every material, element, integration rule, and analysis type has the same implementation or validation coverage. Confirm the selected path in the generated summary and log before interpreting a result.

## Materials and Constitutive Diagnostics

Elastic paths are available alongside Drucker-Prager and Mohr-Coulomb plastic paths. Mohr-Coulomb processing may use optimized Numba kernels, active-set updates, regularized projection, or a Python fallback depending on the state and supported combination.

The result diagnostics should be treated as part of the numerical result. In particular, inspect:

- convergence status and failure class
- residual norms and residual reduction
- Newton iterations, cutbacks, and line-search reductions
- plastic ratio and equivalent plastic strain statistics
- material fallback and regularization counters
- minimum element Jacobian determinant and displacement increments

## Output Contract

Representative outputs are:

- `summary.json`: stage status, FOS summary, output policy, and performance fields
- `analysis_log.json` or `analysis_log.csv`: structured solver events, SRM trials, and failure diagnostics
- `run.log`: readable progress
- CSV files: displacement, stress, reaction, integration-point, and plasticity tables where enabled
- VTK files: visualization results where enabled
- HTML/PDF reports: deferred or explicit report products

The output directory is part of the reproducibility record. Keep the input YAML and a copy of the commit/environment metadata beside important results.

## Reading Results

Do not extract only the final scalar FOS from `summary.json`. Compare the FOS with its stable/failed bracket, `factor_tol`, confidence/status fields, failure evidence, and the trial diagnostics in `analysis_log`.

For a non-SRM analysis, review stage convergence, load progression, mesh quality, reaction balance, displacement magnitude, and the selected constitutive path. For a coupled analysis, also inspect pressure variables, coupling residuals, time-step or increment progression, and boundary flux conditions.

## Scope Boundary

The project is centered on 2D geotechnical analysis. It does not claim 3D capability, complete commercial-software compatibility, or automatic reproduction of every published benchmark. A result that is numerically converged may still require engineering review.
