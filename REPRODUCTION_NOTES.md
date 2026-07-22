# Reproduction Notes

This branch preserves the authors' algorithmic pipeline while adding the minimum
execution fixes needed for local Linux reproduction.

## Environment

- Python stages run in the committed `dev` container.
- MATLAB stages run with local licensed MATLAB. The repository documents MATLAB
  R2020a; this workstation currently uses MATLAB R2026a.

## Deviations From Authors' Original Repository

- Added Git ignores for highD data and generated pipeline outputs so licensed
  datasets and large artifacts are not committed.
- Added optional `SCENARIO_SMOKE_LIMIT` support in `script_high_D_scenario.m`
  for tiny preprocessing smoke tests. When unset, the full run keeps the
  authors' original `scenario_following(1:1000)` behavior.
- Replaced Windows-only path construction with portable path construction where
  needed for Linux execution.
- Adjusted CNN feature output locations so Python writes to the `Train`,
  `Calib`, and `Test` folders consumed by the MATLAB RF/EVT scripts.
- Aligned the final Python statistics script with the threshold folders created
  by the MATLAB EVT script and included all five repeated runs.

These changes are intended as orchestration and portability fixes. They do not
intentionally change the CNN architecture, Random Forest parameters, EVT
thresholds, data splits, labels, seeds, or evaluation metric.
