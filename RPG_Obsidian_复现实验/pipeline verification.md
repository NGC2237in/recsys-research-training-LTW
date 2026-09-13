Dataset: Amazon Beauty
Embedding model: sentence-transformers/sentence-t5-base
Embedding dim: 768
PCA dim: 128

n_codebook: 32
train_batch_size: 8
eval_batch_size: 8
epochs: 1

GPU:
RTX 3050 Laptop GPU 4GB

Train Loss:
5.48247

Val:
NDCG@10 = 0.003875
Recall@10 = 0.007960

Test:
NDCG@10 = 0.002361
Recall@10 = 0.004338

Purpose:
Smoke test / pipeline verification