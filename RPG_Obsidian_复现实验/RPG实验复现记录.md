---
title: RPG 实验复现记录
tags:
  - recommender-systems
  - generative-recommendation
  - semantic-id
  - RPG
  - reproduction
status: active
---

# RPG 实验复现记录

> 关联笔记：[[RPG论文阅读]] ｜ [[Semantic ID]]

## 1. 实验目标

复现 **RPG（Generating Long Semantic IDs in Parallel for Recommendation）** 的完整实验流程，重点确认：

- Amazon Beauty 数据集可以正确读取与预处理；
- 商品文本可以转换为 Semantic ID；
- RPG 模型能够完成训练、验证、checkpoint 保存与加载；
- 测试阶段能够构建 item-item graph 并执行 graph-constrained decoding；
- 得到 NDCG@K、Recall@K 等推荐指标。

本次实验首先完成 1 epoch 的 smoke test，之后补充了 10 epoch 的阶段性训练。

---

## 2. 实验环境

| 项目 | 配置 |
|---|---|
| OS | Windows |
| Python | 3.11.16 |
| PyTorch | 2.5.1+cu121 |
| GPU | NVIDIA GeForce RTX 3050 Laptop GPU |
| GPU 显存 | 4 GB |
| CUDA available | True |
| 项目目录 | `D:\RecDesign\RPG_KDD2025` |

---

## 3. 数据集

数据集：**Amazon Reviews 2014 / Beauty**

| 统计项 | 数值 |
|---|---:|
| Users | 22,364 |
| Items | 12,102 |
| Interactions | 198,502 |
| Avg. sequence length | 8.876 |

---

## 4. Semantic ID 配置

为了先完成本地可复现流程，本次使用：

- Embedding model：`sentence-transformers/sentence-t5-base`
- Sentence embedding dim：768
- PCA dim：128
- `n_codebook=32`
- Semantic ID length：32
- OPQ/PQ cache：`sentence-t5-base_OPQ32,IVF1,PQ32x8.sem_ids`

流程：

```text
Item text
→ Sentence-T5
→ 768-d embedding
→ PCA
→ 128-d embedding
→ OPQ / PQ
→ 32-token Semantic ID
```

> 论文/官方默认配置使用 `text-embedding-3-large`。因此，本次阶段性实验与论文正式设置并不完全一致。

---

## 5. 模型与训练配置

| 参数 | 设置 |
|---|---:|
| hidden dim | 448 |
| prediction heads | 32 |
| total trainable parameters | 13,581,824 |
| train batch size | 8 |
| eval batch size | 8 |
| epochs | 10 |
| patience | 5 |
| learning rate | 0.01 |
| temperature | 0.03 |
| num beams | 20 |
| n edges | 200 |
| propagation steps | 3 |

运行命令：

```bat
python main.py --category=Beauty --sent_emb_model=sentence-transformers/sentence-t5-base --sent_emb_dim=768 --sent_emb_pca=128 --n_codebook=32 --train_batch_size=8 --eval_batch_size=8 --epochs=10 --patience=5 --lr=0.01 --temperature=0.03 --num_beams=20 --n_edges=200 --propagation_steps=3
```

---

## 6. 10 Epoch 训练结果

| Epoch | Train Loss | Val NDCG@10 | Val Recall@10 |
|---:|---:|---:|---:|
| 1 | 5.549969 | 0.004698 | 0.008407 |
| 2 | 5.463066 | 0.004283 | 0.008764 |
| 3 | 5.454086 | 0.004185 | 0.007155 |
| 4 | 5.446068 | 0.003325 | 0.006260 |
| 5 | 5.436720 | 0.004933 | 0.010285 |
| 6 | 5.428830 | 0.005389 | 0.012655 |
| 7 | 5.417799 | 0.005366 | 0.009793 |
| 8 | 5.410168 | 0.003975 | 0.006484 |
| 9 | 5.404381 | 0.005727 | 0.009882 |
| 10 | 5.401500 | 0.005206 | 0.009480 |

### 最佳验证轮次

- **Best Epoch：9**
- Best Val NDCG@10：**0.005727**
- Epoch 9 Val Recall@10：**0.009882**
- 选择标准：`NDCG@10`

程序在 Epoch 9 保存最佳 checkpoint，并在测试前重新加载该 checkpoint。

---

## 7. 最终测试结果

| Metric | 1 epoch | 10 epoch |
|---|---:|---:|
| NDCG@5 | 0.001839 | **0.002795** |
| NDCG@10 | 0.002361 | **0.003290** |
| Recall@5 | 0.002683 | **0.004606** |
| Recall@10 | 0.004338 | **0.006126** |

相对 1 epoch：

- NDCG@5：约 **+52.0%**
- NDCG@10：约 **+39.4%**
- Recall@5：约 **+71.7%**
- Recall@10：约 **+41.2%**

测试阶段日志显示：

```text
Building item-item similarity matrix...
Graph initialized.
```

说明测试阶段已经进入 RPG 的 **graph-constrained decoding**。

---

## 8. 结果图

### Training Loss

![[assets/rpg_train_loss.png]]

可以看到 Train Loss 从约 **5.55** 持续下降到 **5.40**。

### Validation Metrics

![[assets/rpg_val_metrics.png]]

验证指标存在一定波动。按照项目配置，最佳 checkpoint 依据 **Val NDCG@10** 选择，最终 Best Epoch 为 9。

### Test：1 Epoch vs 10 Epoch

![[assets/rpg_test_1_vs_10epoch.png]]

10 epoch 相比首次单轮 smoke test，四项测试指标均有提升。

---

## 9. 阶段性结论

本次已经完成 RPG 在 Beauty 数据集上的端到端复现流程：

```text
Dataset
→ Semantic ID
→ Tokenization
→ RPG Model
→ Training
→ Validation
→ Best Checkpoint
→ Graph-Constrained Decoding
→ Test Metrics
```

当前结果可以视为**阶段性复现结果**，主要用于验证完整代码链路和理解 RPG 的实现过程。

后续若继续完善实验，可考虑：

1. 增加训练轮数并观察收敛情况；
2. 使用论文默认 `text-embedding-3-large` 重新生成 Semantic ID；
3. 对比不同 SID length（如 4 / 8 / 16 / 32）；
4. 进一步分析 `num_beams`、`n_edges`、`propagation_steps` 对效果和效率的影响。

---

## 10. 原始日志

- `raw/RPG_Beauty_10epoch_log.txt`
- `raw/RPG_Beauty_1epoch_log.txt`（若目录中存在）

