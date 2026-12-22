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

## 四、问题诊断

### 1. BM25 中文分词失效

原实现：

```python
BM25Okapi([doc.page_content.split() for doc in docs])
```

中文没有空格，`.split()` 基本把整段中文当成一个 token。

结果：

```text
BM25 Recall@5 = 0.5909
```

BM25 这一路质量不足，导致 RRF 融合时引入噪声，而不是补充信息。

### 2. 短查询权重偏向弱 BM25

原逻辑：

```text
query < 20 字符：Vector 0.4 / BM25 0.6
query >= 20 字符：Vector 0.7 / BM25 0.3
```

短查询本来想更多依赖关键词，但 BM25 中文分词失效，导致短查询更容易被错误候选带偏。

### 3. RRF 只保留 Top 5

原参数：

```text
FUSION_TOP_K = 5
```

向量 Top 10 中正确结果的 Recall@10 是 0.8636，但融合只保留 5 个候选，正确结果可能被截断。

### 4. 文本前缀去重不稳定

原实现：

```python
key = doc.page_content[:200]
```

用内容前缀当唯一键：

- 两个切片前 200 字符相同会被错误合并；
- 不能利用稳定的 `chunk_id`；
- 元数据丢失后不利于后续重排。

### 5. 元数据硬过滤过严

`title/topics` 命中后会直接限制候选范围。

典型问题：

- 表格问题被“沟通”主题的 Markdown 文档抢占；
- 多文档问题只命中部分来源；
- 命中后候选太少时没有回退全库。

### 6. Reranker 只能重排，不能找回

Reranker 的输入是 RRF 后的 Top 5，无法看到向量 Top 10 中已经被融合丢掉的候选。

```text
Fused Recall@5   = 0.6477
Reranked Recall@5 = 0.6477
```

Recall 不变，MRR 提升，说明它只是排序器，不是召回器。

### 7. 评测集本身也有局限

- 只有 36 条 query；
- multi_doc 只有 2 条；
- table 只有 2 条；
- unanswerable 没有自动评测拒答；
- gold 依赖 section term 映射。

所以结论应限定为：

> 在当前实现、参数和评测集下，混合链路没有优于纯向量。

而不是：

> RRF 永远无效。

---

## 五、优化方案

### P0-1：中文 BM25

实现：

```python
def _tokenize_for_bm25(text):
    text = text.lower()
    tokens = re.findall(r"[a-z0-9_]+", text)
    for run in re.findall(r"[\u4e00-\u9fff]+", text):
        tokens.extend(run[i:i+2] for i in range(len(run) - 1))
    return tokens
```

特点：

- 无新依赖；
- 中文双字 token；
- 英文/数字保留单词；
- 建索引和查询使用同一个 tokenizer。

同时保留可选模式：

```text
RAG_BM25_TOKENIZER=char_ngram
RAG_BM25_TOKENIZER=jieba
RAG_BM25_TOKENIZER=whitespace
```

### P0-2：Fusion Top K 与去重

改动：

```text
FUSION_TOP_K: 5 → 10
key: page_content[:200] → chunk_id
```

目的：

- 给 Reranker 更多候选；
- 避免内容前缀误合并；
- 保留稳定切片标识。

### P1：RRF 权重实验

测试：

```text
0.8 / 0.2
0.5 / 0.5
0.4 / 0.6
0.3 / 0.7
0.2 / 0.8
```

结果：

| Vector / BM25 | Fused Recall@5 | Fused nDCG@5 |
|---|---:|---:|
| 0.8 / 0.2 | 0.8561 | 0.8191 |
| 0.5 / 0.5 | 0.8561 | 0.8374 |
| 0.4 / 0.6 | 0.8561 | 0.8351 |
| 0.3 / 0.7 | 0.8561 | 0.8365 |
| 0.2 / 0.8 | 0.8561 | 0.8392 |

最终选择 `0.4/0.6`：

- 保留向量语义能力；
- 让修复后的 BM25 参与融合；
- 与 0.2/0.8 的最终 Recall 相同，但更平衡。

### P1：元数据过滤回退

新增：

```dotenv
RAG_METADATA_FILTER_MIN_CHUNKS=5
```

过滤后候选少于 5 个时：

```text
回退全库检索
```

效果：

| 指标 | 回退前 | 回退后 |
|---|---:|---:|
| Fused Recall@5 | 0.8561 | 0.8636 |
| Table Recall@5 | 0.5000 | 1.0000 |
| Multi-doc Recall@5 | 0.1250 | 0.2500 |

### P2：Reranker 候选与预热

改动：

```dotenv
RAG_RERANK_CANDIDATE_K=8
```

并添加：

```python
def warmup(self):
    reranker = self._get_reranker()
    if reranker is not None:
        reranker.predict([["预热查询", "知识库预热文本"]])
```

候选数量实验：

| 候选数 | Recall@5 | nDCG@5 | p95 |
|---:|---:|---:|---:|
| 5 | 0.8636 | 0.8688 | 518ms |
| 8 | **0.8750** | **0.8819** | 439–716ms |
| 10 | 0.9053 | 0.9010 | 645ms |

最终选择 8：

- Recall 已超过纯向量；
- 延迟低于 10 候选；
- 本地 CPU 下 p95 有波动，多次运行约 439–716ms。

---

