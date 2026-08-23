# SRM and FOS

## What SRM Computes

The strength-reduction method reduces soil strength parameters by a factor and searches for the boundary between stable and failed solutions. The result is an estimated factor of safety (FOS), together with the stable factor, failed factor, bracket, tolerance, and diagnostic evidence.

The exact numerical result depends on the material definition, mesh, boundary conditions, load staging, constitutive integration, convergence policy, and failure definition. A published reference value is a comparison target, not an automatic correctness criterion.

## Search Policies

- `auto`: select a search strategy using trial diagnostics and configured policy
- `adaptive_bracket`: perform a coarse exploration, then narrow the stable/failed interval
- `bisection`: repeatedly halve an established bracket
- `lookahead`: execute candidate trials in parallel while preserving decision order
- `strict confirmation`: recompute or verify the final interval using a tighter tolerance and stricter evidence

The accepted result is based on the configured decision order, not on whichever parallel trial finishes first. Keep `preserve_decision_order=true` when reproducibility and comparable FOS decisions matter.

## Interpreting Trial Status

A failed trial is not automatically a physical collapse. Distinguish at least:

- physical failure evidence
- numerical non-convergence
- a suspect trial requiring strict confirmation
- user interruption or cooperative cancellation
- a speculative lookahead trial that was never needed for the final decision

The following indicators should be reviewed together:

| Indicator | Interpretation |
| --- | --- |
| `plastic_ratio` and its change | spread of the plastic zone |
| equivalent plastic strain statistics | local concentration versus broadening |
| yielded count and connected cluster | possible slip-surface continuity |
| cluster boundary span | whether the plastic path reaches a relevant boundary |
| `last_accepted_load_factor` | how far a failed trial progressed |
| accepted increments, cutbacks, final step size | increment-control difficulty |
| Newton and line-search counters | iterative difficulty |
| residual norm and reduction ratio | approaching convergence versus divergence |
| `min_det_j` | mesh distortion or geometric failure |
| displacement and increment norms | sudden kinematic change |
| internal/external work ratio | force or energy balance evidence |

No single indicator is a universal failure criterion. `plastic_ratio` is useful context, but it must not be used alone to declare collapse.

## Confidence and Fallback Evidence

Treat the following statuses as requiring additional review:

- `factor_of_safety_status=material_fallback_evidence`
- `factor_of_safety_confidence=limited`
- `material_fallback_verification_required=true`

Regularization and fallback can be valuable numerical safeguards, but they may change the constitutive path near failure. Record their counts and locations when available. A strict confirmation run should use the same YAML, commit, environment, and relevant worker/thread policy as the exploratory run.

## Recommended Procedure

1. Run `auto` or `adaptive_bracket` over a broad enough range.
2. Inspect the accepted trial sequence and stable/failed bracket.
3. Review the failure diagnostics rather than relying on `converged` alone.
4. Run strict confirmation with the same input and a documented `factor_tol`.
5. Compare fallback, regularization, residual, mesh-quality, and displacement evidence.
6. Report FOS, bracket, tolerance, confidence/status, failure class, and runtime together.

## Reproducibility Checklist

Save the exact YAML, commit, Python and dependency versions, CPU/memory information, BLAS/Numba thread settings, SRM worker policy, output directory, `summary.json`, `analysis_log`, and the final run log. Parallel execution changes elapsed time and can change speculative completion order, so compare the accepted decision sequence as well as wall-clock time.
