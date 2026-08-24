# Project Ownership and Interview Guide

## What Was Built

I built a lung-adenocarcinoma target-prioritization MVP. It integrates Open
Targets, STRING, cBioPortal TCGA-LUAD, and UCSC Xena into a heterogeneous graph,
adds four NGS-derived target features, trains GraphSAGE to predict Open Targets
association score, compares it with an NGS-only MLP baseline, retrieves traceable
GraphRAG evidence, and exposes the final functions through FastAPI and MCP.

The system ranks and explains hypotheses. It does not prove that a target causes
disease or is safe, druggable, or clinically effective.

## Why Each Design Decision Was Made

| Decision | Reason |
|---|---|
| Focus on LUAD | Depth and traceability were more valuable than a shallow multi-disease demo |
| Use `MONDO_0005061` | Canonical disease identity reduces ambiguity |
| Start with top 100 Open Targets targets | Creates a manageable MVP candidate universe |
| Use STRING | Adds functional network context for graph message passing |
| Store STRING both directions | Lets both connected targets receive neighbour information |
| Use four NGS features | Captures mutation, amplification, deletion, and expression evidence |
| Separate amplification and deletion | Preserves biological direction |
| Resolve expression aliases | Keeps all 100 targets while preserving canonical graph symbols |
| Fit scaler only on train targets | Prevents preprocessing leakage |
| Compare with MLP | Tests graph context against the same NGS-only inputs |
| Use GraphRAG | Produces traceable explanations instead of ungrounded summaries |
| Add FastAPI and MCP | Shows reusable application and agent-facing interfaces |

## What Each Data Source Contributes

- Open Targets: candidate targets, disease-target edges, association-score label.
- STRING: target-target functional associations.
- cBioPortal TCGA-LUAD: processed mutation and discrete CNA evidence.
- UCSC Xena TCGA-LUAD: tumour and normal RNA expression values.

## What the Model Learns

GraphSAGE learns a mapping from four scaled NGS features plus STRING neighbour
context to an Open Targets association-score estimate. The model returns one
score per target and an 8-dimensional embedding.

The MLP learns from the same four features but has no graph message passing.

## What the Project Does Not Prove

- It does not prove target causality.
- It does not prove target validation.
- It does not prove druggability or safety.
- It does not prove clinical efficacy.
- It does not discover from the whole genome; the universe starts from Open
  Targets top-100 associations.
- It does not provide a fully inductive test because test-node features and graph
  connections are present during message passing.

## Three-Minute Explanation

I built an oncology target-prioritization prototype for lung adenocarcinoma. The
goal was to combine evidence that normally lives across separate sources and
produce both a target ranking and a traceable explanation.

I started with Open Targets using `MONDO_0005061` and selected the top 100
associated targets. I represented lung adenocarcinoma as one disease node and the
genes as target nodes. I then mapped targets to STRING human protein identifiers
and added high-confidence functional target-target relationships. Because PyTorch
Geometric stores directed edges, I stored both directions.

Next, I added four TCGA-LUAD node features: mutation frequency, amplification
frequency, deep-deletion frequency, and tumour-normal expression change.
Mutation frequency counts unique mutated samples per gene over mutation-profiled
samples. CNA features use GISTIC `+2` and `-2` separately over CNA-profiled
samples. Expression is mean primary-tumour log2 expression minus mean normal
log2 expression. I resolved four historical expression aliases while keeping
canonical graph symbols.

I trained GraphSAGE to predict Open Targets association score and compared it
with an MLP using the same NGS features but no graph edges. On the fixed
15-target test set, GraphSAGE improved MAE from 0.0811 to 0.0660, RMSE from
0.1095 to 0.0931, Spearman from 0.2071 to 0.6679, and Precision@5 from 0.40 to
0.60. I describe that as promising prototype evidence because the test set is
small and transductive.

Finally, I built a GraphRAG layer. For a target, it retrieves the prediction,
Open Targets score, raw NGS evidence, strongest STRING neighbours, sources, and
limitations. A Groq-hosted open-weight model formats only retrieved evidence into
structured output, while deterministic guardrails preserve limitations and
validation steps. The final notebook also demonstrates service functions,
FastAPI routes, and MCP tools.

## Likely Interview Questions

**Q: Why use a graph?**  
A graph preserves typed entities and relationships. It lets the model use network
context and lets retrieval trace disease-target-neighbour evidence.

**Q: Is the Open Targets score ground truth?**  
No. It is an integrated association score and useful proxy label for an MVP, not
experimental truth.

**Q: What prevents leakage?**  
The label is not an input feature, test labels are not used in training or early
stopping, and the final scaler is fitted only on training targets.

**Q: Why count unique mutation samples?**  
One sample can contain multiple mutation records in the same gene. Counting
records would inflate mutation frequency.

**Q: Why separate amplification and deletion?**  
They have different biological directions. Combining them would hide that.

**Q: What does GraphSAGE add over the MLP?**  
The MLP sees only each target's four features. GraphSAGE also aggregates
information from STRING neighbours.

**Q: What does the LLM do?**  
It formats retrieved evidence into a conservative explanation. It does not score
targets, retrieve evidence, or act as the source.

**Q: What is the biggest limitation?**  
The project demonstrates evidence integration over the top Open Targets
candidates. It is not yet de-novo target discovery across the full candidate
universe.

## What To Memorize

- Disease: lung adenocarcinoma, `MONDO_0005061`
- Four features: mutation, amplification, deep deletion, expression change
- Model architecture: `4 -> 16 -> 8 -> 1`
- Split: 70 train, 15 validation, 15 test
- GraphSAGE test metrics: MAE 0.0660, RMSE 0.0931, Spearman 0.6679,
  Precision@5 0.60
- Three tools: `score_target`, `find_neighbors`, `explain_target`
