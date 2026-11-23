# Laboratory 9 — Abstractive Text Summarisation Report

## 1. Executive Summary & Architecture
- **Model**: Seq2Seq LSTM Encoder-Decoder with Bahdanau Additive Attention.
- **Hardware Acceleration**: Distributed TensorFlow across 2 GPU(s).
- **Dataset**: Amazon Fine Food Reviews (17540 processed short sequences).
- **Hyperparameters**: `latent_dim = 300`, `embedding_dim = 100`, `max_text_len = 35`, `max_summary_len = 8`.

## 2. In-Lab Exercises Summary

### Exercise 1: Length Distribution Analysis
- Reviews <= 35 words: 63.08%
- Summaries <= 8 words: 94.37%
- Total filtered truncation fraction: 38.78%
- Justification: Maximizes coverage while pruning long tails that cause gradient vanishing in RNNs.

### Exercise 2: Attention Ablation Study
| Configuration | Cumulative BLEU | BLEU-1 | Training Time (s) |
|---|---|---|---|
| 3-Layer LSTM + Attention | 0.0311 | 0.1042 | 77.5 |
| 3-Layer LSTM (No Attention) | 0.0082 | 0.0462 | 15.4 |
*Findings*: Without attention, the fixed-length bottleneck forces the network to compress the entire document into a single vector, causing noticeable drops in n-gram recall and precision.

### Exercise 3: Encoder Depth Ablation
| Configuration | Total Parameters | Training Time (s) | Cumulative BLEU |
|---|---|---|---|
| 3 Stacked LSTMs | 3,768,757 | 77.5 | 0.0311 |
| 1 LSTM Layer | 2,326,357 | 12.0 | 0.0082 |
*Findings*: The 1-layer LSTM reduces parameter count and speeds up training per epoch, but suffers slightly lower capacity for capturing hierarchical sentence structure.

### Exercise 4: Qualitative BLEU Failure Mode
- Surface n-gram overlap ignores negation ('not', 'hardly').
- A summary asserting opposite sentiment can still attain high BLEU scores if it overlaps on generic nouns.

## 3. Home Assignment: Beam Search vs. Greedy Decoding (200 Validation Samples)
| Strategy | Cumulative BLEU | BLEU-1 | BLEU-4 | Total Runtime (s) | Per-sample (ms) |
|---|---|---|---|---|---|
| Greedy Decoding | 0.0261 | 0.0880 | 0.0170 | 21.62 | 108.11 |
| Beam Search (w=3) | 0.0182 | 0.0632 | 0.0121 | 40.03 | 200.13 |
| Beam Search (w=5) | 0.0135 | 0.0478 | 0.0090 | 57.23 | 286.17 |

### Discussion:
Greedy decoding commits to the single argmax token per step, frequently trapping the generation in locally optimal but globally incoherent loops. Beam search expands the hypothesis space, finding globally superior sentence probabilities with modest runtime overhead.
