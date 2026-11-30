# 织链智脑 Competition Experimental Gate 报告

> `SYNTHETIC_ONLY`：本报告使用项目程序生成的面料、需求和规则标签；`is_human=false`、`effect_claim_allowed=false`。不得表述为真实专家判断、真实客户效果、企业试点结论或找样时间改善。

- 数据规模：300 个 synthetic SKU、48 条 synthetic 查询、每 SKU 3 个程序化视图。
- 模拟标签：14400 条，来源 `synthetic_rule`；真实专家标签：0。
- 本地模型：`openai/CLIP-ViT-B-32`，revision `40d365715913c9da98579312b702a82c18be219cc2a73407c4526f58eba950af`；外部调用：0。
- Bootstrap：2000 次；随机种子：20260725。
- B6 safeguard：`competition-synthetic-in-sample-b5-text-rrf-4to1-v1`，配置权重 `{"b5_retrieval": 4.0, "text_reranker": 1.0}`。该配置仅用于本 synthetic in-sample Competition 运行。
- B7 safeguard：`standard-b6-image-equal-rrf-v1`，配置权重 `{"b6_semantic": 1.0, "image_reranker": 1.0}`。
- 生产业务写入：0；硬约束违规候选：0。

## B1–B8 公平对照

| 方法 | Success@5 | Top-5模拟候选接受率 | Recall@5 | NDCG@5 | MRR | 无结果率 |
|---|---:|---:|---:|---:|---:|---:|
| B1_BM25 | 0.8958 | 0.3853 | 0.9545 | 0.7829 | 0.7479 | 0.0833 |
| B2_TEXT_VECTOR | 0.8958 | 0.3853 | 0.9545 | 0.7509 | 0.7890 | 0.0833 |
| B3_IMAGE_VECTOR | 0.9167 | 0.3991 | 0.9886 | 0.8812 | 0.9167 | 0.0833 |
| B4_IMAGE_TEXT_RRF | 0.9167 | 0.3945 | 0.9773 | 0.8508 | 0.8611 | 0.0833 |
| B5_IMAGE_TEXT_FUSION_BM25_RRF | 0.9167 | 0.4037 | 1.0000 | 0.8886 | 0.9062 | 0.0833 |
| B6_B5_PLUS_TEXT_RERANKER | 0.9167 | 0.4037 | 1.0000 | 0.8888 | 0.9062 | 0.0833 |
| B7_B6_PLUS_IMAGE_RERANKER | 0.9167 | 0.3991 | 0.9886 | 0.8743 | 0.9062 | 0.0833 |
| B8_RULE_BUSINESS_RANKING | 0.9167 | 0.4037 | 1.0000 | 0.8988 | 0.9167 | 0.0833 |

Success@5 与 Top-5 模拟候选接受率分别计算；全部方法使用相同数据、查询、共同硬约束、候选标签规则和运行配置。完整置信区间、配对差异、逐查询指标和失败案例见同目录机器文件。

## 证据边界

这些指标只能写作 Competition synthetic engineering evidence（`SYNTHETIC_ONLY`）。正式项目计划书仍不得据此写“专家接受率”、“企业试点证明”或“真实找样时间下降”。
