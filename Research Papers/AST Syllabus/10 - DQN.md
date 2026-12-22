# Research Paper 10 — DQN

**Paper:** Human-level control through deep reinforcement learning

**Authors:** Volodymyr Mnih et al. (2015)

**Original paper:** https://www.nature.com/articles/nature14236

**Lessons:** 8 · **Sublessons:** 48

**Level:** Level 1 — Beginner friendly

```text
01. DQN
│
├── Lesson 1.1 — Research Background and Reinforcement Learning
│   ├── 1.1.1 — Agent, Environment, Observation, Action and Reward
│   ├── 1.1.2 — Episodes and Sequential Decision-Making
│   ├── 1.1.3 — Discounted Return and Long-Term Reward
│   ├── 1.1.4 — Policies and Exploration versus Exploitation
│   ├── 1.1.5 — Handcrafted State Features versus Learning from Pixels
│   └── 1.1.6 — The Paper's End-to-End Deep Reinforcement Learning Hypothesis
│
├── Lesson 1.2 — Q-Learning Foundations
│   ├── 1.2.1 — State-Action Value Function
│   ├── 1.2.2 — Bellman Optimality Equation
│   ├── 1.2.3 — Computing a One-Step Temporal-Difference Target
│   ├── 1.2.4 — Temporal-Difference Error
│   ├── 1.2.5 — Tabular Q-Learning Update with a Numerical Example
│   └── 1.2.6 — Challenges of Tabular Values in Large Observation Spaces
│
├── Lesson 1.3 — Deep Q-Network Architecture
│   ├── 1.3.1 — Preparing Atari Observations and Stacking Frames
│   ├── 1.3.2 — Convolutional Features from Game Screens
│   ├── 1.3.3 — Fully Connected Feature Transformation
│   ├── 1.3.4 — One Q-Value per Available Discrete Action
│   ├── 1.3.5 — Selecting Actions through an Epsilon-Greedy Policy
│   └── 1.3.6 — Tracing Pixel Inputs into Estimated Future Returns
│
├── Lesson 1.4 — Experience Replay
│   ├── 1.4.1 — Collecting Transition Tuples from Interaction
│   ├── 1.4.2 — Recording Terminal Transitions and Reward
│   ├── 1.4.3 — Replay Buffer Capacity and FIFO Replacement
│   ├── 1.4.4 — Uniform Random Mini-Batch Sampling
│   ├── 1.4.5 — Reusing Experiences and Reducing Temporal Correlation
│   └── 1.4.6 — Tracing Replay Samples into a Training Batch
│
├── Lesson 1.5 — Target Network and DQN Objective
│   ├── 1.5.1 — Online Network versus Frozen Target Network
│   ├── 1.5.2 — Maximum Target Q-Value for the Next State
│   ├── 1.5.3 — Terminal versus Nonterminal Target Calculation
│   ├── 1.5.4 — Squared Temporal-Difference Loss and Error Clipping in the Original Training Method
│   ├── 1.5.5 — Backpropagation through Selected Online Action Values
│   └── 1.5.6 — Periodic Target Parameter Copying and a Numerical Update Example
│
├── Lesson 1.6 — Complete DQN Training Algorithm
│   ├── 1.6.1 — Initializing Networks and Replay Memory
│   ├── 1.6.2 — Epsilon-Greedy Interaction and Experience Collection
│   ├── 1.6.3 — Frame Preprocessing, Action Repetition and Reward Clipping
│   ├── 1.6.4 — Sampling Batches and Calculating Bootstrapped Targets
│   ├── 1.6.5 — Updating Online Parameters and Synchronizing the Target Network
│   └── 1.6.6 — Tracing a Full Observe-Act-Learn Iteration
│
├── Lesson 1.7 — Original Atari Experiments and Evaluation
│   ├── 1.7.1 — Arcade Learning Environment and the Forty-Nine Game Evaluation
│   ├── 1.7.2 — Training and Test Protocols
│   ├── 1.7.3 — Human, Random and Previous Algorithm Baselines
│   ├── 1.7.4 — Human-Normalized Score and Cross-Game Interpretation
│   ├── 1.7.5 — Learning Curves, Representation Analysis and Replay Ablations
│   └── 1.7.6 — Limitations of Aggregated Human-Level Performance Claims
│
└── Lesson 1.8 — Practical DQN Demonstration and Research Impact
    ├── 1.8.1 — Setting Up a Small Discrete-Action Learning Environment
    ├── 1.8.2 — Visualizing Q-Values and Epsilon-Greedy Actions
    ├── 1.8.3 — Tracking Episodic Returns and Stable Evaluation
    ├── 1.8.4 — Maximization Bias, Sample Efficiency and Sparse Reward Challenges
    ├── 1.8.5 — Distinguishing Original DQN from Double DQN, Dueling DQN and Prioritized Replay
    └── 1.8.6 — Influence on Deep Reinforcement Learning Research
```
