# RAG 检索优化结果

> 日期：2026-12-02  
> 数据：`docs/dev/rag-eval-dataset.json`（36 条 query，33 条 answerable）  
> 基线：[RAG 检索评测报告](RAG检索评测报告.md)  
> 优化方案：[RAG 检索优化方案](RAG检索优化方案.md)  
> 最终原始数据：[rag-eval-final.json](rag-eval-final.json)

---

## 一、结论

优化后，混合检索已经**不弱于并优于纯向量基线**：

| 指标 | 同轮纯向量阶段 | 优化后混合检索 |
|---|---:|---:|
| Recall@5 | 0.8561 | **0.8750** |
| nDCG@5 | 0.8311 | **0.8819** |
| MRR@5 | 0.8232 | **0.8939** |
| Hit@5 | 0.8788 | **0.9091** |

提升：

```text
Recall@5  +1.89 个百分点
nDCG@5    +5.08 个百分点
MRR@5     +7.07 个百分点
Hit@5     +3.03 个百分点
```

> 注：这里的纯向量阶段也在最终配置下运行，包含元数据回退；与优化前原始基线相比，元数据回退本身也改变了向量阶段的分母。

同时，Reranker 的排序收益也被重新验证：

```text
Fused nDCG@5    = 0.8594
Reranked nDCG@5 = 0.8819
```

---

## 二、最终配置

```dotenv
RAG_BM25_TOKENIZER=char_ngram
RAG_FUSION_TOP_K=10
RAG_RERANK_CANDIDATE_K=8
RAG_RERANK_TOP_K=3
RAG_VECTOR_WEIGHT=0.4
RAG_BM25_WEIGHT=0.6
RAG_METADATA_FILTER_MIN_CHUNKS=5
```

实现位置：

- [app/llm/rag.py](../../zzx-ai-agent-backend/app/llm/rag.py)
- [app/config.py](../../zzx-ai-agent-backend/app/config.py)
- [.env.example](../../zzx-ai-agent-backend/.env.example)
- [scripts/evaluate_rag.py](../../zzx-ai-agent-backend/scripts/evaluate_rag.py)

---

