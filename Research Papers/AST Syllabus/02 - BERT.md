# Research Paper 02 — BERT

**Paper:** BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding

**Authors:** Jacob Devlin, Ming-Wei Chang, Kenton Lee and Kristina Toutanova (2018)

**Original paper:** https://arxiv.org/abs/1810.04805

**Lessons:** 8 · **Sublessons:** 48

**Level:** Level 1 — Beginner friendly

```text
01. BERT
│
├── Lesson 1.1 — Research Background and Bidirectional Language Representation
│   ├── 1.1.1 — Words, Tokens and Contextual Meaning
│   ├── 1.1.2 — Static Embeddings versus Contextual Representations
│   ├── 1.1.3 — Left-to-Right Language Modeling
│   ├── 1.1.4 — Shallow Bidirectionality versus Deep Bidirectionality
│   ├── 1.1.5 — Transfer Learning through Pre-training and Fine-tuning
│   └── 1.1.6 — The Research Problem and BERT's Core Contribution
│
├── Lesson 1.2 — BERT Input Representation
│   ├── 1.2.1 — WordPiece Subword Tokenization
│   ├── 1.2.2 — Special CLS and SEP Tokens
│   ├── 1.2.3 — Single-Sentence and Sentence-Pair Input Construction
│   ├── 1.2.4 — Token, Segment and Position Embeddings
│   ├── 1.2.5 — Padding and Attention Masks
│   └── 1.2.6 — Tracing Raw Text into an Input Embedding Matrix
│
├── Lesson 1.3 — Bidirectional Transformer Encoder
│   ├── 1.3.1 — Queries, Keys and Values
│   ├── 1.3.2 — Bidirectional Self-Attention across Non-Padding Tokens
│   ├── 1.3.3 — Multi-Head Attention and Feed-Forward Transformations
│   ├── 1.3.4 — Residual Connections and Layer Normalization
│   ├── 1.3.5 — BERT Base and Large Model Configurations
│   └── 1.3.6 — Tracing Input Tokens into Contextual Hidden States
│
├── Lesson 1.4 — Masked Language Modeling
│   ├── 1.4.1 — Why Direct Bidirectional Token Prediction Can Leak the Answer
│   ├── 1.4.2 — Selecting 15 Percent of Input Tokens
│   ├── 1.4.3 — The 80-10-10 Replacement Strategy
│   ├── 1.4.4 — Predicting Original Tokens from Both Contexts
│   ├── 1.4.5 — Vocabulary Logits, Softmax and Masked-Token Loss
│   └── 1.4.6 — Worked Example of Masked Language Model Training
│
├── Lesson 1.5 — Next Sentence Prediction and Pre-training
│   ├── 1.5.1 — Constructing Positive and Random Sentence Pairs
│   ├── 1.5.2 — CLS Representation and Binary Prediction Head
│   ├── 1.5.3 — Next Sentence Prediction Loss
│   ├── 1.5.4 — Combining MLM and NSP Training Objectives
│   ├── 1.5.5 — BooksCorpus, English Wikipedia and Pre-training Setup
│   └── 1.5.6 — Original NSP Rationale versus Later Evidence and Limitations
│
├── Lesson 1.6 — Fine-tuning for Language Understanding
│   ├── 1.6.1 — Initializing Tasks from Pre-trained Weights
│   ├── 1.6.2 — Sentence and Sentence-Pair Classification
│   ├── 1.6.3 — Token-Level Sequence Labeling
│   ├── 1.6.4 — Extractive Question Answering with Start and End Scores
│   ├── 1.6.5 — Updating Encoder Parameters and Task-Specific Heads
│   └── 1.6.6 — Fine-tuning versus Frozen Feature Extraction
│
├── Lesson 1.7 — Paper Experiments and Ablation Studies
│   ├── 1.7.1 — GLUE Language Understanding Benchmark
│   ├── 1.7.2 — SQuAD Answer Extraction and F1 Evaluation
│   ├── 1.7.3 — SWAG Commonsense Inference Task
│   ├── 1.7.4 — Comparing Bidirectional and Left-to-Right Models
│   ├── 1.7.5 — Removing NSP and Varying Model Size
│   └── 1.7.6 — Interpreting Original Benchmark Improvements and Training Costs
│
└── Lesson 1.8 — Practical BERT Inference and Research Impact
    ├── 1.8.1 — Tracing a Masked-Token Prediction Example
    ├── 1.8.2 — Tracing a Sentence Classification Example
    ├── 1.8.3 — Tracing an Answer Span from a Question and Passage
    ├── 1.8.4 — Input Length and Quadratic Attention Costs
    ├── 1.8.5 — Encoder-Only Limitations and Later BERT Variants
    └── 1.8.6 — Distinguishing the Original Paper from Subsequent Improvements
```
