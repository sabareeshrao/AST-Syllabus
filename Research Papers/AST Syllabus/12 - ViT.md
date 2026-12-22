# Research Paper 12 — ViT

**Paper:** An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale

**Authors:** Alexey Dosovitskiy et al. (2020)

**Original paper:** https://arxiv.org/abs/2010.11929

**Lessons:** 7 · **Sublessons:** 42

**Level:** Level 1 — Beginner friendly

```text
01. ViT
│
├── Lesson 1.1 — Research Background and Transformer-Based Image Recognition
│   ├── 1.1.1 — RGB Images as Spatial Tensors
│   ├── 1.1.2 — Convolutional Feature Extraction and Local Inductive Biases
│   ├── 1.1.3 — Self-Attention as a Global Interaction Mechanism
│   ├── 1.1.4 — Earlier Attention-Based Vision Models
│   ├── 1.1.5 — Data Scale and Image Classification Transfer Learning
│   └── 1.1.6 — The Paper's Pure Transformer Hypothesis for Vision
│
├── Lesson 1.2 — Image Patches and Token Embeddings
│   ├── 1.2.1 — Dividing an Image into Nonoverlapping Patches
│   ├── 1.2.2 — Computing Patch Counts from Image and Patch Sizes
│   ├── 1.2.3 — Flattening Patch Pixels and Channels
│   ├── 1.2.4 — Linear Projection into a Fixed Embedding Dimension
│   ├── 1.2.5 — Appending a Learnable Classification Token
│   └── 1.2.6 — Adding Learned Position Embeddings to Preserve Patch Arrangement
│
├── Lesson 1.3 — Vision Transformer Encoder
│   ├── 1.3.1 — Constructing Queries, Keys and Values from Image Tokens
│   ├── 1.3.2 — Multi-Head Self-Attention between Image Patches
│   ├── 1.3.3 — Pre-Normalization, Residual Paths and Feed-Forward Blocks
│   ├── 1.3.4 — Tracing Token Interactions within an Encoder Layer
│   ├── 1.3.5 — Stacking Transformer Encoder Blocks
│   └── 1.3.6 — Reading the Final Classification Token into the Prediction Head
│
├── Lesson 1.4 — Model Configurations and Computational Trade-offs
│   ├── 1.4.1 — ViT Base, Large and Huge Configurations
│   ├── 1.4.2 — Interpreting Patch-Size Model Suffixes
│   ├── 1.4.3 — Comparing Token Counts at Different Patch Sizes
│   ├── 1.4.4 — Calculating Attention Matrix Dimensions and Quadratic Cost
│   ├── 1.4.5 — Hybrid CNN Feature Map Tokenization
│   └── 1.4.6 — Trade-offs between Spatial Detail, Model Capacity and Compute
│
├── Lesson 1.5 — Pre-training and Transfer Learning
│   ├── 1.5.1 — Large-Scale Pre-training on ImageNet and JFT Datasets
│   ├── 1.5.2 — Supervised Classification Objective and Optimization
│   ├── 1.5.3 — Replacing the Classification Head for Downstream Tasks
│   ├── 1.5.4 — Fine-Tuning at Higher Image Resolutions
│   ├── 1.5.5 — Interpolating Learned Position Embeddings on a Larger Patch Grid
│   └── 1.5.6 — Tracing the Pre-training-to-Fine-Tuning Workflow
│
├── Lesson 1.6 — Original Experiments and Architectural Analysis
│   ├── 1.6.1 — ImageNet and Downstream Image Classification Evaluation
│   ├── 1.6.2 — Comparing ViT with CNN Baselines at Different Pre-training Scales
│   ├── 1.6.3 — Data Requirement and Computational Efficiency Comparisons
│   ├── 1.6.4 — Transfer to Small Image Classification Datasets
│   ├── 1.6.5 — Position Embedding, Attention Distance and Learned Feature Visualizations
│   └── 1.6.6 — Interpreting Comparative Results and Data-Scale Limitations
│
└── Lesson 1.7 — Practical Vision Transformer and Research Impact
    ├── 1.7.1 — Constructing a Small Patch-Tokenization Example
    ├── 1.7.2 — Tracing a 224 by 224 Image with 16 by 16 Patches
    ├── 1.7.3 — Visualizing Attention Relationships and Classification Output
    ├── 1.7.4 — Experimenting with Patch Size and Training Data Availability
    ├── 1.7.5 — Distinguishing Original ViT from Later Hierarchical and Data-Efficient Variants
    └── 1.7.6 — Influence on Modern Vision and Multimodal Architectures
```
