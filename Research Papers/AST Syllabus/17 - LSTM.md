# Research Paper 17 — LSTM

**Paper:** Long Short-Term Memory

**Authors:** Sepp Hochreiter and Jürgen Schmidhuber (1997)

**Original paper:** https://doi.org/10.1162/neco.1997.9.8.1735

**Lessons:** 7 · **Sublessons:** 42

**Level:** Level 1 — Beginner friendly

```text
01. LSTM
│
├── Lesson 1.1 — Research Background and Long-Term Dependency Learning
│   ├── 1.1.1 — Sequential Inputs, Recurrent Connections and Hidden States
│   ├── 1.1.2 — Unrolling a Recurrent Network across Time
│   ├── 1.1.3 — Short-Term Activation Memory versus Learned Weights
│   ├── 1.1.4 — Long Delays between Relevant Inputs and Desired Outputs
│   ├── 1.1.5 — Limitations of Earlier Recurrent Learning Algorithms
│   └── 1.1.6 — The Original LSTM Research Hypothesis
│
├── Lesson 1.2 — Vanishing Error Signals and Constant Error Carousel
│   ├── 1.2.1 — Chain Rule across Recurrent Time Steps
│   ├── 1.2.2 — Repeated Multiplication of Recurrent Derivatives
│   ├── 1.2.3 — Numerical Example of Decaying and Growing Gradients
│   ├── 1.2.4 — Linear Cell State with a Unit Self-Connection
│   ├── 1.2.5 — Preserving the Direct Error Signal across Time
│   └── 1.2.6 — Constant Error Carousel and Its Limits outside the Protected Path
│
├── Lesson 1.3 — Original LSTM Memory Cell and Multiplicative Gates
│   ├── 1.3.1 — Memory Cell Input Candidate
│   ├── 1.3.2 — Input Gate and Controlling Writes to the Cell
│   ├── 1.3.3 — Additive Internal State Update with Unit Self-Connection
│   ├── 1.3.4 — Output Gate and Controlling Access to Stored Information
│   ├── 1.3.5 — Memory Cell Activation and Output Transformation
│   └── 1.3.6 — Distinguishing the 1997 Cell from the Later Forget-Gate Architecture
│
├── Lesson 1.4 — Memory Blocks and Sequence Data Flow
│   ├── 1.4.1 — Grouping Memory Cells with Shared Gate Units
│   ├── 1.4.2 — Incoming Signals from Inputs and Recurrent Outputs
│   ├── 1.4.3 — Computing Input and Output Gate Activations
│   ├── 1.4.4 — Propagating Cell States across Multiple Time Steps
│   ├── 1.4.5 — Storing and Retrieving a Marker after a Long Delay
│   └── 1.4.6 — Worked Numerical Trace of an Original LSTM Memory Cell
│
├── Lesson 1.5 — Learning Algorithm and Gradient Flow
│   ├── 1.5.1 — Sequence Prediction Error and Weight Updates
│   ├── 1.5.2 — Gradient Flow through the Constant Error Carousel
│   ├── 1.5.3 — Gradients through Input and Output Gates
│   ├── 1.5.4 — Local and Truncated Error Propagation in the Original Method
│   ├── 1.5.5 — Computational Complexity per Time Step and Weight
│   └── 1.5.6 — Comparing Original Learning Rules with Common Modern Backpropagation through Time
│
├── Lesson 1.6 — Original Artificial Sequence Experiments
│   ├── 1.6.1 — Temporal Dependency Tasks with Long Time Lags
│   ├── 1.6.2 — Local and Distributed Pattern Representations
│   ├── 1.6.3 — Real-Valued and Noisy Sequence Inputs
│   ├── 1.6.4 — Comparisons with Earlier Recurrent Learning Algorithms
│   ├── 1.6.5 — Analyzing Successful Runs and Learning Speed
│   └── 1.6.6 — Interpreting the Reported Thousand-Step Dependency Results and Their Scope
│
└── Lesson 1.7 — Modern LSTM Extension and Research Impact
    ├── 1.7.1 — Why a Learnable Forget Gate Was Introduced Later
    ├── 1.7.2 — Modern Input, Forget and Output Gates
    ├── 1.7.3 — Modern Cell State and Hidden State Equations
    ├── 1.7.4 — Worked Modern LSTM Sequence Example
    ├── 1.7.5 — Sequential Computation Costs and Remaining Long-Range Challenges
    └── 1.7.6 — Distinguishing Original LSTM from Later LSTM, GRU and Transformer Models
```
