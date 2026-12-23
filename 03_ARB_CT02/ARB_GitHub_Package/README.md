# Adaptive Risk Budgeting (ARB) Reproducibility Package

This repository packages the code, canonical five-seed run, and reproducibility
report for:

**Adaptive Risk Budgeting for Efficient Deep Learning-Based Intrusion Detection in High-Traffic Networks.**

## Recommended entry point

Run:

`notebooks/ARB_Canonical_PB37_V01.ipynb`

The canonical notebook fixes the stale-function and test-tuning problems found in
the historical conference notebook.

## Repository structure

- `notebooks/ARB_Canonical_PB37_V01.ipynb`: canonical implementation.
- `notebooks/legacy/`: historical conference notebook retained for traceability.
- `notebooks/extensions/`: UNSW and ToN-IoT extensions.
- `results/canonical/`: five-seed outputs, environment, preprocessing and figure.
- `docs/PB37_3_ARB_Audit_V02.xlsx`: reproducibility audit.
- `DATA.md`: dataset requirements.
- `REPRODUCIBILITY_REPORT.md`: interpretation and claim boundaries.

## Canonical protocol

- Dataset: official UNSW-NB15 training and testing files.
- Split seed: 42.
- Model seeds: 11, 22, 33, 42 and 55.
- Hyperparameter selection: validation only.
- Official test used once after parameters are frozen.
- Dynamic batch sizes: 256, 1024, 4096, 512, 2048 and 8192.
- Latency cap: disabled.
- Run ID: `20260719_070721`.

## Canonical result

ARB achieved:

- recall: `0.964070 ± 0.000690`;
- macro-F1: `0.912618 ± 0.000170`;
- inference ratio: `0.599619 ± 0.000175`.

The result supports adaptive allocation with high retained recall. It does not
support a claim of universal superiority over threshold-based selection.

## Publication status

The conference paper was accepted at IEEE TENSYMP 2026. Add the final DOI and
publisher citation after proceedings publication.

The publisher PDF is intentionally omitted.

## License

See `LICENSE_NOTICE.md`.
