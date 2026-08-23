# Development and Versioning

## Branches and Baseline

- Public source branch: `master`
- Current baseline: `v0.1.0`
- Baseline commit: `dc7249e18e7fb4e7730f9282bdce590a43727fca`
- Wiki repository: `https://github.com/tak063495-prog/GeO_FEM.wiki.git`

The source repository and Wiki are separate Git repositories. Changes to one do not automatically update the other.

## Clone and Pull

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.git
cd GeO_FEM
git switch master
git pull --ff-only origin master
```

The remote can be named `GeOFEM` when that makes local workflows clearer:

```powershell
git remote rename origin GeOFEM
git pull --ff-only GeOFEM master
```

Clone the Wiki separately when editing documentation:

```powershell
git clone https://github.com/tak063495-prog/GeO_FEM.wiki.git
cd GeO_FEM.wiki
git pull --ff-only origin master
```

## Change Workflow

1. Create a focused branch from `master`.
2. State the user-visible, numerical, or performance objective.
3. Make the smallest coherent change.
4. Update tests and documentation together with the behavior change.
5. Run targeted tests; run the full suite when solver, GUI, output, input contracts, or public APIs are affected.
6. For performance work, record cold/warm, solver/post/I/O, worker, and thread measurements.
7. For numerical or SRM work, record the bracket, tolerance, residuals, iteration counts, fallback evidence, and failure class.
8. Review `git diff --check`, the staged file list, and generated-file exclusions.
9. Commit with a message that describes the effect, then push for review.

## Tests and Evidence

The minimum full-suite command is:

```powershell
python -W error::ResourceWarning -m unittest discover -s tests -p "test_*.py" -v
```

Keep large Case outputs outside source commits. A result archive should include the YAML, commit, environment, summary, analysis log, run log, and any relevant CSV/VTK/report outputs.

## Versioning and Releases

For a release:

1. update the package version in `geofem_app/__init__.py`
2. update `CHANGELOG.md`
3. run the relevant regression and packaging checks
4. create a matching `vX.Y.Z` tag
5. publish executable builds and large result archives as GitHub Release assets

Do not commit virtual environments, `build/`, `dist/`, run directories, credentials, or generated temporary output. The MIT license is in `LICENSE`; dependency and external-tool licenses remain applicable.

## Failure Classification

Record the state explicitly:

- `fixed`: corrected and covered by regression evidence
- `mitigated`: improved, but real-case or environment coverage remains
- `open`: specification, numerical, or reproducibility work remains
- `blocked`: external data, access, or specification prevents progress

Historical lessons are kept in the repository [development failure archive](https://github.com/tak063495-prog/GeO_FEM/tree/master/development_history_failures_20260821). Do not silently delete an unresolved limitation from the record.

## Community and Security

Use the repository [CONTRIBUTING.md](https://github.com/tak063495-prog/GeO_FEM/blob/master/CONTRIBUTING.md) for pull requests, [SECURITY.md](https://github.com/tak063495-prog/GeO_FEM/blob/master/SECURITY.md) for vulnerabilities, and [CITATION.cff](https://github.com/tak063495-prog/GeO_FEM/blob/master/CITATION.cff) when citing the software.
