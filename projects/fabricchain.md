# FabricChain: an AI-assisted fabric sourcing prototype

**Question:** How can a sourcing team find fabrics that are visually relevant *and* meet a buyer’s requirements, while retaining enough evidence for a person to make the final decision?

**Status:** Functional prototype tested with synthetic data. The experiment results below are engineering evidence, not evidence of customer impact or production readiness. [中文说明](fabricchain.zh-CN.md)

## The problem I wanted to address

In fabric sourcing, a buyer’s brief may combine a reference image, a description of the desired appearance, and conditions such as fibre composition, weight, width or certification. A fabric that looks similar can still fail a required specification. Price, stock and delivery also need checking before a salesperson can quote it.

I started FabricChain to explore how a system could turn that mixed brief into a shortlist that a sourcing team can inspect. I framed the product problem, shaped the workflow and evaluation objectives, and developed the prototype with AI-assisted development tools.

## How the prototype works

```text
Buyer brief → Structured requirements → Constraint checks → Retrieval
            → Ranking and fact checks → Human review → Draft
```

1. **Structure the brief.** A rule-based parser records the requirements and identifies fields that need clarification. Required conditions are kept separate from preferences used for ranking.
2. **Retrieve eligible candidates.** The system applies common hard-constraint checks and compares keyword, text and image retrieval methods. The local model uses a pre-trained [OpenAI CLIP ViT-B/32](https://github.com/openai/CLIP); I did not train CLIP from scratch.
3. **Rank and check.** It combines retrieval rankings, can rerank text and image candidates with CLIP, and applies interpretable business rules. It checks available facts such as price, inventory and delivery before presenting a candidate; missing or stale facts are not treated as verified.
4. **Keep a person in control.** The user reviews candidates and differences. The prototype can prepare a draft that requires human confirmation; a recommendation is not an automatic purchase or quotation.

The wider prototype includes a React and TypeScript workbench, a Python/FastAPI service, an expert-review interface and an experiment console. Its evaluation code supports comparisons across keyword, vector, fusion and reranking approaches, with a shared set of constraints.

![FabricChain candidate review screen with two synthetic fabric records](../assets/fabricchain-synthetic-recommendations.png)

*Candidate review during a synthetic-data smoke test, 30 November 2026. The product names, price, stock and delivery figures are examples; the screenshot does not show real supplier records. Images are placeholders.*

## What I tested and learned

| Evidence | What it shows | What it does not establish |
| --- | --- | --- |
| Prototype smoke test | A sample brief produced two candidates in the workbench, with review and draft steps visible. | Recommendation accuracy, usability with real buyers, or time saved. |
| Synthetic ranking comparison | One recorded experiment compared eight methods on 300 synthetic fabric records and 48 synthetic queries, using 14,400 rule-generated query–candidate labels. It also recorded a replay comparison. | Expert agreement, customer acceptance, real-world generalisation, or commercial benefit. |
| Model boundary | CLIP is a pre-trained image/text model integrated into the retrieval experiment. Separate exploratory work examined a Qwen LoRA approach to parsing requirements. | A newly trained foundation model, validated LLM extraction accuracy, or a deployed Qwen-based decision maker. |

In that synthetic ranking run, the reported NDCG@5 was **0.8886 for B5** (the combined retrieval method) and **0.8743 for B7** (which adds text and image reranking). NDCG@5 measures how well the top five items are ordered against the test labels; these figures are not accuracy percentages. This is an observation on one artificial fixture, with rule-generated labels and an in-sample configuration; it is not proof of a statistically significant difference or of performance on real fabrics. It prompted me to ask whether adding model stages improves the decisions people actually need to make, rather than assuming that a more complex pipeline is better.

The original [experiment report](fabricchain-evidence/synthetic-ranking-report-v3.md), [machine-readable metrics](fabricchain-evidence/synthetic-ranking-metrics-v3.json), and [replay comparison record](fabricchain-evidence/synthetic-ranking-replay-v3.json) are included for inspection. The underlying dataset, full code and model weights are not part of this portfolio, so these files alone do not allow an independent rerun. More detail on their scope is in the [evidence note](fabricchain-evidence/README.md).

## Questions I want to investigate next

- **Evaluation:** With consented real or de-identified briefs and independently judged candidate labels, how do keyword retrieval, CLIP and hybrid ranking compare on recall, ranking quality and constraint violations?
- **Human–AI collaboration:** When does a ranked shortlist reduce the time to a *verified* shortlist, and when does checking model suggestions add work or create misleading confidence?
- **Accountability:** How should the system show missing facts, conflicting constraints and uncertainty so that a reviewer can decide when to ask a supplier or buyer for clarification?

These are prospective questions, not completed studies. The current prototype has no verified customer study, independent expert-labelled evaluation or demonstrated business outcome. My next step is to obtain authorized evaluation data, define baselines and labels before testing, and include negative as well as positive cases.

[中文说明](fabricchain.zh-CN.md) · [Evidence note](fabricchain-evidence/README.md) · [Earlier retrieval diagram](../assets/portfolio-fabric-system.svg) · [Earlier website case](https://shixuanlin.com/projects/fabricchain-intelligence) · [More projects](../README.md)
