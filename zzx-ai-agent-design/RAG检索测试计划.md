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

## 三、测试集设计

### 1. 测试集规模

建议第一版 **60–80 条 query**，不要只用 5–10 条做结论。

| 类型 | 数量 | 目的 |
|---|---:|---|
| 单文档事实查询 | 20 | 基础召回 |
| 语义改写查询 | 15 | 向量召回能力 |
| 多文档综合查询 | 10 | 多路召回和融合 |
| 表格/结构化查询 | 8 | Excel/Word 表格解析 |
| 元数据过滤查询 | 5 | title/topics 过滤 |
| 无答案问题 | 8 | 拒答能力 |
| 多格式同题对照 | 8 | PDF/DOCX/XLSX 与 MD 对比 |

总计建议 **74 条**，可按实际文档调整。

### 2. 每条 query 的字段

```json
{
  "id": "q001",
  "query": "异地恋回复变慢时应该怎么沟通？",
  "category": "single_doc",
  "answerable": true,
  "expected_sources": ["long-distance.md"],
  "expected_chunk_ids": ["..."],
  "expected_keywords": ["沟通", "回复", "安全感"],
  "reference_answer": "...",
  "difficulty": "easy"
}
```

### 3. 标注方法

1. 从当前文档构建切片；
2. 人工或 LLM 辅助生成问题；
3. 人工确认 `expected_sources` 和 `expected_chunk_ids`；
4. 保存 chunk_id，避免文档改名后靠文本模糊匹配；
5. 保留 20% 作为 holdout，不参与调参。

> 不能用调参用过的 query 直接宣称泛化效果。

---

## 四、评测配置矩阵

### 1. 检索策略对比

| 配置 | 向量 | BM25 | RRF | Reranker | 目的 |
|---|---:|---:|---:|---:|---|
| V0 | ✅ | ❌ | ❌ | ❌ | 向量基线 |
| V1 | ❌ | ✅ | ❌ | ❌ | 关键词基线 |
| V2 | ✅ | ✅ | ✅ | ❌ | 验证 RRF |
| V3 | ✅ | ✅ | ✅ | ✅ | 完整链路 |
| V4 | ✅ | ✅ | ✅ | ✅ | 加元数据过滤 |

### 2. 参数对比

| 参数 | 候选值 |
|---|---|
| chunk_size | 400 / 600 / 800 |
| chunk_overlap | 50 / 80 / 100 |
| VECTOR_TOP_K | 5 / 10 / 20 |
| BM25_TOP_K | 5 / 10 / 20 |
| FUSION_TOP_K | 3 / 5 / 10 |
| RERANK_TOP_K | 3 / 5 |

### 3. 格式对比

同一份内容分别准备：

```text
Markdown
PDF
DOCX
XLSX
```

对同一 query 比较：

- 是否命中相同主题；
- chunk 数量和内容差异；
- Recall@5 / nDCG@5；
- 解析导致的文本损失。

---

