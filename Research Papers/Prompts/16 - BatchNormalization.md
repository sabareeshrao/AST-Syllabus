===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.1 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.1 — Research Background and Deep Network Training
│   │   ├── 1.1.1 — Layer Activations and Input Distributions
│   │   ├── 1.1.2 — Mini-Batch Gradient Descent
│   │   ├── 1.1.3 — Changing Activation Statistics during Weight Updates
│   │   ├── 1.1.4 — Saturation and Gradient Propagation
│   │   ├── 1.1.5 — Internal Covariate Shift as the Authors' Original Motivation
│   │   └── 1.1.6 — The Paper's Proposal to Normalize Within the Network
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.2 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.2 — Batch Normalization Statistics and Transformation
│   │   ├── 1.2.1 — Computing the Mini-Batch Mean for Each Feature
│   │   ├── 1.2.2 — Computing the Mini-Batch Variance
│   │   ├── 1.2.3 — Subtracting the Mean and Dividing by the Stabilized Standard Deviation
│   │   ├── 1.2.4 — Learnable Scale Gamma and Shift Beta
│   │   ├── 1.2.5 — Recovering Identity Transformations through Learned Parameters
│   │   └── 1.2.6 — Worked Numerical Normalization and Affine Transformation Example
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.3 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.3 — Training-Time Forward and Backward Computation
│   │   ├── 1.3.1 — Inserting Batch Normalization before Nonlinear Activations
│   │   ├── 1.3.2 — Computing Statistics from the Current Mini-Batch
│   │   ├── 1.3.3 — Coupling Samples through Shared Batch Statistics
│   │   ├── 1.3.4 — Backpropagating through Mean, Variance and Normalization
│   │   ├── 1.3.5 — Updating Gamma, Beta and Upstream Network Weights
│   │   └── 1.3.6 — Tracing One Complete Training Iteration
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.4 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.4 — Inference Statistics and Convolutional Networks
│   │   ├── 1.4.1 — Estimating Population Statistics from Training Batches
│   │   ├── 1.4.2 — Using Fixed Statistics for Single-Example Inference
│   │   ├── 1.4.3 — Combining Normalization and Learned Affine Parameters
│   │   ├── 1.4.4 — Normalization per Feature Channel in Convolutional Layers
│   │   ├── 1.4.5 — Pooling Statistics across Batch and Spatial Dimensions
│   │   └── 1.4.6 — Worked Comparison of Training and Inference Tensor Transformations
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.5 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.5 — Original Experiments and Optimization Effects
│   │   ├── 1.5.1 — Training Saturating and Non-Saturating Networks
│   │   ├── 1.5.2 — Batch-Normalized Inception Architecture
│   │   ├── 1.5.3 — Higher Learning Rates and Reduced Initialization Sensitivity
│   │   ├── 1.5.4 — Training Speed and ImageNet Accuracy Comparisons
│   │   ├── 1.5.5 — Effects on Regularization and Dropout Requirements
│   │   └── 1.5.6 — Distinguishing the Original Explanatory Hypothesis from Later Optimization Evidence
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===

Subject Neural Network Normalization

Research paper: Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (2015)
Original paper: https://arxiv.org/abs/1502.03167

create lesson 1.6 section:
```
01. BatchNormalization
```

Level 1 Beginner friendly only

```
Lesson 1.6 — Practical Normalization Demonstration and Research Impact
│   │   ├── 1.6.1 — Visualizing Activation Distributions Before and After Normalization
│   │   ├── 1.6.2 — Implementing a Small Batch Normalization Layer
│   │   ├── 1.6.3 — Validating Affine Parameters and Evaluation Mode
│   │   ├── 1.6.4 — Examining Small-Batch and Distribution-Shift Failure Cases
│   │   ├── 1.6.5 — Comparing Batch Normalization with Layer, Group and Instance Normalization
│   │   └── 1.6.6 — Influence on Deep Network Training and Modern Architecture Choices
```

Maintain high-quality SVG diagrams that visually explain actual mechanisms, calculations, data flows and transformations. Do not substitute text inside boxes for meaningful visual explanations. Keep all cards static, non-interactive, readable and reasonably short. Avoid repetition, filler and unnecessary card splitting.

===
