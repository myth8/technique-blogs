# RAG 检索优化全记录

> 项目：ZZX AI Agent  
> 时间：2026-12-02  
> 范围：RAG 检索链路（Chroma + BM25 + RRF + Cross-Encoder）  
> 评测集：36 条 query，33 条 answerable，3 条 unanswerable  
> 相关文档：
>
> - [RAG 检索测试计划](RAG检索测试计划.md)
> - [RAG 检索评测报告](RAG检索评测报告.md)
> - [RAG 检索优化方案](RAG检索优化方案.md)
> - [RAG 检索优化结果](RAG检索优化结果.md)

---

## 一、背景

最初的 RAG 检索链路是：

```text
Chroma 向量召回 Top 10
  + BM25 关键词召回 Top 10
  → RRF 加权融合 Top 5
  → Cross-Encoder 重排 Top 3
```

从架构上看，这是一个很完整的混合检索方案：向量负责语义，BM25 负责关键词，RRF 负责融合，Reranker 负责精排。

但架构完整不等于效果更好。

在正式优化前，先用 36 条 query 建立了基线，结果出现了一个反直觉结论：

> 完整混合链路的 Recall@5 只有 0.6477，而纯向量召回是 0.8561。

这意味着：

- 正确结果大多数已经被向量召回找到；
- 后续的 BM25、RRF、Reranker 没有带来增益，反而丢了结果；
- “完整链路”不能直接当成简历或架构亮点，必须先证明它有效。

---

## 二、初始基线

| 阶段 | Recall@5 | nDCG@5 | MRR@5 | Hit@5 |
|---|---:|---:|---:|---:|
| Vector only | **0.8561** | **0.8138** | **0.8005** | 0.8788 |
| BM25 only | 0.5909 | 0.3928 | 0.3288 | 0.6061 |
| RRF fused | 0.6477 | 0.5512 | 0.5202 | 0.6667 |
| RRF + Reranker | 0.6477 | 0.6439 | 0.6515 | 0.6667 |

结论：

```text
Vector > BM25
Vector > RRF
Vector > RRF + Reranker
```

Reranker 提升了 MRR 和 nDCG，但没有提升 Recall，说明它只能改善已有候选的顺序，不能恢复已经被融合阶段丢掉的正确切片。

---

## 三、评测方法

### 1. 数据集

第一版共 36 条 query：

| 类型 | 数量 |
|---|---:|
| single_doc | 26 |
| semantic | 2 |
| multi_doc | 2 |
| table | 2 |
| metadata | 1 |
| unanswerable | 3 |

每条 query 记录：

```text
query
category
answerable
expected_sources
expected_section_terms
expected_keywords
reference_answer
difficulty
```

gold chunk 不写死文本，而是用：

```text
expected_sources + expected_section_terms
```

在评测时映射到当前 `chunk_id`，避免文档改名或切片变化后手工维护大量 ID。

### 2. 阶段指标

评测脚本对同一次检索保存四个阶段的候选：

```text
vector
bm25
fused
reranked
```

因此一次运行就能比较：

- V0：纯向量；
- V1：纯 BM25；
- V2：RRF 融合；
- V3：RRF + Reranker。

指标：

```text
Recall@1/3/5/10
Hit@1/3/5/10
MRR@5
nDCG@5
```

### 3. 隔离环境

评测使用：

```text
临时 Chroma 目录
+ 独立评测文档目录
+ 固定参数
+ 固定 query 集
```

不写入生产索引。

脚本：

```text
zzx-ai-agent-backend/scripts/evaluate_rag.py
```

---

