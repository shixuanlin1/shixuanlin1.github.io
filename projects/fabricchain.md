# FabricChain

**An AI-assisted sourcing prototype for finding fabric that meets a buyer’s brief.**

Prototype · Synthetic data · Human review

[中文说明](fabricchain.zh-CN.md) · [Experiment summary](fabricchain-evidence/synthetic-ranking-summary-en.md) · [Evidence files](fabricchain-evidence/README.md) · [All projects](../README.md)

---

## The problem

A fabric can look right and still fail a buyer’s specifications. A sourcing brief may combine a reference image, descriptions of appearance and feel, and requirements for composition, weight, width or certification. Before making a recommendation, a sourcing team also needs to check information such as price, stock and delivery.

I started FabricChain to explore how a mixed text-and-image brief could become a shortlist that a person can inspect. I defined the product problem and workflow, shaped the evaluation objectives, and developed the prototype with AI-assisted development tools.

| | |
| --- | --- |
| **My focus** | Sourcing workflow, model-assisted retrieval, and reviewable decisions |
| **Technology** | React, TypeScript, Python/FastAPI, and pre-trained OpenAI CLIP ViT-B/32 |
| **Current stage** | Functional prototype evaluated with synthetic data |
| **Decision boundary** | Recommendations and draft actions require human review |

## How it works

![FabricChain workflow: buyer brief, structured constraints, retrieval, fact checks, and human review](../assets/fabricchain-workflow-v2.svg)

1. **Structure the brief.** A rule-based parser records required conditions separately from ranking preferences and identifies information needing clarification.
2. **Find candidates.** Shared hard-constraint checks precede keyword, text and image retrieval. The system combines rankings and can rerank candidates with CLIP.
3. **Review the evidence.** Business rules and fact checks surface differences and missing or stale sourcing information. The reviewer decides what needs further verification.
4. **Prepare a draft.** Selected candidates can be assembled into a draft for human confirmation. The prototype does not automatically place an order or send a quote.

## Prototype walkthrough

The images below show a locally replayed synthetic sample in the prototype. **Their English labels are a presentation translation; the current application interface is in Chinese.** The fabric images are generated fixture illustrations, not supplier photographs.

![English presentation of two synthetic fabric candidates and their review details](../assets/fabricchain-candidates-en.png)

*01 — Two synthetic candidates with their generated fixture images, differences and example sourcing facts.*

<details>
<summary><strong>View the sample request form</strong></summary>
<p><img src="../assets/fabricchain-request-en.png" alt="English presentation of the FabricChain request form with a synthetic buyer brief"></p>
<p><em>02 — A sample brief separates required fabric weight from colour and composition preferences.</em></p>
</details>

## Evaluation: what the evidence shows

One engineering experiment compared eight retrieval and ranking methods using **300 synthetic fabric records**, **48 synthetic queries** and **14,400 rule-generated query–candidate labels**. Its recorded replay comparison passed the listed checks in the original environment. The labels were not expert judgments.

| Synthetic ranking result | NDCG@5 |
| --- | ---: |
| B5 · Combined retrieval | 0.8886 |
| B7 · B5 plus text and image reranking | 0.8743 |

NDCG@5 measures the order of the top five results against the test labels; these values are not accuracy percentages. On this fixture, adding the B7 reranking stages did not improve the reported score. The B6 safeguard was configured in-sample, so the comparison is a starting point for questions, not evidence of general or statistically significant performance.

[Read the English experiment summary](fabricchain-evidence/synthetic-ranking-summary-en.md) · [Inspect the original report and metrics](fabricchain-evidence/README.md)

## What I want to investigate next

- **Retrieval and evaluation:** How do keyword, CLIP and hybrid approaches compare on authorized real or de-identified briefs with independently judged labels?
- **Human–AI collaboration:** When does a ranked shortlist reduce the time needed to reach a *verified* shortlist, and when does reviewing it add work or create misplaced confidence?
- **Accountability:** How should missing facts, conflicting requirements and uncertainty be presented so a reviewer knows when to seek clarification?

These are prospective research questions. The current evidence does not establish real-world recommendation accuracy, customer acceptance, time saved, commercial benefit or production readiness. The underlying dataset, complete source and model weights are not included in this portfolio, so the attached reports alone do not enable an independent rerun.

---

[中文说明](fabricchain.zh-CN.md) · [Earlier website case](https://shixuanlin.com/projects/fabricchain-intelligence) · [More projects](../README.md)
