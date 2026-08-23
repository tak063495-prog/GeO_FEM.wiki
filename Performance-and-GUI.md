# Performance and GUI

## Measurement Rules

Separate these components in every meaningful benchmark:

- process startup and Numba/BLAS warmup
- solver stage elapsed time
- element assembly
- linear solve
- postprocess and state commit
- report generation and file I/O
- SRM trial scheduling and worker overhead
- total wall-clock time

Report mesh size, element/integration rule, material, analysis path, CPU and memory, Python/dependency versions, worker count, thread settings, and whether the run was cold or warm.

An optimization is not automatically behavior-preserving. If FOS bracket, accepted trial order, residuals, iteration counts, fallback counts, or output fields change, validate it as a numerical algorithm change rather than a timing-only change.

## Solver Acceleration Areas

The implementation has progressively added:

- factor-shared mesh, constraints, free DOFs, sparse patterns, loads, and MPC caches
- step caches for small and large deformation, consolidation, u-p, axisymmetric, and dynamic paths
- sparse direct-fill and reduced-matrix reuse
- combined internal-force and tangent assembly where supported
- array-backed plastic state and initial-stress paths
- batch and Numba kernels for QUAD4, QUAD8, TRI, pressure, Biot, and mass paths
- Mohr-Coulomb regularized projection and active-set updates
- lightweight non-adopted SRM trial postprocessing
- adaptive brackets, lookahead, cancellation, and automatic worker policies

These optimizations have different coverage by element, material, integration rule, and analysis path. Benchmark the actual path used by the target case.

## SRM Benchmarking

For SRM, compare:

1. number of trials actually solved
2. accepted decision order versus speculative lookahead completion
3. stable/failed bracket and `factor_tol`
4. strict confirmation status and fallback evidence
5. solver/post/I/O time per trial
6. total wall-clock time and peak memory

Do not claim a speedup from reducing trials if the bracket or failure evidence became less reliable. Do not compare concurrent Case runs with isolated runs without showing the resource contention.

## Large-Mesh GUI Behavior

The GUI is designed to keep the event loop responsive around expensive model and result operations:

- preview updates are debounced and can reuse a settings hash
- model/preflight diagnostics are reused when the relevant input has not changed
- large meshes use display-quality policies and lower-detail rendering paths
- result tables use model/view paging instead of creating every table item at once
- result values are scanned selectively for contour/display needs
- HTML, PDF, and detailed result views are generated when requested
- the result screen prioritizes the decision summary and opens detailed data on demand
- long analysis disables navigation actions and keeps cooperative cancellation available

## Practical GUI Checks

Check at minimum:

- small, medium, and large meshes
- preview edits made in quick succession
- empty, partial, successful, failed, and cancelled results
- narrow and wide window sizes
- opening and closing a report while a result view is visible
- selecting a result row and switching pages
- cancellation during an SRM lookahead or long trial

Watchdog event-loop delay, memory growth, repaint frequency, and time to first useful result. A faster solver that blocks the GUI or creates an unbounded result table is not a successful end-to-end optimization.
