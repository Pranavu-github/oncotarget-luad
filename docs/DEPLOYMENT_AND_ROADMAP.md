# Deployment and Upgrade Roadmap

## Current MVP Capabilities

- Notebook-first end-to-end pipeline.
- Public data retrieval from Open Targets, STRING, cBioPortal, and UCSC Xena.
- Heterogeneous graph with disease and target nodes.
- Four NGS features attached to target nodes.
- Leakage-safe train-only final scaler.
- Fixed train/validation/test split.
- GraphSAGE and NGS-only MLP baseline.
- Test metrics and target ranking.
- Deterministic GraphRAG retrieval.
- Guarded LLM evidence synthesis through Groq.
- FastAPI routes and MCP tools demonstrated in the notebook.

## Immediate Engineering Improvements

- Pin and test exact dependency versions.
- Save versioned small artifacts from a fresh controlled run.
- Add automated notebook smoke execution in CI.
- Move service code into importable modules after the notebook MVP is reviewed.
- Add structured config for artifact paths, provider model IDs, and timeouts.
- Add clear error messages for unavailable public APIs.
- Avoid saving raw mutation/CNA tables by default.

## Scientific Validation Improvements

- Repeat the fixed experiment across multiple seeds.
- Report mean, standard deviation, and confidence intervals.
- Add linear and naive baselines.
- Evaluate calibration and ranking stability.
- Add temporal or evidence-source holdouts where feasible.
- Validate top-ranked hypotheses against independent cohorts or curated evidence.

## Broader Candidate Universe

- Move beyond top 100 known Open Targets associations.
- Include a broader human target universe.
- Treat unknown disease-target relationships as unlabeled, not automatically
  negative.
- Evaluate recovery of known targets and ranking of lower-evidence candidates.

## Inductive and Link-Prediction Discovery

- Hold out complete target nodes, disease-target edges, or later evidence.
- Compare transductive node-label regression with link prediction.
- Add relation-aware GNN variants when multiple edge types become model inputs.
- Use edge confidence explicitly instead of filtering only.
- Add uncertainty and out-of-distribution warnings.

## DepMap and Synthetic-Lethality Hypotheses

- Add DepMap dependency evidence where licensing permits.
- Represent genotype-context dependency explicitly.
- Add `synthetic_lethal_with` as a separate relationship type.
- Prioritize hypotheses such as altered gene A with dependency on partner B.
- Validate in molecularly matched cell-line, organoid, or perturbation systems.

## Tractability, Safety, and Experimental Validation

- Add tractability and modality evidence.
- Add healthy-tissue expression and safety risk.
- Add clinical-stage and approved-drug evidence.
- Add pathway and cell-context evidence.
- Include experimental replication status.
- Keep all generated explanations tied to retrieved evidence.

## Production Deployment and Monitoring

For a portfolio deployment:

- Package a FastAPI service.
- Load versioned artifacts at startup.
- Store `GROQ_API_KEY` as a platform secret.
- Expose `/health`, scoring, neighbour, and explanation endpoints.

For an enterprise deployment:

- Use approved secrets management.
- Add authentication and authorization.
- Log data version, model version, prompt version, request ID, and reviewer action.
- Add monitoring, rate limits, request timeouts, and provider-failure handling.
- Use a model registry and governed artifact storage.
- Maintain audit-ready provenance and change control.

## Definition of Done for a Standalone Service

- Fresh environment installs from one dependency file.
- Artifacts load from configured paths.
- Restored GraphSAGE predictions match the notebook within tolerance.
- Known targets return successful score responses.
- Unknown targets return controlled errors.
- MCP tools are discoverable.
- LLM explanations fail safely if provider credentials are unavailable.
- Secrets and raw data are absent from source control.
