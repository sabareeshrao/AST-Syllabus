# Research Paper 08 — U-Net

**Paper:** U-Net: Convolutional Networks for Biomedical Image Segmentation

**Authors:** Olaf Ronneberger, Philipp Fischer and Thomas Brox (2015)

**Original paper:** https://arxiv.org/abs/1505.04597

**Lessons:** 7 · **Sublessons:** 42

**Level:** Level 1 — Beginner friendly

```text
01. U-Net
│
├── Lesson 1.1 — Research Background and Biomedical Image Segmentation
│   ├── 1.1.1 — Images as Pixel Grids and Channels
│   ├── 1.1.2 — Image Classification versus Pixel-Level Segmentation
│   ├── 1.1.3 — Semantic Masks, Foreground and Cell Boundaries
│   ├── 1.1.4 — Context versus Precise Spatial Localization
│   ├── 1.1.5 — Small Annotated Microscopy Datasets and Sliding-Window Limitations
│   └── 1.1.6 — The Paper's U-Shaped Architecture and Training Hypothesis
│
├── Lesson 1.2 — Contracting Path and Feature Extraction
│   ├── 1.2.1 — Convolution Kernels and ReLU Activations
│   ├── 1.2.2 — Valid Convolutions and Spatial Size Calculations
│   ├── 1.2.3 — Paired Convolutions at Each Resolution
│   ├── 1.2.4 — Max-Pooling and Channel Expansion
│   ├── 1.2.5 — Receptive Field Growth and Context Aggregation
│   └── 1.2.6 — Tracing Image Tensors into Bottleneck Features
│
├── Lesson 1.3 — Expanding Path and Skip Connections
│   ├── 1.3.1 — Upsampling and Up-Convolution
│   ├── 1.3.2 — Reducing Channels during Resolution Recovery
│   ├── 1.3.3 — Cropping Encoder Features to Match Decoder Shapes
│   ├── 1.3.4 — Concatenating Encoder and Decoder Features
│   ├── 1.3.5 — Restoring Spatial Detail with Paired Convolutions
│   └── 1.3.6 — Worked Decoder Stage with Tensor Shape Calculations
│
├── Lesson 1.4 — Complete Original U-Net Architecture and Prediction
│   ├── 1.4.1 — Contracting Path, Bottleneck and Expanding Path Composition
│   ├── 1.4.2 — Tracing the Original 572 by 572 Input to 388 by 388 Output
│   ├── 1.4.3 — One-by-One Convolution for Pixel Class Scores
│   ├── 1.4.4 — Pixelwise Softmax and Mask Assignment
│   ├── 1.4.5 — Overlap-Tile Inference and Mirrored Boundary Context
│   └── 1.4.6 — Distinguishing Original Valid Convolution from Modern Same-Padding U-Nets
│
├── Lesson 1.5 — Training with Few Annotated Images
│   ├── 1.5.1 — Preparing Pixelwise Ground-Truth Masks
│   ├── 1.5.2 — Weighted Pixelwise Cross-Entropy
│   ├── 1.5.3 — Class-Frequency Weighting
│   ├── 1.5.4 — Distance-Based Border Weights for Touching Objects
│   ├── 1.5.5 — Elastic Deformation and Label-Preserving Augmentation
│   └── 1.5.6 — Original Optimization and Variance-Aware Initialization
│
├── Lesson 1.6 — Paper Experiments and Evaluation
│   ├── 1.6.1 — ISBI Electron Microscopy Neuronal Segmentation Task
│   ├── 1.6.2 — Foreground and Boundary Prediction Evaluation
│   ├── 1.6.3 — 2015 Light Microscopy Cell Segmentation Challenges
│   ├── 1.6.4 — Intersection-over-Union Interpretation and Challenge Metrics
│   ├── 1.6.5 — Comparing the Original Results with Sliding-Window Methods
│   └── 1.6.6 — Inference Efficiency, Dataset Scope and Experimental Limitations
│
└── Lesson 1.7 — Practical U-Net Demonstration and Research Impact
    ├── 1.7.1 — Constructing a Small U-Shaped Segmentation Network
    ├── 1.7.2 — Tracing an Image through Skip-Connected Feature Maps
    ├── 1.7.3 — Visualizing Predicted Masks against Ground Truth
    ├── 1.7.4 — Calculating Pixel-Level Intersection-over-Union and Dice as Evaluation Extensions
    ├── 1.7.5 — Failure Cases at Small Structures, Touching Cells and Domain Shifts
    └── 1.7.6 — Distinguishing Original U-Net from Later Medical and Generative Model Variants
```
