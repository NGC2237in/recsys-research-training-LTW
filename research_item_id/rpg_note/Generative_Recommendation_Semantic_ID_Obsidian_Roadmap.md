---
title: Generative Recommendation with Semantic IDs
aliases:
  - 生成式推荐 Semantic ID 研究路线
  - Semantic ID Research Roadmap
tags:
  - recommender-systems
  - generative-recommendation
  - semantic-id
  - research-roadmap
status: active
current-paper: RPG
current-goal: 论文汇报 + 方向研究 + 可复现实验
created: 2026-08-28
---

# Generative Recommendation with Semantic IDs

> [!abstract] 研究主题
> **Generative Recommendation with Semantic IDs / Item Tokenization**
>
> 核心问题：
> **如何设计、学习和高效生成 Item Identifier / Semantic ID，使其同时包含语义信息、协同信息，并兼顾推荐精度、冷启动能力和推理效率？**

---

## 1. 为什么研究这个方向

传统推荐系统通常给每个 item 分配一个没有语义的离散 ID：

```text
iPhone      → 10245
AirPods     → 39271
MacBook Air → 73621
```

这些 ID 本身没有语义，也不表达 item 之间的关系。

生成式推荐开始尝试把推荐问题改写为：

```text
用户历史
   ↓
生成模型
   ↓
生成下一个 item 的 identifier
```

于是问题变成：

> **item 应该被表示成什么样的 token，才最适合被生成模型预测？**

这就产生了 Semantic ID / Item Tokenization 这一研究方向。

---

## 2. 整体研究脉络

```text
P5
Recommendation as Language Processing
        │
        ▼
How to Index Item IDs
        │
        ▼
TIGER
RQ-VAE → Semantic ID → Generative Retrieval
        │
        ├──────────────► LC-Rec
        │                 Collaborative Semantics
        │
        ▼
LETTER
Learnable Item Tokenization
        │
        ▼
ETEGRec
End-to-End Learnable Tokenization
        │
        ├──────────────► SETRec
        │                 Order-agnostic Identifier
        │
        ├──────────────► RPG
        │                 Long SID + Parallel Generation
        │
        ▼
DIGER
Differentiable Semantic ID
        │
        └──────────────► CARD
                          Multimodal / Visual Semantic Unit
```

---

# 3. 核心论文

## 3.1 [[How to Index Item IDs for Recommendation Foundation Models]]

**会议**：SIGIR-AP 2023  
**定位**：Item Indexing 问题定义  
**重要程度**：★★★★★  
**标签**：#core #must-read #item-indexing #semantic-id

### 主要问题
为什么生成式推荐里的 item ID 设计会影响性能？

### 需要理解
- Random ID
- Sequential Index
- Collaborative Index
- Semantic Index
- Hybrid Index
- 为什么“ID 设计”本身就是研究问题

### 阅读目标
精读 Introduction、Method taxonomy、实验对比。

### 作用
这篇是进入 Semantic ID 的“问题定义论文”。

---

## 3.2 [[TIGER - Recommender Systems with Generative Retrieval]]

**会议**：NeurIPS 2023  
**定位**：Semantic ID 基础范式  
**重要程度**：★★★★★  
**复现优先级**：★★★★★  
**标签**：#core #must-read #reproduce #rq-vae #semantic-id

### 核心流程

```text
Item Metadata
    ↓
Text Encoder
    ↓
Continuous Embedding
    ↓
RQ-VAE
    ↓
Semantic ID
    ↓
Generative Recommender
```

### 需要理解
- 什么是 Semantic ID
- 什么是 RQ-VAE
- Residual Quantization
- Codebook
- 为什么连续 embedding 要离散化
- 为什么 Semantic ID 有助于 generative retrieval
- 为什么两阶段训练可能有局限

### 阅读目标
必须精读。

### 复现目标
跑通完整 pipeline：

```text
embedding
→ RQ-VAE
→ semantic IDs
→ user sequence
→ next-item generation
→ Recall / NDCG
```

---

## 3.3 [[LETTER - Learnable Item Tokenization for Generative Recommendation]]

**会议**：CIKM 2024  
**定位**：Learnable Item Tokenization  
**重要程度**：★★★★★  
**复现优先级**：★★★★★  
**标签**：#core #must-read #reproduce #item-tokenization

### 核心问题
仅靠语义 embedding 得到 Semantic ID 是否足够？

### 三个关键模块
1. Hierarchical Semantic Regularization
2. Collaborative Regularization
3. Code Assignment Diversity

### 需要理解
- semantic information
- collaborative information
- code diversity
- codebook collapse
- 为什么推荐 tokenizer 不能只优化重建误差

### 可能的实验
固定 recommender，只替换 tokenizer：

```text
RQ-VAE
+ semantic regularization
+ collaborative regularization
+ diversity loss
```

---

## 3.4 [[ETEGRec - Generative Recommender with End-to-End Learnable Item Tokenization]]

**会议**：SIGIR 2025  
**定位**：Tokenizer 与 Recommender 联合优化  
**重要程度**：★★★★★  
**标签**：#core #must-read #item-tokenization #end-to-end

### 核心问题

传统流程：

```text
Train Tokenizer
    ↓
Freeze Semantic IDs
    ↓
Train Recommender
```

存在：

```text
Tokenizer Objective
≠
Recommendation Objective
```

ETEGRec 问：

> tokenizer 是否应该被 recommendation objective 直接影响？

### 需要理解
- alternating optimization
- recommendation-aware tokenization
- tokenizer / recommender coupling

---

## 3.5 [[SETRec - Order-agnostic Identifier for LLM-based Generative Recommendation]]

**会议**：SIGIR 2025  
**定位**：Order-agnostic Identifier  
**重要程度**：★★★★☆  
**标签**：#core #efficient-generation #semantic-id

### 核心问题

传统 Semantic ID：

```text
A → B → C → D
```

隐含：

```text
P(A,B,C,D)
=
P(A)P(B|A)P(C|A,B)P(D|A,B,C)
```

SETRec 质疑：

> Semantic ID 中 token 的顺序真的有必要吗？

### 需要理解
- autoregressive dependency
- beam search
- local optimum
- order-agnostic set identifier
- semantic + collaborative information

---

## 3.6 [[RPG - Generating Long Semantic IDs in Parallel for Recommendation]]

**会议**：KDD 2025  
**定位**：当前重点汇报论文  
**重要程度**：★★★★★  
**复现优先级**：★★★★★  
**标签**：#core #must-read #presentation #reproduce #parallel-generation

> [!important] 当前重点
> 这篇作为论文汇报的主论文，同时也是主要复现对象。

### 核心矛盾

```text
SID 越长
→ 表达能力可能越强

但

Autoregressive decoding 越长
→ 推理越慢
```

### RPG 思路

```text
传统：
t1 → t2 → t3 → ... → t64

RPG：
t1  t2  t3  ...  t64
↑   ↑   ↑        ↑
Parallel Prediction
```

### 重点理解
- Long Semantic ID
- Multi-token Prediction
- Parallel Generation
- Graph-guided Decoding
- Accuracy–Efficiency Trade-off

### 汇报建议
背景部分可以按：

```text
传统推荐
↓
Generative Recommendation
↓
TIGER：Semantic ID
↓
LETTER：更好的 tokenizer
↓
问题：SID 越长，AR decoding 越慢
↓
RPG：Long SID + Parallel Generation
```

来讲。

### 核心复现实验
优先选一个 Amazon category：Beauty 或 Sports and Outdoors。

记录：
- Recall@10
- NDCG@10
- Inference Time
- GPU Memory
- SID Length

### 推荐扩展实验

```text
SID Length:
4
8
16
32
64
```

研究问题：

> **Long Semantic ID 在准确率与推理效率之间的 trade-off 是什么？**

---

## 3.7 [[DIGER - Differentiable Semantic ID for Generative Recommendation]]

**会议**：SIGIR 2026  
**定位**：前沿核心论文  
**重要程度**：★★★★★  
**标签**：#core #must-read #frontier #differentiable-semantic-id

### 核心问题

现有方法通常：

```text
Tokenizer
↓
Fixed Semantic ID
↓
Recommender
```

但：

```text
Semantic ID Objective
≠
Recommendation Objective
```

DIGER 进一步尝试：

```text
Recommendation Loss
        ↓
Differentiable Semantic ID
        ↓
Tokenizer
```

### 需要理解
- differentiable indexing
- Gumbel exploration
- codebook collapse
- joint optimization
- recommendation-aware SID learning

### 后续价值
这篇很适合作为 RPG 之后继续做研究的入口。

---

# 4. 非核心 / 扩展论文

## 4.1 [[P5 - Recommendation as Language Processing]]

**会议**：RecSys 2022  
**定位**：生成式推荐背景  
**标签**：#non-core #background

### 作用
理解推荐为什么可以被统一成 Text Input → Language Model → Text Output。

### 阅读深度
只需重点读 Introduction、Framework Figure、Sequential Recommendation 部分。

---

## 4.2 [[LC-Rec - Adapting Large Language Models by Integrating Collaborative Semantics for Recommendation]]

**会议**：ICDE 2024  
**定位**：Collaborative Semantics 支线  
**标签**：#non-core #collaborative-semantics

### 核心问题
语言模型擅长 semantic information，但推荐系统还依赖 collaborative signal。

### 阅读作用
帮助理解为什么 LETTER、SETRec 和后续 tokenizer 工作都强调 collaborative information。

---

## 4.3 [[CARD - Non-Uniform Quantization of Visual Semantic Unit for Generative Recommendation]]

**会议**：SIGIR 2026  
**定位**：Multimodal Semantic ID  
**标签**：#non-core #frontier #multimodal

### 核心问题
当 item 不只有文本，而是 title、description、image、category、behavior 时，Semantic ID 应该如何表示？

### 关注点
- Visual Semantic Unit
- Non-uniform Quantization
- Multimodal Semantic ID
- Codebook Utilization

建议主干读完以后再深入。

---

# 5. 推荐阅读顺序

## Phase 0 — 建立背景
- [ ] [[P5 - Recommendation as Language Processing]]
- [ ] [[How to Index Item IDs for Recommendation Foundation Models]]

目标：理解 Generative Recommendation 和 Item Indexing 为什么成立。

## Phase 1 — 掌握 Semantic ID
- [ ] [[TIGER - Recommender Systems with Generative Retrieval]]
- [ ] [[LC-Rec - Adapting Large Language Models by Integrating Collaborative Semantics for Recommendation]]

目标：理解 Semantic ID、RQ-VAE 和 Collaborative Semantics。

## Phase 2 — Tokenizer 成为研究对象
- [ ] [[LETTER - Learnable Item Tokenization for Generative Recommendation]]
- [ ] [[ETEGRec - Generative Recommender with End-to-End Learnable Item Tokenization]]

目标：理解“什么才是适合推荐的 Item Tokenizer”。

## Phase 3 — 高效生成
- [ ] [[SETRec - Order-agnostic Identifier for LLM-based Generative Recommendation]]
- [ ] [[RPG - Generating Long Semantic IDs in Parallel for Recommendation]]

目标：理解 autoregressive generation 的效率问题。

## Phase 4 — 前沿跟进
- [ ] [[DIGER - Differentiable Semantic ID for Generative Recommendation]]
- [ ] [[CARD - Non-Uniform Quantization of Visual Semantic Unit for Generative Recommendation]]

目标：找到真正可能做创新的问题。

---

# 6. 第一阶段必须掌握的概念

建议未来为这些概念分别创建 Obsidian 页面：

- [[Sequential Recommendation]]
- [[SASRec]]
- [[Generative Recommendation]]
- [[Semantic ID]]
- [[Item Tokenization]]
- [[RQ-VAE]]
- [[Residual Quantization]]
- [[Codebook]]
- [[Codebook Collapse]]
- [[Collaborative Filtering]]
- [[Collaborative Semantics]]
- [[Autoregressive Generation]]
- [[Beam Search]]
- [[Parallel Decoding]]
- [[Cold-start Recommendation]]
- [[Recall@K]]
- [[NDCG@K]]
- [[HitRate@K]]

---

# 7. 复现计划

## Experiment 1 — TIGER

**目标**：理解完整 Semantic ID pipeline。

```text
Item metadata
→ Semantic embedding
→ RQ-VAE
→ Semantic IDs
→ User SID sequence
→ Generative recommender
→ Recall / NDCG
```

记录：Dataset、GPU、Runtime、SID Length、Codebook Size、Recall@K、NDCG@K。

## Experiment 2 — LETTER

**目标**：研究 tokenizer design。

对比：Vanilla RQ-VAE、+ Semantic Regularization、+ Collaborative Regularization、+ Diversity Loss。

关注 Recommendation Quality、Code Usage、SID Diversity。

## Experiment 3 — RPG

**目标**：主要复现实验 + 自己的小研究。

### Baseline
- autoregressive SID generation
- RPG parallel generation

### Variables
- SID length
- codebook size
- beam size / decoding configuration

### Metrics
- Recall@10
- NDCG@10
- inference latency
- throughput
- GPU memory

---

# 8. 候选 Research Questions

1. **Semantic ID 是否越长越好？** — SID length = 4 / 8 / 16 / 32 / 64
2. **Codebook Size 如何影响推荐效果和 Code Utilization？**
3. **不同 Semantic Embedding Model 是否会影响 SID 质量？**
4. **Collaborative Signal 对 Semantic ID 的贡献有多大？**
5. **Semantic ID 对 Cold-start Item 是否比 Warm Item 收益更大？**
6. **Parallel Decoding 与 Autoregressive Decoding 的 Accuracy–Efficiency Trade-off 是什么？**
7. **Semantic ID Token Order 是否真的必要？**
8. **Tokenizer 与 Recommender 是否应该 Joint Optimization？**
9. **Stochastic Exploration / Gumbel 方法能否缓解 Codebook Collapse？**
10. **Multimodal SID 是否稳定优于 Text-only SID？**

---

# 9. 当前最值得做的小研究

> [!idea] 推荐作为第一个独立实验题目
> **Impact of Semantic ID Length on the Accuracy–Efficiency Trade-off in Generative Recommendation**

### 实验变量

```text
SID length = 4 / 8 / 16 / 32 / 64
```

### 固定
- Dataset
- Model backbone
- Embedding model
- Training epochs
- Evaluation protocol

### 测量
- Recall@10
- NDCG@10
- Inference Time
- Throughput
- GPU Memory

---

# 10. Zotero 与 Obsidian 分工

## Zotero
负责正式出版 Metadata、DOI、PDF、Code Repository、Citation、Tags、PDF Annotation。

## Obsidian
负责 Research Roadmap、Paper Notes、Concept Notes、Research Questions、Reproduction Logs、Experiment Results、汇报结构和自己的理解。

---

# 11. 推荐的 Obsidian 目录

```text
Recommendation-Research/
│
├── 00-Roadmap/
│   └── Generative Recommendation - Semantic ID.md
│
├── 01-Concepts/
│   ├── Generative Recommendation.md
│   ├── Semantic ID.md
│   ├── RQ-VAE.md
│   ├── Codebook.md
│   └── Beam Search.md
│
├── 02-Papers/
│   ├── P5 - Recommendation as Language Processing.md
│   ├── How to Index Item IDs for Recommendation Foundation Models.md
│   ├── TIGER - Recommender Systems with Generative Retrieval.md
│   ├── LC-Rec - Adapting Large Language Models by Integrating Collaborative Semantics for Recommendation.md
│   ├── LETTER - Learnable Item Tokenization for Generative Recommendation.md
│   ├── ETEGRec - Generative Recommender with End-to-End Learnable Item Tokenization.md
│   ├── SETRec - Order-agnostic Identifier for LLM-based Generative Recommendation.md
│   ├── RPG - Generating Long Semantic IDs in Parallel for Recommendation.md
│   ├── DIGER - Differentiable Semantic ID for Generative Recommendation.md
│   └── CARD - Non-Uniform Quantization of Visual Semantic Unit for Generative Recommendation.md
│
├── 03-Reproduction/
│   ├── TIGER/
│   ├── LETTER/
│   └── RPG/
│
└── 04-Research-Questions/
    ├── SID Length.md
    ├── Codebook Size.md
    └── Parallel vs Autoregressive.md
```

---

# 12. 当前进度

## Research Direction
- [x] 确定 Generative Recommendation
- [x] 收窄到 Semantic ID / Item Tokenization
- [x] 建立 10 篇论文路线
- [x] 区分 Core / Extended
- [x] Zotero 初步导入
- [ ] 正式版 Metadata / PDF 整理
- [ ] TIGER 精读
- [ ] TIGER 复现
- [ ] LETTER 精读
- [ ] RPG 精读
- [ ] RPG 复现
- [ ] RPG 汇报 PPT
- [ ] 设计扩展实验

---

# 13. 当前下一步

> [!todo]
> **第一步：精读 TIGER**
>
> 目标不是记公式，而是回答：
>
> 1. 为什么要 Semantic ID？
> 2. RQ-VAE 到底做了什么？
> 3. TIGER 如何把推荐变成生成问题？
> 4. Semantic ID 相比普通 Item ID 好在哪里？
> 5. TIGER 有哪些明显局限，后来 LETTER / RPG 为什么会出现？

完成 TIGER 后，再进入：

[[LETTER - Learnable Item Tokenization for Generative Recommendation]]

最终重点进入：

[[RPG - Generating Long Semantic IDs in Parallel for Recommendation]]
