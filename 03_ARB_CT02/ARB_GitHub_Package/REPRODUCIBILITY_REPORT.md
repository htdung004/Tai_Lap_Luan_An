# ARB reproducibility report

## Why a canonical notebook is provided

The historical conference notebook contained:

1. multiple definitions of `compute_Bt_arb`;
2. a final tuple return that was incompatible with the caller;
3. a tuning cell that evaluated candidate parameters on the official test set;
4. implementation parameters that did not consistently match the paper formula.

The canonical notebook resolves these issues.

## Verified canonical run

- Run ID: `20260719_070721`.
- Validation-only tuning: yes.
- Test used for tuning: no.
- Five model seeds: 11, 22, 33, 42 and 55.
- Input hashes and environment recorded.
- Batch-level budgets and selected parameters recorded.
- No batch hit the 5% lower or 70% upper budget bound.
- Budget ratio varied from approximately 0.5664 to 0.6250.
- Correlation between attack prevalence and allocated budget: approximately 0.7425.

## Scientific interpretation

ARB and threshold-based selection used almost identical average inference ratios.
ARB had slightly higher recall, while threshold-based selection had slightly
better macro-F1 and FPR. The defensible claim is adaptive allocation with high
retained recall, not universal dominance.

## Latency note

Reported canonical latency is an estimated component cost. It is not an
end-to-end wall-clock measurement.
