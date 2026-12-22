===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.1 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.1 — Research Background and Model Adaptation
│   │   ├── 1.1.1 — Pre-trained Language Model Parameters
│   │   ├── 1.1.2 — Full Fine-Tuning and Task-Specific Checkpoints
│   │   ├── 1.1.3 — Gradient and Optimizer State Memory Requirements
│   │   ├── 1.1.4 — Prior Parameter-Efficient Adaptation Approaches
│   │   ├── 1.1.5 — Low Intrinsic Dimension as Motivation
│   │   └── 1.1.6 — The Paper's Low-Rank Weight-Update Hypothesis
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.2 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.2 — Low-Rank Matrix Adaptation Fundamentals
│   │   ├── 1.2.1 — Weight Matrices and Linear Transformations
│   │   ├── 1.2.2 — Matrix Rank and Independent Directions
│   │   ├── 1.2.3 — Full Weight Update versus Low-Rank Update
│   │   ├── 1.2.4 — Representing a Weight Delta as the Product of Two Thin Matrices
│   │   ├── 1.2.5 — Computing Trainable Parameters for a Chosen Rank
│   │   └── 1.2.6 — Worked Low-Rank Matrix Multiplication and Parameter Savings
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.3 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.3 — LoRA Forward Computation and Initialization
│   │   ├── 1.3.1 — Freezing the Original Weight Matrix
│   │   ├── 1.3.2 — Adding a Trainable Low-Rank Residual Branch
│   │   ├── 1.3.3 — Matrix A and Matrix B Dimensions for a Linear Layer
│   │   ├── 1.3.4 — Random Initialization of A and Zero Initialization of B
│   │   ├── 1.3.5 — Scaling the Adaptation by Alpha Divided by Rank
│   │   └── 1.3.6 — Tracing the Combined Original and Adaptation Outputs Numerically
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.4 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.4 — Applying LoRA to Transformer Models
│   │   ├── 1.4.1 — Attention Query, Key, Value and Output Projection Matrices
│   │   ├── 1.4.2 — Selecting Which Weight Matrices Receive Adapters
│   │   ├── 1.4.3 — Original Paper's Attention Projection Choices and Rank Experiments
│   │   ├── 1.4.4 — Backpropagating Only into Low-Rank Parameter Matrices
│   │   ├── 1.4.5 — Frozen Model Memory versus Trainable Optimizer State
│   │   └── 1.4.6 — Comparing Adaptation Parameter Budgets across Target Layers
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.5 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.5 — Training, Adapter Storage and Inference
│   │   ├── 1.5.1 — Initializing from Pre-trained Model Weights
│   │   ├── 1.5.2 — Optimizing Low-Rank Parameters with Downstream Task Loss
│   │   ├── 1.5.3 — Saving Small Task-Specific Adapter Checkpoints
│   │   ├── 1.5.4 — Merging the Scaled Weight Delta into the Base Matrix
│   │   ├── 1.5.5 — Demonstrating Mathematical Equivalence of Merged and Unmerged Inference
│   │   └── 1.5.6 — Switching Adaptations and Understanding Merge Precision Trade-offs
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.6 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.6 — Original Experiments and Rank Analysis
│   │   ├── 1.6.1 — Evaluating RoBERTa, DeBERTa, GPT-2 and GPT-3 Adaptation
│   │   ├── 1.6.2 — Comparing Full Fine-Tuning, Adapters and Other Baselines
│   │   ├── 1.6.3 — Trainable Parameter, Memory and Throughput Comparisons
│   │   ├── 1.6.4 — Comparing Target Projection Matrices at Matched Parameter Budgets
│   │   ├── 1.6.5 — Analyzing Low-Rank Subspaces and Rank Sensitivity
│   │   └── 1.6.6 — Interpretation and Scope of the Paper's Reported Efficiency Gains
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Parameter-Efficient Fine-Tuning

Research paper: LoRA: Low-Rank Adaptation of Large Language Models (2021)
Original paper: https://arxiv.org/abs/2106.09685

create lesson 1.7 section:
```
01. LoRA
```

Level 1 Beginner friendly only

```
Lesson 1.7 — Practical LoRA Demonstration and Research Impact
│   │   ├── 1.7.1 — Building a Small Frozen Linear Layer with a Low-Rank Branch
│   │   ├── 1.7.2 — Verifying Trainable and Frozen Parameter Counts
│   │   ├── 1.7.3 — Training and Saving a Small Task Adapter
│   │   ├── 1.7.4 — Checking Numerical Equivalence after Merging
│   │   ├── 1.7.5 — Choosing Rank, Scaling and Target Layers through Validation
│   │   └── 1.7.6 — Distinguishing Original LoRA from QLoRA and Later Low-Rank Variants
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===
