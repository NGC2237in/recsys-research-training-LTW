| 阶段  | 学什么                       |     深度 | 回答的问题                                                 |
| --- | ------------------------- | -----: | ----------------------------------------------------- |
| 1   | 推荐系统最基础概念                 |     很浅 | 用户、item、interaction、sequence、next-item prediction 是什么 |
| 2   | Item ID 方法                | **重点** | random ID、atomic ID、semantic ID 为什么不同                 |
| 3   | Generative Recommendation |     重点 | “打分选 item”和“生成 item ID”有什么区别                          |
| 4   | Semantic ID               | **重点** | embedding、quantization、codebook、SID 是什么               |
| 5   | TIGER                     | **重点** | RQ-VAE + SID + autoregressive generation              |
| 6   | LETTER                    |     中等 | 为什么 SID 还需要 collaborative information                 |
| 7   | RPG                       | **精读** | long SID、MTP、parallel generation、graph decoding       |
| 8   | RPG 代码                    |     精读 | 每个理论在代码的哪一部分                                          |

# 1 推荐系统基础概念
已有基本了解

# 2 Item ID方法
Random / Atomic ID
        ↓
Collaborative ID
        ↓
Semantic ID
        ↓
Semantic + Collaborative ID
        ↓
更好的 Semantic ID tokenizer
        ↓
更长、更高效的 Semantic ID
        ↓
RPG

atomic id方法随机直接赋予物品id

# 3 生成式推荐系统

## 背景知识：
item embedding：模型转化一个item为向量表示
user embedding：模型根据用户历史（和item互动的历史）转化来的向量，表示用户兴趣
token：生成式推荐生成一串token，这串token共同组成这个商品的id
## 打分式选item
最简单的方法就是将user向量和item向量点积，通过点积的结果不断反向传播更新transformer参数和item embedding

打分选item训练流程（例）：
Item ID
  ↓
Embedding Table
  ↓
Item Embedding
     \
      \
历史 Item Embeddings
          ↓
       Encoder
   (Transformer/GRU...)
          ↓
 User Representation h
          ↓
      h · item
          ↓
        Score
          ↓
       Softmax
          ↓
和真实 next item 比较
          ↓
         Loss
          ↓
    Backpropagation
       ↙       ↘
Transformer   Item Embedding
参数更新       参数更新

## 生成式推荐
### 方法对比
tiger类方法：
历史交互
  ↓
Transformer
  ↓
预测第1个token
  ↓
预测第2个token
  ↓
预测第3个token
  ↓
...
  ↓
得到完整SID
  ↓
映射回商品

rpg:
历史交互
  ↓
Transformer
  ↓
同时预测多个token位置
  ↓
组成SID
  ↓
图约束解码
  ↓
找到合法商品

### 解决问题
invalid id：token组合数非常非常多，实际商品数可能远小于token组合的数量，即大量id不对应真实商品
- TIGER 使用 constrained beam search 等方法
- RPG 做 graph-constrained decoding

# 4 RPG论文及代码
| 阶段  | 论文重点                       | 代码重点                            | 回答问题                                        |
| --- | -------------------------- | ------------------------------- | ------------------------------------------- |
| 1   | Introduction / Motivation  | `main.py`、`pipeline.py`         | RPG 到底要解决什么问题？                              |
| 2   | Semantic ID construction   | `models/RPG/tokenizer.py`       | item 怎么变成 32 个 token？                       |
| 3   | Parallel Generation / MTP  | `models/RPG/model.py`           | 为什么有 32 个 `pred_heads`？loss 怎么算？            |
| 4   | Graph-Constrained Decoding | `model.py` 中 generation / graph | 为什么并行生成会产生 invalid SID？图怎么修正？               |
| 5   | Experiments                | config + 你的运行结果                 | `n_codebook / beam / edges / steps` 分别控制什么？ |



## 论文动机：

tiger一类方法采用自回归生成：

history → Transformer → c1
history+c1 → Transformer → c2                       
history+c1+c2 → Transformer → c3
...

**自回归导致SID太短**：如果 SID 长度是 m，大体要进行多次序列模型 forward，而且实际推荐还经常搭配 beam search。RPG 论文指出，这种推理成本使已有生成式推荐往往把 SID 控制得很短，例如 4 个 token。（SID也并非越长越好）

rpg：
                     → head 1  → c1
                     → head 2  → c2
history → Transformer → head 3  → c3
                     → ...
                     → head 32 → c32

## 整体架构：

① 制造 Semantic ID
        ↓
② 编码用户历史
        ↓
③ 并行预测目标 SID
        ↓
④ Graph-Constrained Decoding
        ↓
最终推荐 item

### 阶段一：Item → Semantic ID
商品文本
   ↓
Sentence-T5
   ↓
768维 embedding
   ↓
PCA
   ↓
128维
   ↓
OPQ
   ↓
32个离散token

### 阶段二：SID 怎么输入 Transformer

把同一个 item 的 SID token embedding 聚合起来，形成一个商品级表示：
SID tokens
   ↓
Token Embedding Table
   ↓
Aggregation
   ↓
一个 item representation


## 训练过程（相关概念）：

batch：一次处理的样本数，在下述training step中数值是8
一个training step：
取 8 个样本
       ↓
forward()
       ↓
得到预测 logits
       ↓
和正确 SID token 比较
       ↓
算 Loss
       ↓
backward()
       ↓
计算梯度
       ↓
optimizer.step()
       ↓
更新模型参数

## 全流程：
               【Item Tokenization】

商品文本
  ↓
Sentence-T5 / text-embedding-3-large
  ↓
continuous embedding
  ↓
PCA
  ↓
OPQ
  ↓
[c1,c2,...,c32]
     Semantic ID


               【User Modeling】

历史商品 SID
  ↓
SID token embeddings
  ↓
Aggregation
  ↓
item representations
  ↓
Transformer
  ↓
user/history representation h


               【Training】

                 → Head1 → c1
                 → Head2 → c2
h ───────────────→ ...
                 → Head32 → c32
                        ↓
                 MTP CrossEntropy Loss
                        ↓
                   Backpropagation


               【Inference】

h
↓
32 Heads
↓
token probabilities
↓
initial candidates
↓
Graph-Constrained Decoding
↓
合法真实 items
↓
Top-K