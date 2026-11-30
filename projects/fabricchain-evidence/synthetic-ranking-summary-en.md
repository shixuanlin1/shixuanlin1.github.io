# Synthetic ranking experiment — English summary

This is an English reading guide to a July 2026 synthetic engineering run. The [original report](synthetic-ranking-report-v3.md), [metrics](synthetic-ranking-metrics-v3.json), and [recorded replay comparison](synthetic-ranking-replay-v3.json) are available alongside it.

## Design

- **Inputs:** 300 synthetic fabric records, three programmatically generated views per record, and 48 synthetic queries.
- **Judgments:** 14,400 rule-generated query–candidate labels; no independent human-expert judgments.
- **Comparison:** Eight methods used the same queries, labels and hard constraints. B6 used a safeguard configured in-sample for this synthetic experiment.
- **Model:** Pre-trained OpenAI CLIP ViT-B/32 was run locally. The project did not train CLIP from scratch.
- **Uncertainty:** The original run produced 2,000 bootstrap samples; full intervals and paired comparisons are in the metrics file.

## Results on the synthetic fixture

NDCG@5 describes the ordering of the top five results against the rule-generated labels. Success@5 is a distinct metric. Neither value is a customer acceptance rate.

| Method | NDCG@5 | Success@5 |
| --- | ---: | ---: |
| B1 · Keyword (BM25) | 0.7829 | 0.8958 |
| B2 · Text vector | 0.7509 | 0.8958 |
| B3 · Image vector | 0.8812 | 0.9167 |
| B4 · Text + image fusion | 0.8508 | 0.9167 |
| B5 · Combined retrieval | 0.8886 | 0.9167 |
| B6 · B5 + text reranking | 0.8888 | 0.9167 |
| B7 · B6 + image reranking | 0.8743 | 0.9167 |
| B8 · Business-rule ranking | 0.8988 | 0.9167 |

In this run, B7 had a lower NDCG@5 than B5. This is a within-fixture observation, not evidence of a general or statistically significant difference. The [metrics file](synthetic-ranking-metrics-v3.json) contains the definitions, intervals and paired differences.

## Replay and limits

The recorded primary-versus-replay comparison passed the listed checks for semantic rankings, metrics and other outputs in the original environment. It was not an independent external replication. The fixture, full source and weights are not included in this portfolio, so the attached files alone cannot reproduce the run.

These findings describe synthetic engineering tests only. They do not establish real-world ranking quality, expert acceptance, time saved, business impact or production readiness.

[Evidence index](README.md) · [Project overview](../fabricchain.md)
