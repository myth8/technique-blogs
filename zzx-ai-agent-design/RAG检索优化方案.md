# RAG 检索优化方案

> 依据：[RAG 检索评测报告](RAG检索评测报告.md)  
> 目标：让混合检索至少不弱于纯向量基线，并逐步提升 multi_doc / table 场景。  
> 原则：先修召回，再调融合，最后决定 Reranker；每一轮都用同一评测集回归。  
> 状态：P0–P2 已实施，结果见 [RAG 检索优化结果](RAG检索优化结果.md)。

---

## 一、当前基线

```text
Queries：36
Answerable：33
Vector Recall@5：0.8561
Vector nDCG@5：0.8138
BM25 Recall@5：0.5909
Fused Recall@5：0.6477
Reranked Recall@5：0.6477
Retrieval p50 / p95：108ms / 309ms
```

核心问题：

```text
BM25 中文分词无效
→ RRF 引入噪声
→ Fusion Top 5 截断
→ Reranker 只能重排，无法恢复候选
```

---

## 二、优化路线

```text
P0 修 BM25 中文分词
  → P0 扩大 Fusion 候选并改 chunk_id 去重
  → P1 调整 RRF 权重
  → P1 元数据过滤增加回退
  → P2 Reranker 候选与阈值
  → P2 table / multi_doc 专项
  → P3 扩展评测集与回答质量
```

不要一次性全部改。每完成一项，跑一次评测，保留 JSON 结果。

---

## 三、P0：BM25 中文分词

### 当前问题

```python
BM25Okapi([doc.page_content.split() for doc in docs])
```

中文没有空格，`.split()` 基本等于整段文本一个 token。

### 方案

优先实现两种 tokenizer，用配置切换：

```text
RAG_BM25_TOKENIZER=char_ngram
RAG_BM25_TOKENIZER=jieba
```

#### 方案 A：字符 n-gram（无新依赖，先做）

```python
def tokenize_char_ngram(text):
    text = re.sub(r"\s+", "", text.lower())
    return [text[i:i+2] for i in range(len(text) - 1)] or [text]
```

优点：

- 不需要新依赖；
- 对中文稳定；
- 不会因为词典缺失完全失效。

缺点：

- 索引 token 数增加；
- 语义精度不如分词。

#### 方案 B：jieba（效果优先）

```python
import jieba

def tokenize_jieba(text):
    return [token for token in jieba.cut(text) if token.strip()]
```

需要：

```text
requirements.txt 增加 jieba
```

并确保：

- 建索引和查询使用同一个 tokenizer；
- 切换 tokenizer 必须重建 BM25；
- `RAG_INDEX_SCHEMA_VERSION` 是否需要递增，取决于 manifest 是否记录 tokenizer。

### 验收

```text
BM25 Recall@5：0.5909 → ≥ 0.70
Fused Recall@5：0.6477 → ≥ 0.75
```

如果 BM25 没提升，不要继续调 RRF 权重；先回到 tokenizer。

---

## 四、P0：扩大 Fusion 候选并改用 chunk_id 去重

### 当前问题

```text
FUSION_TOP_K = 5
key = doc.page_content[:200]
```

问题：

- 向量 Top 10 里的正确结果可能在融合后掉出前 5；
- 文本前缀不是稳定唯一键；
- 同内容不同切片可能被错误合并。

### 方案

1. 去重键改为：

```python
key = doc.metadata.get("chunk_id") or doc.page_content[:200]
```

2. 候选先取两路并集，再做 RRF；
3. 建议先测试：

```text
FUSION_TOP_K = 10
RERANK_TOP_K = 5
```

### 验收

```text
Fused Recall@5 ≥ Vector Recall@5 - 0.02
```

如果融合后仍低于向量，说明权重或 BM25 仍有问题。

---

## 五、P1：调整 RRF 权重

### 当前问题

```text
短查询：Vector 0.4 / BM25 0.6
长查询：Vector 0.7 / BM25 0.3
```

短查询反而给弱 BM25 更高权重。

### 方案

先改成固定权重做对照：

```text
0.8 / 0.2
0.7 / 0.3
0.6 / 0.4
```

不要继续按 query 长度硬编码，先确认 BM25 质量是否足够。

建议配置化：

```dotenv
RAG_VECTOR_WEIGHT=0.8
RAG_BM25_WEIGHT=0.2
```

后续如果要做动态权重，依据应是 BM25 命中质量，而不是单纯查询长度。

### 验收

```text
nDCG@5 ≥ 0.82
Recall@5 ≥ 0.86
```

---

## 六、P1：元数据过滤增加回退

### 当前问题

`title/topics` 命中后变成硬过滤，可能排除正确文档。

典型失败：

- 表格问题被“沟通”主题文档抢占；
- 多文档问题只命中部分来源。

### 方案

增加最小候选数：

```text
过滤后 chunks < MIN_FILTERED_CHUNKS
→ 回退全库
```

建议：

```dotenv
RAG_METADATA_FILTER_MIN_CHUNKS=5
```

进一步可做：

```text
hard filter       当前行为
fallback          候选不足时回退
boost             过滤结果加权，不做硬排除
```

第一版先做 `fallback`，风险最低。

### 验收

- multi_doc Recall@5 提升；
- table Recall@5 提升；
- 全局 Recall@5 不低于向量基线。

---

