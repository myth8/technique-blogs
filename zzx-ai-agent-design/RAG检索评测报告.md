# RAG 检索评测报告

> 测试时间：2026-12-01  
> 数据集：`docs/dev/rag-eval-dataset.json`  
> 结果：`docs/dev/rag-eval-result.json` / `docs/dev/rag-eval-result.md`  
> 被测链路：Chroma + BM25 + RRF + Cross-Encoder  
> 索引：独立临时 Chroma，不影响生产索引。  
> 优化后结果：[RAG 检索优化结果](RAG检索优化结果.md)

---

## 一、结论先说

当前第一轮基线最重要的发现是：

> **在当前数据、切片和参数下，纯向量检索明显优于 BM25、RRF 融合和当前 Reranker。**

也就是说，Chroma + BM25 + RRF + Cross-Encoder 这条完整链路目前没有被数据证明优于最简单的向量召回。

| 阶段 | Recall@5 | nDCG@5 | MRR@5 |
|---|---:|---:|---:|
| Vector only | **0.8561** | **0.8138** | **0.8005** |
| BM25 only | 0.5909 | 0.3928 | 0.3288 |
| Vector + BM25 + RRF | 0.6477 | 0.5512 | 0.5202 |
| + Cross-Encoder | 0.6477 | 0.6439 | 0.6515 |

Reranker 提升了 MRR 和 nDCG，但没有提升 Recall@5，且整体仍低于纯向量。

---

## 二、测试设置

```text
Queries：36
Answerable：33
Unanswerable：3
文档：9 份 Markdown
切片：34 个
chunk_size：600
chunk_overlap：50
VECTOR_TOP_K：10
BM25_TOP_K：10
FUSION_TOP_K：5
RERANK_TOP_K：3（评测调用 top_k=10，便于统计 @5/@10）
```

测试集分布：

| 类型 | 数量 |
|---|---:|
| single_doc | 26 |
| semantic | 2 |
| multi_doc | 2 |
| table | 2 |
| metadata | 1 |
| unanswerable | 3 |

> 当前是第一轮 36 条小样本基线，不等于最终大规模评测。

---

