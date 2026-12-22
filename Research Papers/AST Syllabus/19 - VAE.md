# Research Paper 19 — VAE

**Paper:** Auto-Encoding Variational Bayes

**Authors:** Diederik P. Kingma and Max Welling (2013)

**Original paper:** https://arxiv.org/abs/1312.6114

**Lessons:** 8 · **Sublessons:** 48

**Level:** Level 1 — Beginner friendly

```text
01. VAE
│
├── Lesson 1.1 — Research Background and Latent Variable Models
│   ├── 1.1.1 — Observed Data and Hidden Continuous Variables
│   ├── 1.1.2 — Probability Distributions, Joint Density and Conditional Density
│   ├── 1.1.3 — Prior, Likelihood and Posterior through Bayes' Rule
│   ├── 1.1.4 — Marginal Likelihood and Integrating Out Latent Variables
│   ├── 1.1.5 — Why Exact Posterior Inference Can Be Intractable
│   └── 1.1.6 — The Paper's Research Goal of Scalable Variational Learning
│
├── Lesson 1.2 — Variational Inference and Evidence Lower Bound
│   ├── 1.2.1 — Approximating the True Posterior with a Tractable Distribution
│   ├── 1.2.2 — Kullback-Leibler Divergence as a Distribution Discrepancy
│   ├── 1.2.3 — Decomposing Log Evidence into a Lower Bound and a KL Gap
│   ├── 1.2.4 — Expected Reconstruction Log-Likelihood
│   ├── 1.2.5 — KL Regularization toward the Prior
│   └── 1.2.6 — Worked Interpretation of the Reconstruction and KL Trade-off
│
├── Lesson 1.3 — Variational Autoencoder Architecture
│   ├── 1.3.1 — Recognition Model Mapping Data to Distribution Parameters
│   ├── 1.3.2 — Encoder Outputs for Latent Mean and Log Variance
│   ├── 1.3.3 — Sampling from a Continuous Latent Representation
│   ├── 1.3.4 — Generative Decoder Mapping Latents to Observation Distributions
│   ├── 1.3.5 — Bernoulli and Gaussian Observation Likelihoods
│   └── 1.3.6 — Tracing Input Data, Posterior Parameters, Sample and Reconstruction
│
├── Lesson 1.4 — Reparameterization Trick and Gradient Flow
│   ├── 1.4.1 — Why Direct Random Sampling Complicates Parameter Gradients
│   ├── 1.4.2 — Standard Normal Auxiliary Noise
│   ├── 1.4.3 — Transforming Noise with Learned Mean and Standard Deviation
│   ├── 1.4.4 — Computing a Sample from Mean, Scale and Fixed Noise
│   ├── 1.4.5 — Differentiating through the Deterministic Sampling Transformation
│   └── 1.4.6 — Worked Scalar and Vector Reparameterization Examples
│
├── Lesson 1.5 — Stochastic Gradient Variational Bayes
│   ├── 1.5.1 — Estimating Expected Log-Likelihood with Monte Carlo Samples
│   ├── 1.5.2 — Analytical KL for a Diagonal Gaussian against a Standard Gaussian
│   ├── 1.5.3 — Computing the Per-Example Negative ELBO
│   ├── 1.5.4 — Optimizing Encoder and Decoder Parameters Jointly
│   ├── 1.5.5 — Aggregating Objectives across Mini-Batches
│   └── 1.5.6 — Tracing One Auto-Encoding Variational Bayes Training Iteration
│
├── Lesson 1.6 — Latent Space, Reconstruction and Generation
│   ├── 1.6.1 — Encoding Observations into Approximate Posteriors
│   ├── 1.6.2 — Reconstructing an Input from Posterior Samples
│   ├── 1.6.3 — Generating New Observations from Prior Samples
│   ├── 1.6.4 — Interpolating and Visualizing Continuous Latent Coordinates
│   ├── 1.6.5 — Distinguishing Latent Regularization from Reconstruction Quality
│   └── 1.6.6 — Understanding Posterior Collapse and the Limits of Gaussian Assumptions
│
├── Lesson 1.7 — Original Experiments and Evaluation
│   ├── 1.7.1 — MNIST and Frey Face Image Data
│   ├── 1.7.2 — Learning Low-Dimensional Latent Representations
│   ├── 1.7.3 — Visualizing Learned Generative Manifolds
│   ├── 1.7.4 — Marginal Likelihood and Variational Lower Bound Comparisons
│   ├── 1.7.5 — Assessing Recognition Model Efficiency on Large Datasets
│   └── 1.7.6 — Interpreting Original Experimental Results without Treating Reconstructions as Independent Samples
│
└── Lesson 1.8 — Practical VAE Demonstration and Research Impact
    ├── 1.8.1 — Building a Small Encoder and Probabilistic Decoder
    ├── 1.8.2 — Calculating Reconstruction and KL Terms on a Toy Example
    ├── 1.8.3 — Tracing Gradients through Reparameterization
    ├── 1.8.4 — Comparing Deterministic Autoencoder and VAE Latent Spaces
    ├── 1.8.5 — Distinguishing the Original VAE from Beta-VAE, VQ-VAE and Later Extensions
    └── 1.8.6 — Influence on Probabilistic Representation Learning and Generative Models
```
