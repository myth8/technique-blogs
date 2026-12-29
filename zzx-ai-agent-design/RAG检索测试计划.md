# RAG 检索测试计划与评测方案

> 首轮结果：[RAG 检索评测报告](RAG检索评测报告.md)  
> 目标：验证当前 RAG 链路（Chroma + BM25 + RRF + Cross-Encoder）的召回质量、排序质量、回答质量和性能，并为后续参数调优提供可重复基线。  
> 范围：Markdown / PDF / DOCX / XLSX 导入后的检索；不评测图片。  
> 当前索引：Chroma + BM25；当前切片：标题切分 + 600/50 递归切分。

---

## 一、测试目标

回答四个问题：

1. 当前召回是否找得到正确文档和正确切片？
2. RRF 融合和 Reranker 是否真的提升排序？
3. 多格式导入后，检索效果是否与 Markdown 基线一致？
4. 检索延迟、索引构建和回答引用的成本是否可以接受？

---

## 二、当前检索链路

```text
用户问题
  │
  ├─ 元数据预过滤（title / topics）
  │
  ├─ Chroma 向量召回 Top 10
  ├─ BM25 关键词召回 Top 10
  │
  ▼
去重 + RRF 加权融合 Top 5
  │
  ▼
BGE Cross-Encoder 重排序 Top 3
  │
  ▼
上下文 / 回答
```

当前参数：

```text
VECTOR_TOP_K = 10
BM25_TOP_K = 10
FUSION_TOP_K = 5
RERANK_TOP_K = 3
chunk_size = 600
chunk_overlap = 50
```

---

