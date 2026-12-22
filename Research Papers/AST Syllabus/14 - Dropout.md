# Research Paper 14 — Dropout

**Paper:** Dropout: A Simple Way to Prevent Neural Networks from Overfitting

**Authors:** Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever and Ruslan Salakhutdinov (2014)

**Original paper:** https://jmlr.org/papers/v15/srivastava14a.html

**Lessons:** 6 · **Sublessons:** 36

**Level:** Level 1 — Beginner friendly

```text
01. Dropout
│
├── Lesson 1.1 — Research Background and Neural Network Overfitting
│   ├── 1.1.1 — Training and Test Data Separation
│   ├── 1.1.2 — Model Capacity and Generalization Error
│   ├── 1.1.3 — Recognizing Overfitting in Learning Curves
│   ├── 1.1.4 — Ensemble Averaging and Its Computational Cost
│   ├── 1.1.5 — Co-Adaptation of Hidden Units
│   └── 1.1.6 — The Paper's Randomized Regularization Hypothesis
│
├── Lesson 1.2 — Dropout Masking and Forward Computation
│   ├── 1.2.1 — Bernoulli Random Variables and Keep Probability
│   ├── 1.2.2 — Independent Random Masks for Hidden Units
│   ├── 1.2.3 — Removing Unit Activations and Their Outgoing Contributions
│   ├── 1.2.4 — Elementwise Multiplication of Activations and Masks
│   ├── 1.2.5 — Sampling Different Thinned Networks across Training Examples
│   └── 1.2.6 — Worked Numerical Forward Pass with a Dropout Mask
│
├── Lesson 1.3 — Training, Backpropagation and Parameter Updates
│   ├── 1.3.1 — Computing Predictions with Sampled Subnetworks
│   ├── 1.3.2 — Calculating Loss on Masked Forward Activations
│   ├── 1.3.3 — Gradient Flow through Retained versus Dropped Units
│   ├── 1.3.4 — Sharing Weights across Sampled Networks
│   ├── 1.3.5 — Learning Rate and Max-Norm Constraint in the Original Experiments
│   └── 1.3.6 — Tracing a Complete Dropout Training Step
│
├── Lesson 1.4 — Inference Scaling and Approximate Model Averaging
│   ├── 1.4.1 — Why Training-Time Masking Changes Expected Activations
│   ├── 1.4.2 — Computing Expected Output with Keep Probability
│   ├── 1.4.3 — Original Test-Time Weight Scaling
│   ├── 1.4.4 — Modern Inverted Dropout and Unscaled Inference
│   ├── 1.4.5 — Monte Carlo Averaging versus Deterministic Approximation
│   └── 1.4.6 — Worked Comparison of Training and Inference Activation Scales
│
├── Lesson 1.5 — Paper Experiments and Regularization Analysis
│   ├── 1.5.1 — Original MNIST and Other Vision Classification Experiments
│   ├── 1.5.2 — Applications to Speech and Text Classification Tasks
│   ├── 1.5.3 — Comparing Models with and without Dropout
│   ├── 1.5.4 — Effects of Keep Probability, Data Size and Model Capacity
│   ├── 1.5.5 — Empirical Comparison of Weight Scaling and Sampled Model Averaging
│   └── 1.5.6 — Dropout in Restricted Boltzmann Machines and Original Scope
│
└── Lesson 1.6 — Practical Dropout Demonstration and Research Impact
    ├── 1.6.1 — Designing a Small Train-Validation Experiment
    ├── 1.6.2 — Visualizing Activation Masks and Gradient Paths
    ├── 1.6.3 — Comparing Learning Curves at Different Keep Probabilities
    ├── 1.6.4 — Checking Evaluation Mode and Reproducible Inference
    ├── 1.6.5 — Underfitting, Optimization Trade-offs and Appropriate Layer Placement
    └── 1.6.6 — Distinguishing Original Dropout from Later Variants and Uncertainty Estimation
```
