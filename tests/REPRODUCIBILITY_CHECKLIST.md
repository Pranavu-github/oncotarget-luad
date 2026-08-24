# Reproducibility Validation Checklist

Use this checklist after running `notebooks/oncotarget_luad_end_to_end.ipynb` in
a fresh environment.

## Environment

- Dependencies installed from `requirements.txt`.
- No credentials are stored in source files.
- `GROQ_API_KEY` is configured only as an environment variable or platform secret
  when testing LLM explanations.

## Data and Graph

- Open Targets returns 100 unique target associations for `MONDO_0005061`.
- Graph contains 1 disease node and 100 target nodes.
- Disease-target edge count is 100.
- STRING edges are bidirectional and contain no self-loops.
- Validated run had 758 directed STRING edges.

## Features

- Mutation denominator uses mutation-profiled samples.
- Mutation numerator counts unique sample-gene pairs.
- CNA denominator uses CNA-profiled samples.
- Amplification uses GISTIC `+2`.
- Deep deletion uses GISTIC `-2`.
- Expression change is tumour mean log2 minus normal mean log2.
- Alias resolution retains all 100 target rows.

## Leakage Controls

- Open Targets score is not in `target.x`.
- Split sizes are 70 train, 15 validation, and 15 test.
- Split seed is `42`.
- Final scaler is fitted on train targets only.
- Test labels are used only for final evaluation.

## Expected Metrics

Compare `comparison_df.round(4)` with:

| Model | MAE | RMSE | Spearman | Precision@5 |
|---|---:|---:|---:|---:|
| NGS-only MLP | 0.0811 | 0.1095 | 0.2071 | 0.40 |
| GraphSAGE | 0.0660 | 0.0931 | 0.6679 | 0.60 |

If public APIs or package versions have drifted, document the date, package
versions, data counts, and changed metrics before publishing.

## Service Smoke Tests

- `score_target("EGFR")` returns a score object.
- `find_neighbors("EGFR", 3)` returns neighbours.
- Unknown target scoring returns a controlled error.
- FastAPI `/health` returns `200`.
- MCP tools register if the installed SDK supports the import path.
- `explain_target("EGFR")` is tested only with an external secret configured.
