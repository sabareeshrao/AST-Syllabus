# Machine Learning — Syllabus

**AST-style hierarchical knowledge tree | Beginner → Advanced → Production Machine Learning**

## Complete syllabus tree

```text
Machine Learning
│
├── 01. Machine Learning Foundations
│   │
│   ├── Lesson 1.1 — Introduction to Machine Learning
│   │   ├── 1.1.1 — What Is Learning?
│   │   ├── 1.1.2 — What Is Machine Learning?
│   │   ├── 1.1.3 — Traditional Programming versus Machine Learning
│   │   ├── 1.1.4 — Learning Patterns from Observations
│   │   ├── 1.1.5 — Training and Prediction
│   │   └── 1.1.6 — Capabilities and Limitations of Machine Learning
│   │
│   ├── Lesson 1.2 — Anatomy of a Machine Learning Problem
│   │   ├── 1.2.1 — Observations and Samples
│   │   ├── 1.2.2 — Features and Input Variables
│   │   ├── 1.2.3 — Labels and Target Variables
│   │   ├── 1.2.4 — Feature Space and Target Space
│   │   ├── 1.2.5 — Learning Functions and Model Parameters
│   │   └── 1.2.6 — Predictions, Errors and Learning Objectives
│   │
│   ├── Lesson 1.3 — Types of Machine Learning
│   │   ├── 1.3.1 — Supervised Learning
│   │   ├── 1.3.2 — Unsupervised Learning
│   │   ├── 1.3.3 — Semi-Supervised Learning
│   │   ├── 1.3.4 — Self-Supervised Learning
│   │   ├── 1.3.5 — Reinforcement Learning
│   │   └── 1.3.6 — Selecting a Learning Paradigm
│   │
│   ├── Lesson 1.4 — Machine Learning Problem Categories
│   │   ├── 1.4.1 — Regression Problems
│   │   ├── 1.4.2 — Binary and Multiclass Classification
│   │   ├── 1.4.3 — Clustering Problems
│   │   ├── 1.4.4 — Dimensionality Reduction
│   │   ├── 1.4.5 — Anomaly Detection
│   │   ├── 1.4.6 — Ranking and Recommendation
│   │   └── 1.4.7 — Forecasting and Sequential Prediction
│   │
│   └── Lesson 1.5 — Machine Learning Lifecycle
│       ├── 1.5.1 — Problem Formulation
│       ├── 1.5.2 — Data Acquisition and Understanding
│       ├── 1.5.3 — Data Preparation
│       ├── 1.5.4 — Model Training and Validation
│       ├── 1.5.5 — Model Evaluation and Selection
│       ├── 1.5.6 — Deployment and Inference
│       └── 1.5.7 — Monitoring and Continuous Improvement
│
├── 02. Fundamental Learning Mechanisms
│   │
│   ├── Lesson 2.1 — Models and Hypothesis Functions
│   │   ├── 2.1.1 — Mathematical Functions as Predictive Models
│   │   ├── 2.1.2 — Input-to-Output Mapping
│   │   ├── 2.1.3 — Hypothesis Spaces
│   │   ├── 2.1.4 — Parameters and Hyperparameters
│   │   └── 2.1.5 — Model Capacity and Expressiveness
│   │
│   ├── Lesson 2.2 — Learning Through Error Minimization
│   │   ├── 2.2.1 — Actual and Predicted Values
│   │   ├── 2.2.2 — Prediction Residuals
│   │   ├── 2.2.3 — Individual Sample Loss
│   │   ├── 2.2.4 — Dataset-Level Objective Functions
│   │   ├── 2.2.5 — Parameter Adjustment
│   │   └── 2.2.6 — Iterative Model Improvement
│   │
│   ├── Lesson 2.3 — Training, Validation and Testing
│   │   ├── 2.3.1 — Learning from Training Data
│   │   ├── 2.3.2 — Validation Data and Model Decisions
│   │   ├── 2.3.3 — Independent Test Data
│   │   ├── 2.3.4 — Unseen Data and Generalization
│   │   ├── 2.3.5 — Baseline Models
│   │   └── 2.3.6 — Why Training Accuracy Is Insufficient
│   │
│   ├── Lesson 2.4 — Underfitting and Overfitting
│   │   ├── 2.4.1 — Learning Signal versus Noise
│   │   ├── 2.4.2 — Insufficient Model Capacity
│   │   ├── 2.4.3 — Excessive Model Complexity
│   │   ├── 2.4.4 — Training and Validation Error Patterns
│   │   ├── 2.4.5 — Complexity and Generalization Trade-Offs
│   │   └── 2.4.6 — Introduction to Regularization
│   │
│   └── Lesson 2.5 — Assumptions and Boundaries of Learning
│       ├── 2.5.1 — Inductive Bias
│       ├── 2.5.2 — Representative Training Data
│       ├── 2.5.3 — Independent and Identically Distributed Observations
│       ├── 2.5.4 — Distribution Shift
│       ├── 2.5.5 — Correlation versus Causation
│       └── 2.5.6 — No Free Lunch Principle and Model Choice
│
├── 03. Python Programming for Machine Learning
│   │
│   ├── Lesson 3.1 — Machine Learning Development Environment
│   │   ├── 3.1.1 — Python Interpreter and Execution
│   │   ├── 3.1.2 — Installing Python Packages
│   │   ├── 3.1.3 — Virtual Environments and Dependencies
│   │   ├── 3.1.4 — Jupyter Notebook Fundamentals
│   │   ├── 3.1.5 — NumPy, pandas and scikit-learn Ecosystem
│   │   └── 3.1.6 — Reproducible Development Environments
│   │
│   ├── Lesson 3.2 — Variables, Data Types and Expressions
│   │   ├── 3.2.1 — Variables and Assignment
│   │   ├── 3.2.2 — Integers and Floating-Point Numbers
│   │   ├── 3.2.3 — Strings, Booleans and None
│   │   ├── 3.2.4 — Arithmetic and Comparison Operators
│   │   ├── 3.2.5 — Boolean Expressions and Type Conversion
│   │   └── 3.2.6 — Floating-Point Precision
│   │
│   ├── Lesson 3.3 — Collections and Data Representation
│   │   ├── 3.3.1 — Lists and Nested Lists
│   │   ├── 3.3.2 — Tuples and Immutable Values
│   │   ├── 3.3.3 — Dictionaries and Key-Value Records
│   │   ├── 3.3.4 — Sets and Unique Values
│   │   └── 3.3.5 — Indexing, Slicing and Collection Transformation
│   │
│   ├── Lesson 3.4 — Control Flow and Functions
│   │   ├── 3.4.1 — Conditional Statements
│   │   ├── 3.4.2 — Loops and Iteration
│   │   ├── 3.4.3 — List Comprehensions
│   │   ├── 3.4.4 — Function Definitions and Arguments
│   │   ├── 3.4.5 — Return Values and Scope
│   │   └── 3.4.6 — Implementing Reusable Mathematical Functions
│   │
│   ├── Lesson 3.5 — Modules, Classes and Model Interfaces
│   │   ├── 3.5.1 — Importing Modules and Packages
│   │   ├── 3.5.2 — Classes, Objects and Instance Attributes
│   │   ├── 3.5.3 — Constructors and Methods
│   │   ├── 3.5.4 — Model State and Learned Parameters
│   │   ├── 3.5.5 — fit, predict and transform Interfaces
│   │   └── 3.5.6 — Creating a Simple Estimator Class
│   │
│   └── Lesson 3.6 — Debugging and Reliable Python Computation
│       ├── 3.6.1 — Runtime Errors and Tracebacks
│       ├── 3.6.2 — Exception Handling
│       ├── 3.6.3 — Assertions and Input Validation
│       ├── 3.6.4 — Debugging Numerical Calculations
│       └── 3.6.5 — Testing Mathematical and Model Functions
│
├── 04. Numerical Computing and Data Handling
│   │
│   ├── Lesson 4.1 — NumPy Arrays and Tensor Shapes
│   │   ├── 4.1.1 — Scalars, Vectors and Multidimensional Arrays
│   │   ├── 4.1.2 — Array Shape, Dimensions and Axes
│   │   ├── 4.1.3 — Numerical Data Types
│   │   ├── 4.1.4 — Creating and Indexing Arrays
│   │   ├── 4.1.5 — Reshaping and Transposing Arrays
│   │   └── 4.1.6 — Representing Feature Matrices and Target Vectors
│   │
│   ├── Lesson 4.2 — Vectorized Numerical Computation
│   │   ├── 4.2.1 — Element-Wise Operations
│   │   ├── 4.2.2 — Broadcasting and Shape Compatibility
│   │   ├── 4.2.3 — Axis-Based Aggregation
│   │   ├── 4.2.4 — Boolean Masks and Conditional Selection
│   │   ├── 4.2.5 — Array Copies and Views
│   │   └── 4.2.6 — Vectorized versus Loop-Based Computation
│   │
│   ├── Lesson 4.3 — pandas Data Structures and Dataset Loading
│   │   ├── 4.3.1 — Series and DataFrames
│   │   ├── 4.3.2 — Rows, Columns and Indexes
│   │   ├── 4.3.3 — Loading CSV, Excel and Parquet Data
│   │   ├── 4.3.4 — Selecting and Filtering Observations
│   │   ├── 4.3.5 — Inspecting Dataset Types and Missing Values
│   │   └── 4.3.6 — Converting DataFrames into Model Inputs
│   │
│   ├── Lesson 4.4 — Visualization for Machine Learning
│   │   ├── 4.4.1 — Matplotlib Figure and Axes
│   │   ├── 4.4.2 — Scatter Plots and Feature Relationships
│   │   ├── 4.4.3 — Histograms and Data Distributions
│   │   ├── 4.4.4 — Box Plots and Extreme Observations
│   │   ├── 4.4.5 — Heatmaps and Matrix Visualization
│   │   └── 4.4.6 — Visualizing Predictions and Decision Boundaries
│   │
│   └── Lesson 4.5 — First Complete Machine Learning Experiment
│       ├── 4.5.1 — Defining a Simple Prediction Task
│       ├── 4.5.2 — Constructing the Input and Target Dataset
│       ├── 4.5.3 — Separating Training and Test Samples
│       ├── 4.5.4 — Training a scikit-learn Estimator
│       ├── 4.5.5 — Generating and Comparing Predictions
│       └── 4.5.6 — Recording Experimental Results and Limitations
│
├── 05. Mathematical Foundations
│   │
│   ├── Lesson 5.1 — Numbers, Expressions and Mathematical Notation
│   │   ├── 5.1.1 — Real Numbers and Numerical Domains
│   │   ├── 5.1.2 — Variables, Constants and Coefficients
│   │   ├── 5.1.3 — Fractions, Ratios and Proportions
│   │   ├── 5.1.4 — Exponents and Roots
│   │   ├── 5.1.5 — Absolute Values and Inequalities
│   │   └── 5.1.6 — Mathematical Indexing and Subscripts
│   │
│   ├── Lesson 5.2 — Functions and Coordinate Geometry
│   │   ├── 5.2.1 — Function Inputs, Outputs and Domains
│   │   ├── 5.2.2 — Coordinate Systems and Function Graphs
│   │   ├── 5.2.3 — Linear Functions, Slope and Intercept
│   │   ├── 5.2.4 — Polynomial and Nonlinear Functions
│   │   ├── 5.2.5 — Function Composition
│   │   └── 5.2.6 — Multivariable Functions and Surfaces
│   │
│   ├── Lesson 5.3 — Exponential and Logarithmic Functions
│   │   ├── 5.3.1 — Exponential Growth and Decay
│   │   ├── 5.3.2 — Euler's Number and Natural Exponentials
│   │   ├── 5.3.3 — Logarithms as Inverse Functions
│   │   ├── 5.3.4 — Logarithmic Identities
│   │   ├── 5.3.5 — Logarithmic Transformation of Products
│   │   └── 5.3.6 — Stable Exponential and Logarithmic Computation
│   │
│   └── Lesson 5.4 — Summation, Products and Mathematical Sequences
│       ├── 5.4.1 — Indexed Sequences
│       ├── 5.4.2 — Sigma Summation Notation
│       ├── 5.4.3 — Product Notation
│       ├── 5.4.4 — Nested Summations
│       ├── 5.4.5 — Weighted Sums
│       └── 5.4.6 — Translating Mathematical Expressions into NumPy
│
├── 06. Vector Spaces and Matrix Operations
│   │
│   ├── Lesson 6.1 — Vectors and Geometric Representation
│   │   ├── 6.1.1 — Scalars and Vectors
│   │   ├── 6.1.2 — Vector Components and Dimensions
│   │   ├── 6.1.3 — Vector Addition and Subtraction
│   │   ├── 6.1.4 — Scalar Multiplication
│   │   ├── 6.1.5 — Vectors as Points and Directions
│   │   └── 6.1.6 — Feature Vectors in High-Dimensional Spaces
│   │
│   ├── Lesson 6.2 — Vector Norms and Distance Metrics
│   │   ├── 6.2.1 — Vector Magnitude
│   │   ├── 6.2.2 — L1 and L2 Norms
│   │   ├── 6.2.3 — Lp and Maximum Norms
│   │   ├── 6.2.4 — Euclidean and Manhattan Distance
│   │   ├── 6.2.5 — Minkowski and Chebyshev Distance
│   │   └── 6.2.6 — Distance Sensitivity to Feature Scaling
│   │
│   ├── Lesson 6.3 — Dot Products, Angles and Projections
│   │   ├── 6.3.1 — Vector Dot Product Calculation
│   │   ├── 6.3.2 — Geometric Interpretation of Dot Products
│   │   ├── 6.3.3 — Angles Between Vectors
│   │   ├── 6.3.4 — Cosine Similarity
│   │   ├── 6.3.5 — Orthogonal Vectors
│   │   └── 6.3.6 — Vector Projection and Projection Residuals
│   │
│   ├── Lesson 6.4 — Matrix Fundamentals
│   │   ├── 6.4.1 — Matrix Rows, Columns and Dimensions
│   │   ├── 6.4.2 — Matrix Addition and Scalar Multiplication
│   │   ├── 6.4.3 — Matrix Transposition
│   │   ├── 6.4.4 — Identity, Diagonal and Symmetric Matrices
│   │   ├── 6.4.5 — Matrix-Vector Multiplication
│   │   └── 6.4.6 — Matrix-Matrix Multiplication
│   │
│   └── Lesson 6.5 — Matrix-Based Data and Model Representation
│       ├── 6.5.1 — Design Matrices
│       ├── 6.5.2 — Sample and Feature Axes
│       ├── 6.5.3 — Parameter Vectors and Bias Terms
│       ├── 6.5.4 — Batch Prediction Using Matrix Multiplication
│       ├── 6.5.5 — Outer Products and Gram Matrices
│       └── 6.5.6 — Shape Verification in Model Computations
│
├── 07. Advanced Linear Algebra for Machine Learning
│   │
│   ├── Lesson 7.1 — Vector Spaces, Basis and Linear Independence
│   │   ├── 7.1.1 — Linear Combinations
│   │   ├── 7.1.2 — Span and Subspaces
│   │   ├── 7.1.3 — Linear Dependence and Independence
│   │   ├── 7.1.4 — Basis Vectors and Dimension
│   │   ├── 7.1.5 — Orthonormal Bases
│   │   └── 7.1.6 — Gram–Schmidt Orthogonalization
│   │
│   ├── Lesson 7.2 — Linear Transformations and Matrix Rank
│   │   ├── 7.2.1 — Matrices as Linear Transformations
│   │   ├── 7.2.2 — Scaling, Rotation and Projection
│   │   ├── 7.2.3 — Column Space and Row Space
│   │   ├── 7.2.4 — Null Space
│   │   ├── 7.2.5 — Matrix Rank
│   │   └── 7.2.6 — Rank Deficiency and Redundant Features
│   │
│   ├── Lesson 7.3 — Linear Systems and Matrix Inversion
│   │   ├── 7.3.1 — Systems of Linear Equations
│   │   ├── 7.3.2 — Unique, Multiple and Inconsistent Solutions
│   │   ├── 7.3.3 — Gaussian Elimination
│   │   ├── 7.3.4 — Determinants and Invertibility
│   │   ├── 7.3.5 — Matrix Inverses and Pseudoinverses
│   │   └── 7.3.6 — Numerically Solving Linear Systems
│   │
│   ├── Lesson 7.4 — Least Squares and Orthogonal Projection
│   │   ├── 7.4.1 — Overdetermined Linear Systems
│   │   ├── 7.4.2 — Squared Residual Minimization
│   │   ├── 7.4.3 — Projection onto a Column Space
│   │   ├── 7.4.4 — Residual Orthogonality
│   │   ├── 7.4.5 — Deriving the Normal Equations
│   │   └── 7.4.6 — Solving Least Squares Without Explicit Inversion
│   │
│   ├── Lesson 7.5 — Eigenvalues and Eigenvectors
│   │   ├── 7.5.1 — Eigenvector and Eigenvalue Intuition
│   │   ├── 7.5.2 — Characteristic Equations
│   │   ├── 7.5.3 — Eigendecomposition
│   │   ├── 7.5.4 — Symmetric Matrix Properties
│   │   ├── 7.5.5 — Positive Definite and Semidefinite Matrices
│   │   └── 7.5.6 — Principal Directions and Variance
│   │
│   └── Lesson 7.6 — Matrix Decomposition and Numerical Stability
│       ├── 7.6.1 — LU Decomposition
│       ├── 7.6.2 — QR Decomposition
│       ├── 7.6.3 — Cholesky Decomposition
│       ├── 7.6.4 — Singular Value Decomposition
│       ├── 7.6.5 — Low-Rank Matrix Approximation
│       ├── 7.6.6 — Matrix Conditioning and Condition Numbers
│       └── 7.6.7 — Stable Numerical Linear Algebra with NumPy and SciPy
│
├── 08. Calculus and Differentiation
│   │
│   ├── Lesson 8.1 — Limits, Continuity and Rates of Change
│   │   ├── 8.1.1 — Local Function Behavior
│   │   ├── 8.1.2 — Limits
│   │   ├── 8.1.3 — Function Continuity
│   │   ├── 8.1.4 — Average Rate of Change
│   │   └── 8.1.5 — Instantaneous Rate of Change
│   │
│   ├── Lesson 8.2 — Derivatives and Differentiation Rules
│   │   ├── 8.2.1 — Derivative from First Principles
│   │   ├── 8.2.2 — Power and Constant Rules
│   │   ├── 8.2.3 — Sum and Product Rules
│   │   ├── 8.2.4 — Quotient Rule
│   │   ├── 8.2.5 — Exponential and Logarithmic Derivatives
│   │   └── 8.2.6 — Derivatives of Common Machine Learning Functions
│   │
│   ├── Lesson 8.3 — Chain Rule and Composite Functions
│   │   ├── 8.3.1 — Nested Function Dependencies
│   │   ├── 8.3.2 — Single-Variable Chain Rule
│   │   ├── 8.3.3 — Multivariable Chain Rule
│   │   ├── 8.3.4 — Computational Graphs
│   │   └── 8.3.5 — Differentiating Composite Loss Functions
│   │
│   ├── Lesson 8.4 — Partial Derivatives and Gradients
│   │   ├── 8.4.1 — Functions of Multiple Parameters
│   │   ├── 8.4.2 — Partial Derivative Calculation
│   │   ├── 8.4.3 — Gradient Vectors
│   │   ├── 8.4.4 — Directional Derivatives
│   │   ├── 8.4.5 — Gradient Direction and Magnitude
│   │   └── 8.4.6 — Visualizing Loss Surfaces and Contour Lines
│   │
│   ├── Lesson 8.5 — Matrix Calculus and Higher-Order Derivatives
│   │   ├── 8.5.1 — Differentiating Vector-Valued Functions
│   │   ├── 8.5.2 — Jacobian Matrices
│   │   ├── 8.5.3 — Second-Order Derivatives
│   │   ├── 8.5.4 — Hessian Matrices
│   │   ├── 8.5.5 — Quadratic Function Derivatives
│   │   └── 8.5.6 — Gradients of Matrix-Based Objectives
│   │
│   ├── Lesson 8.6 — Numerical and Automatic Differentiation
│   │   ├── 8.6.1 — Finite-Difference Approximation
│   │   ├── 8.6.2 — Forward and Central Differences
│   │   ├── 8.6.3 — Step Size and Approximation Error
│   │   ├── 8.6.4 — Forward-Mode Automatic Differentiation
│   │   ├── 8.6.5 — Reverse-Mode Automatic Differentiation
│   │   └── 8.6.6 — Gradient Checking
│   │
│   └── Lesson 8.7 — Integration and Continuous Quantities
│       ├── 8.7.1 — Area Under a Function
│       ├── 8.7.2 — Definite and Indefinite Integrals
│       ├── 8.7.3 — Numerical Integration
│       ├── 8.7.4 — Multivariable Integration Concepts
│       └── 8.7.5 — Integration in Probability and Expected Values
│
├── 09. Mathematical Optimization
│   │
│   ├── Lesson 9.1 — Optimization Problem Formulation
│   │   ├── 9.1.1 — Objective Functions
│   │   ├── 9.1.2 — Decision Variables and Feasible Regions
│   │   ├── 9.1.3 — Minimization and Maximization
│   │   ├── 9.1.4 — Local and Global Optima
│   │   └── 9.1.5 — Unconstrained and Constrained Optimization
│   │
│   ├── Lesson 9.2 — Convexity and Loss Geometry
│   │   ├── 9.2.1 — Convex Sets and Convex Functions
│   │   ├── 9.2.2 — First-Order Conditions for Convexity
│   │   ├── 9.2.3 — Hessian and Second-Order Convexity Conditions
│   │   ├── 9.2.4 — Stationary Points and Saddle Points
│   │   ├── 9.2.5 — Strong Convexity and Smoothness
│   │   └── 9.2.6 — Convex versus Nonconvex Learning Objectives
│   │
│   ├── Lesson 9.3 — Gradient Descent from First Principles
│   │   ├── 9.3.1 — First-Order Taylor Approximation
│   │   ├── 9.3.2 — Negative Gradient as a Descent Direction
│   │   ├── 9.3.3 — Deriving the Parameter Update Rule
│   │   ├── 9.3.4 — Learning Rate Selection
│   │   ├── 9.3.5 — Iterations and Convergence
│   │   └── 9.3.6 — Implementing Gradient Descent with NumPy
│   │
│   ├── Lesson 9.4 — Batch, Stochastic and Mini-Batch Optimization
│   │   ├── 9.4.1 — Full-Dataset Gradient Computation
│   │   ├── 9.4.2 — Stochastic Gradient Descent
│   │   ├── 9.4.3 — Mini-Batch Gradient Descent
│   │   ├── 9.4.4 — Epochs, Batches and Iterations
│   │   ├── 9.4.5 — Gradient Noise and Batch Size
│   │   └── 9.4.6 — Data Shuffling and Convergence Behavior
│   │
│   ├── Lesson 9.5 — Accelerated and Adaptive Optimization
│   │   ├── 9.5.1 — Momentum
│   │   ├── 9.5.2 — Nesterov Accelerated Gradient
│   │   ├── 9.5.3 — AdaGrad
│   │   ├── 9.5.4 — RMSProp
│   │   ├── 9.5.5 — Adam and Bias Correction
│   │   ├── 9.5.6 — Learning Rate Schedules
│   │   └── 9.5.7 — Comparing Optimizer Trajectories
│   │
│   ├── Lesson 9.6 — Second-Order and Alternative Optimization Methods
│   │   ├── 9.6.1 — Second-Order Taylor Approximation
│   │   ├── 9.6.2 — Newton's Method
│   │   ├── 9.6.3 — Quasi-Newton Methods and L-BFGS
│   │   ├── 9.6.4 — Line Search and Trust Regions
│   │   ├── 9.6.5 — Coordinate Descent
│   │   ├── 9.6.6 — Subgradients and Proximal Optimization
│   │   └── 9.6.7 — Optimizer Selection and Computational Costs
│   │
│   ├── Lesson 9.7 — Constrained Optimization and Duality
│   │   ├── 9.7.1 — Equality and Inequality Constraints
│   │   ├── 9.7.2 — Lagrange Multipliers
│   │   ├── 9.7.3 — Lagrangian Functions
│   │   ├── 9.7.4 — Primal and Dual Problems
│   │   ├── 9.7.5 — Karush–Kuhn–Tucker Conditions
│   │   └── 9.7.6 — Constrained Optimization in Support Vector Machines
│   │
│   └── Lesson 9.8 — Optimization Diagnostics and Numerical Reliability
│       ├── 9.8.1 — Initial Parameter Selection
│       ├── 9.8.2 — Feature Scaling and Optimization Conditioning
│       ├── 9.8.3 — Vanishing and Exploding Gradients
│       ├── 9.8.4 — Gradient Norms and Stopping Criteria
│       ├── 9.8.5 — Divergence and Numerical Overflow
│       └── 9.8.6 — Comparing Objective Values and Convergence Rates
│
├── 10. Probability Theory
│   │
│   ├── Lesson 10.1 — Probability Foundations
│   │   ├── 10.1.1 — Random Experiments
│   │   ├── 10.1.2 — Sample Spaces and Events
│   │   ├── 10.1.3 — Probability Axioms
│   │   ├── 10.1.4 — Complement, Union and Intersection
│   │   ├── 10.1.5 — Mutually Exclusive Events
│   │   └── 10.1.6 — Empirical and Theoretical Probability
│   │
│   ├── Lesson 10.2 — Conditional Probability and Independence
│   │   ├── 10.2.1 — Joint and Marginal Probability
│   │   ├── 10.2.2 — Conditional Probability
│   │   ├── 10.2.3 — Multiplication and Chain Rules
│   │   ├── 10.2.4 — Statistical Independence
│   │   ├── 10.2.5 — Conditional Independence
│   │   └── 10.2.6 — Law of Total Probability
│   │
│   ├── Lesson 10.3 — Bayesian Probability
│   │   ├── 10.3.1 — Prior Probability
│   │   ├── 10.3.2 — Conditional Evidence and Likelihood
│   │   ├── 10.3.3 — Deriving Bayes' Theorem
│   │   ├── 10.3.4 — Marginal Likelihood and Normalization
│   │   ├── 10.3.5 — Posterior Probability
│   │   └── 10.3.6 — Updating Beliefs with New Observations
│   │
│   ├── Lesson 10.4 — Random Variables and Probability Functions
│   │   ├── 10.4.1 — Discrete and Continuous Random Variables
│   │   ├── 10.4.2 — Probability Mass Functions
│   │   ├── 10.4.3 — Probability Density Functions
│   │   ├── 10.4.4 — Cumulative Distribution Functions
│   │   ├── 10.4.5 — Quantile Functions
│   │   └── 10.4.6 — Transformations of Random Variables
│   │
│   ├── Lesson 10.5 — Expectation, Variance and Covariance
│   │   ├── 10.5.1 — Expected Value of a Random Variable
│   │   ├── 10.5.2 — Linearity of Expectation
│   │   ├── 10.5.3 — Variance and Standard Deviation
│   │   ├── 10.5.4 — Covariance and Correlation
│   │   ├── 10.5.5 — Covariance Matrices
│   │   └── 10.5.6 — Conditional Expectation and Total Variance
│   │
│   └── Lesson 10.6 — Multivariate Probability
│       ├── 10.6.1 — Random Vectors
│       ├── 10.6.2 — Joint Probability Distributions
│       ├── 10.6.3 — Marginalization
│       ├── 10.6.4 — Conditional Distributions
│       └── 10.6.5 — Dependence Structures and Probabilistic Factorization
│
├── 11. Probability Distributions and Random Sampling
│   │
│   ├── Lesson 11.1 — Discrete Probability Distributions
│   │   ├── 11.1.1 — Bernoulli Distribution
│   │   ├── 11.1.2 — Binomial Distribution
│   │   ├── 11.1.3 — Categorical Distribution
│   │   ├── 11.1.4 — Multinomial Distribution
│   │   ├── 11.1.5 — Poisson Distribution
│   │   └── 11.1.6 — Selecting Distributions for Discrete Data
│   │
│   ├── Lesson 11.2 — Continuous Probability Distributions
│   │   ├── 11.2.1 — Uniform Distribution
│   │   ├── 11.2.2 — Normal Distribution
│   │   ├── 11.2.3 — Standard Normal Distribution
│   │   ├── 11.2.4 — Exponential Distribution
│   │   ├── 11.2.5 — Gamma and Beta Distributions
│   │   └── 11.2.6 — Laplace and Log-Normal Distributions
│   │
│   ├── Lesson 11.3 — Multivariate Gaussian Distribution
│   │   ├── 11.3.1 — Mean Vectors and Covariance Matrices
│   │   ├── 11.3.2 — Multivariate Gaussian Density
│   │   ├── 11.3.3 — Covariance Ellipses and Contour Geometry
│   │   ├── 11.3.4 — Marginal Gaussian Distributions
│   │   ├── 11.3.5 — Conditional Gaussian Distributions
│   │   └── 11.3.6 — Mahalanobis Distance
│   │
│   ├── Lesson 11.4 — Random Number Generation and Sampling
│   │   ├── 11.4.1 — Pseudorandom Number Generation
│   │   ├── 11.4.2 — Random Seeds and Reproducibility
│   │   ├── 11.4.3 — Sampling with and without Replacement
│   │   ├── 11.4.4 — Inverse Transform Sampling
│   │   ├── 11.4.5 — Rejection Sampling
│   │   └── 11.4.6 — Sampling Distributions with NumPy and SciPy
│   │
│   └── Lesson 11.5 — Monte Carlo Methods and Sampling Behavior
│       ├── 11.5.1 — Monte Carlo Estimation
│       ├── 11.5.2 — Law of Large Numbers
│       ├── 11.5.3 — Sampling Distributions
│       ├── 11.5.4 — Central Limit Theorem
│       ├── 11.5.5 — Monte Carlo Standard Error
│       └── 11.5.6 — Simulating Statistical and Learning Processes
│
├── 12. Statistical Estimation and Inference
│   │
│   ├── Lesson 12.1 — Descriptive Statistics
│   │   ├── 12.1.1 — Population and Sample
│   │   ├── 12.1.2 — Mean, Median and Mode
│   │   ├── 12.1.3 — Sample Variance and Degrees of Freedom
│   │   ├── 12.1.4 — Quantiles and Interquartile Range
│   │   ├── 12.1.5 — Skewness and Kurtosis
│   │   └── 12.1.6 — Robust Statistics
│   │
│   ├── Lesson 12.2 — Estimators and Their Properties
│   │   ├── 12.2.1 — Parameters versus Statistics
│   │   ├── 12.2.2 — Point Estimation
│   │   ├── 12.2.3 — Estimator Bias
│   │   ├── 12.2.4 — Estimator Variance and Mean Squared Error
│   │   ├── 12.2.5 — Consistency and Efficiency
│   │   └── 12.2.6 — Method of Moments
│   │
│   ├── Lesson 12.3 — Likelihood and Maximum Likelihood Estimation
│   │   ├── 12.3.1 — Probability versus Likelihood
│   │   ├── 12.3.2 — Dataset Likelihood under Independence
│   │   ├── 12.3.3 — Log-Likelihood Functions
│   │   ├── 12.3.4 — Maximum Likelihood Objective
│   │   ├── 12.3.5 — Deriving Bernoulli and Gaussian MLEs
│   │   ├── 12.3.6 — Numerical Maximum Likelihood Estimation
│   │   └── 12.3.7 — Negative Log-Likelihood as a Training Loss
│   │
│   ├── Lesson 12.4 — Bayesian Estimation and Predictive Distributions
│   │   ├── 12.4.1 — Probability Distributions over Parameters
│   │   ├── 12.4.2 — Maximum A Posteriori Estimation
│   │   ├── 12.4.3 — MLE versus MAP
│   │   ├── 12.4.4 — Conjugate Priors
│   │   ├── 12.4.5 — Beta-Bernoulli and Gaussian Updating
│   │   ├── 12.4.6 — Posterior Predictive Distributions
│   │   └── 12.4.7 — Priors and Regularization
│   │
│   ├── Lesson 12.5 — Confidence Intervals and Hypothesis Testing
│   │   ├── 12.5.1 — Standard Error and Sampling Uncertainty
│   │   ├── 12.5.2 — Confidence Intervals
│   │   ├── 12.5.3 — Null and Alternative Hypotheses
│   │   ├── 12.5.4 — Test Statistics and p-Values
│   │   ├── 12.5.5 — Type I and Type II Errors
│   │   ├── 12.5.6 — Statistical Power and Effect Size
│   │   └── 12.5.7 — Statistical versus Practical Significance
│   │
│   └── Lesson 12.6 — Resampling-Based Statistical Inference
│       ├── 12.6.1 — Bootstrap Sampling
│       ├── 12.6.2 — Bootstrap Estimator Distributions
│       ├── 12.6.3 — Bootstrap Confidence Intervals
│       ├── 12.6.4 — Permutation Tests
│       ├── 12.6.5 — Dependence and Block Resampling
│       └── 12.6.6 — Multiple Comparisons and False Discoveries
│
├── 13. Information Theory and Learning Objectives
│   │
│   ├── Lesson 13.1 — Information and Entropy
│   │   ├── 13.1.1 — Information Content and Surprise
│   │   ├── 13.1.2 — Logarithmic Measurement of Information
│   │   ├── 13.1.3 — Shannon Entropy Derivation
│   │   ├── 13.1.4 — Entropy of Discrete Distributions
│   │   ├── 13.1.5 — Maximum and Minimum Entropy
│   │   └── 13.1.6 — Conditional and Joint Entropy
│   │
│   ├── Lesson 13.2 — Cross-Entropy and Distribution Divergence
│   │   ├── 13.2.1 — Cross-Entropy between Distributions
│   │   ├── 13.2.2 — Kullback–Leibler Divergence
│   │   ├── 13.2.3 — Entropy and KL Decomposition
│   │   ├── 13.2.4 — Asymmetry of KL Divergence
│   │   ├── 13.2.5 — Jensen–Shannon Divergence
│   │   └── 13.2.6 — Cross-Entropy and Probabilistic Model Training
│   │
│   └── Lesson 13.3 — Mutual Information and Information Gain
│       ├── 13.3.1 — Information Shared Between Variables
│       ├── 13.3.2 — Mutual Information Derivation
│       ├── 13.3.3 — Mutual Information and Independence
│       ├── 13.3.4 — Information Gain
│       ├── 13.3.5 — Estimating Mutual Information from Data
│       └── 13.3.6 — Feature Selection and Decision Tree Applications
│
├── 14. Statistical Learning Theory
│   │
│   ├── Lesson 14.1 — Expected Risk and Empirical Risk Minimization
│   │   ├── 14.1.1 — Data-Generating Distributions
│   │   ├── 14.1.2 — Loss Functions and Expected Risk
│   │   ├── 14.1.3 — Empirical Risk
│   │   ├── 14.1.4 — Empirical Risk Minimization
│   │   ├── 14.1.5 — Generalization Gap
│   │   └── 14.1.6 — Structural Risk Minimization
│   │
│   ├── Lesson 14.2 — Bayes-Optimal Prediction and Irreducible Error
│   │   ├── 14.2.1 — Conditional Target Distributions
│   │   ├── 14.2.2 — Optimal Prediction Under Squared Loss
│   │   ├── 14.2.3 — Optimal Prediction Under Absolute Loss
│   │   ├── 14.2.4 — Bayes Classification Rule
│   │   └── 14.2.5 — Bayes Error Rate and Irreducible Noise
│   │
│   ├── Lesson 14.3 — Bias–Variance Decomposition
│   │   ├── 14.3.1 — Learning from Different Training Samples
│   │   ├── 14.3.2 — Prediction Bias
│   │   ├── 14.3.3 — Prediction Variance
│   │   ├── 14.3.4 — Irreducible Error
│   │   ├── 14.3.5 — Mathematical Derivation for Squared Loss
│   │   └── 14.3.6 — Model Complexity and the Bias–Variance Trade-Off
│   │
│   ├── Lesson 14.4 — Model Capacity and Learning Guarantees
│   │   ├── 14.4.1 — Hypothesis Classes
│   │   ├── 14.4.2 — Shattering and VC Dimension
│   │   ├── 14.4.3 — PAC Learning Fundamentals
│   │   ├── 14.4.4 — Sample Complexity
│   │   ├── 14.4.5 — Concentration Inequalities and Generalization Bounds
│   │   └── 14.4.6 — Assumptions and Limitations of Learning Guarantees
│   │
│   └── Lesson 14.5 — Regularization Theory
│       ├── 14.5.1 — Penalized Empirical Risk
│       ├── 14.5.2 — L1 and L2 Penalty Geometry
│       ├── 14.5.3 — Sparsity and Parameter Shrinkage
│       ├── 14.5.4 — Explicit and Implicit Regularization
│       ├── 14.5.5 — Regularization and Bayesian Priors
│       └── 14.5.6 — Regularization Strength and Generalization
│
├── 15. Dataset Construction and Problem Formulation
│   │
│   ├── Lesson 15.1 — Translating Real Problems into Learning Tasks
│   │   ├── 15.1.1 — Defining the Prediction Objective
│   │   ├── 15.1.2 — Defining the Unit of Prediction
│   │   ├── 15.1.3 — Identifying Available Inputs
│   │   ├── 15.1.4 — Selecting the Target Variable
│   │   ├── 15.1.5 — Prediction Time and Outcome Horizon
│   │   └── 15.1.6 — Business Objectives and Learning Success Criteria
│   │
│   ├── Lesson 15.2 — Data Acquisition and Label Construction
│   │   ├── 15.2.1 — Observational and Experimental Data Sources
│   │   ├── 15.2.2 — Tabular, Event and Transaction Data
│   │   ├── 15.2.3 — Human-Generated and Automatically Generated Labels
│   │   ├── 15.2.4 — Label Noise and Annotation Disagreement
│   │   ├── 15.2.5 — Delayed Labels and Censored Outcomes
│   │   └── 15.2.6 — Data Provenance and Label Quality Assessment
│   │
│   ├── Lesson 15.3 — Dataset Representation and Sampling
│   │   ├── 15.3.1 — Feature Matrix and Target Vector Construction
│   │   ├── 15.3.2 — Numerical and Categorical Features
│   │   ├── 15.3.3 — Temporal and Grouped Observations
│   │   ├── 15.3.4 — Dense and Sparse Data Representations
│   │   ├── 15.3.5 — Population Coverage and Sampling Bias
│   │   └── 15.3.6 — Dataset Documentation and Data Cards
│   │
│   └── Lesson 15.4 — Exploratory Data Analysis for Machine Learning
│       ├── 15.4.1 — Dataset Shape, Schema and Cardinality
│       ├── 15.4.2 — Feature and Target Distributions
│       ├── 15.4.3 — Feature-to-Target Relationships
│       ├── 15.4.4 — Correlation and Redundant Variables
│       ├── 15.4.5 — Class Distribution and Subpopulation Analysis
│       └── 15.4.6 — Training-Only Exploratory Analysis and Test Isolation
│
├── 16. Dataset Splitting and Data Leakage Prevention
│   │
│   ├── Lesson 16.1 — Train, Validation and Test Partitioning
│   │   ├── 16.1.1 — Holdout Evaluation
│   │   ├── 16.1.2 — Training, Validation and Test Responsibilities
│   │   ├── 16.1.3 — Split Proportions and Sample Size
│   │   ├── 16.1.4 — Reproducible Random Splitting
│   │   └── 16.1.5 — Implementing train_test_split
│   │
│   ├── Lesson 16.2 — Structured Data Splitting
│   │   ├── 16.2.1 — Stratified Splitting
│   │   ├── 16.2.2 — Group-Based Splitting
│   │   ├── 16.2.3 — Entity-Level Train-Test Separation
│   │   ├── 16.2.4 — Chronological Splitting
│   │   ├── 16.2.5 — Spatial and Geographical Splitting
│   │   └── 16.2.6 — Selecting Splits Based on Deployment Conditions
│   │
│   ├── Lesson 16.3 — Understanding Data Leakage
│   │   ├── 16.3.1 — Target Leakage
│   │   ├── 16.3.2 — Future Information Leakage
│   │   ├── 16.3.3 — Preprocessing Leakage
│   │   ├── 16.3.4 — Duplicate and Entity Leakage
│   │   ├── 16.3.5 — Feature Selection Leakage
│   │   ├── 16.3.6 — Hyperparameter and Test Set Leakage
│   │   └── 16.3.7 — Leakage Detection and Prevention Checklist
│   │
│   └── Lesson 16.4 — Baseline Models and Initial Evaluation
│       ├── 16.4.1 — Mean and Median Regression Baselines
│       ├── 16.4.2 — Majority-Class Classification Baselines
│       ├── 16.4.3 — Prior-Probability Classification Baselines
│       ├── 16.4.4 — Rule-Based and Domain-Specific Baselines
│       └── 16.4.5 — Defining a Fair Model Comparison Protocol
│
├── 17. Data Cleaning and Missing Value Processing
│   │
│   ├── Lesson 17.1 — Data Validation and Cleaning
│   │   ├── 17.1.1 — Schema and Data Type Validation
│   │   ├── 17.1.2 — Invalid Numerical and Categorical Values
│   │   ├── 17.1.3 — Duplicate Record Identification
│   │   ├── 17.1.4 — Unit and Measurement Consistency
│   │   ├── 17.1.5 — Label Consistency and Contradictory Observations
│   │   └── 17.1.6 — Preserving Data Cleaning Lineage
│   │
│   ├── Lesson 17.2 — Missing Data Mechanisms
│   │   ├── 17.2.1 — Missing Values and Structural Missingness
│   │   ├── 17.2.2 — Missing Completely at Random
│   │   ├── 17.2.3 — Missing at Random
│   │   ├── 17.2.4 — Missing Not at Random
│   │   └── 17.2.5 — Missingness Patterns and Selection Bias
│   │
│   ├── Lesson 17.3 — Missing Value Imputation
│   │   ├── 17.3.1 — Row and Column Removal
│   │   ├── 17.3.2 — Mean, Median and Mode Imputation
│   │   ├── 17.3.3 — Constant and Group-Based Imputation
│   │   ├── 17.3.4 — Missing Value Indicators
│   │   ├── 17.3.5 — SimpleImputer and Training-Only Fitting
│   │   └── 17.3.6 — Assessing Imputation Bias and Information Loss
│   │
│   └── Lesson 17.4 — Outlier Detection and Robust Preprocessing
│       ├── 17.4.1 — Invalid Data versus Valid Rare Observations
│       ├── 17.4.2 — Z-Score and Interquartile Range Detection
│       ├── 17.4.3 — Median Absolute Deviation
│       ├── 17.4.4 — Clipping, Trimming and Winsorization
│       ├── 17.4.5 — Robust Transformations
│       └── 17.4.6 — Evaluating the Effect of Outlier Treatment
│
├── 18. Feature Transformation and Engineering
│   │
│   ├── Lesson 18.1 — Numerical Feature Scaling
│   │   ├── 18.1.1 — Why Feature Scale Matters
│   │   ├── 18.1.2 — Min-Max Scaling
│   │   ├── 18.1.3 — Z-Score Standardization
│   │   ├── 18.1.4 — Robust Scaling
│   │   ├── 18.1.5 — Maximum-Absolute Scaling
│   │   ├── 18.1.6 — Sample Normalization and Feature Scaling Differences
│   │   └── 18.1.7 — Scaling Requirements Across Algorithm Families
│   │
│   ├── Lesson 18.2 — Nonlinear Numerical Transformations
│   │   ├── 18.2.1 — Skewed Feature Distributions
│   │   ├── 18.2.2 — Logarithmic and Square-Root Transformations
│   │   ├── 18.2.3 — Box–Cox Transformation
│   │   ├── 18.2.4 — Yeo–Johnson Transformation
│   │   ├── 18.2.5 — Quantile Transformation
│   │   └── 18.2.6 — Transformation Domains and Inverse Transformations
│   │
│   ├── Lesson 18.3 — Categorical Feature Encoding
│   │   ├── 18.3.1 — Nominal and Ordinal Categories
│   │   ├── 18.3.2 — One-Hot Encoding
│   │   ├── 18.3.3 — Ordinal Encoding
│   │   ├── 18.3.4 — Frequency and Count Encoding
│   │   ├── 18.3.5 — Target Encoding and Out-of-Fold Statistics
│   │   ├── 18.3.6 — Feature Hashing
│   │   └── 18.3.7 — Unknown Categories and High-Cardinality Features
│   │
│   ├── Lesson 18.4 — Numerical and Domain-Specific Feature Construction
│   │   ├── 18.4.1 — Ratios, Differences and Aggregates
│   │   ├── 18.4.2 — Polynomial Features
│   │   ├── 18.4.3 — Feature Interaction Terms
│   │   ├── 18.4.4 — Binning and Discretization
│   │   ├── 18.4.5 — Entity-Level Aggregation
│   │   └── 18.4.6 — Domain Knowledge and Feature Availability
│   │
│   ├── Lesson 18.5 — Temporal Feature Engineering
│   │   ├── 18.5.1 — Date and Timestamp Representation
│   │   ├── 18.5.2 — Calendar and Seasonal Features
│   │   ├── 18.5.3 — Cyclical Sine and Cosine Encoding
│   │   ├── 18.5.4 — Recency and Duration Features
│   │   ├── 18.5.5 — Lagged and Rolling Features
│   │   └── 18.5.6 — Point-in-Time Correct Feature Construction
│   │
│   └── Lesson 18.6 — Text Representation for Classical Machine Learning
│       ├── 18.6.1 — Text Normalization and Tokenization
│       ├── 18.6.2 — Vocabulary Construction
│       ├── 18.6.3 — Bag-of-Words Representation
│       ├── 18.6.4 — Unigrams and N-Grams
│       ├── 18.6.5 — Term Frequency and Inverse Document Frequency
│       ├── 18.6.6 — Sparse Text Feature Matrices
│       └── 18.6.7 — Training-Only Vocabulary and Transformer Fitting
│
├── 19. Feature Selection and Imbalanced Learning
│   │
│   ├── Lesson 19.1 — Feature Selection Foundations
│   │   ├── 19.1.1 — Relevant and Irrelevant Features
│   │   ├── 19.1.2 — Redundant Features
│   │   ├── 19.1.3 — Feature Selection versus Feature Extraction
│   │   ├── 19.1.4 — Curse of Dimensionality
│   │   └── 19.1.5 — Feature Subset Stability
│   │
│   ├── Lesson 19.2 — Filter-Based Feature Selection
│   │   ├── 19.2.1 — Variance Threshold
│   │   ├── 19.2.2 — Correlation-Based Selection
│   │   ├── 19.2.3 — Chi-Square Feature Selection
│   │   ├── 19.2.4 — ANOVA F-Statistics
│   │   ├── 19.2.5 — Mutual Information-Based Selection
│   │   └── 19.2.6 — Limitations of Univariate Selection
│   │
│   ├── Lesson 19.3 — Wrapper and Embedded Feature Selection
│   │   ├── 19.3.1 — Forward and Backward Sequential Selection
│   │   ├── 19.3.2 — Recursive Feature Elimination
│   │   ├── 19.3.3 — L1-Based Feature Selection
│   │   ├── 19.3.4 — Tree-Based Feature Selection
│   │   ├── 19.3.5 — Cross-Validated Feature Subset Selection
│   │   └── 19.3.6 — Selection Bias and Computational Cost
│   │
│   ├── Lesson 19.4 — Understanding Class Imbalance
│   │   ├── 19.4.1 — Majority and Minority Classes
│   │   ├── 19.4.2 — Rare Event Learning
│   │   ├── 19.4.3 — Accuracy Paradox
│   │   ├── 19.4.4 — Asymmetric Classification Costs
│   │   └── 19.4.5 — Class Priors and Deployment Prevalence
│   │
│   └── Lesson 19.5 — Imbalanced Dataset Treatment
│       ├── 19.5.1 — Random Oversampling
│       ├── 19.5.2 — Random Undersampling
│       ├── 19.5.3 — SMOTE and Synthetic Minority Samples
│       ├── 19.5.4 — Borderline-SMOTE and ADASYN
│       ├── 19.5.5 — Class Weights and Cost-Sensitive Learning
│       ├── 19.5.6 — Resampling Within Training Folds
│       └── 19.5.7 — Evaluating Resampled Models on Natural Class Distributions
│
├── 20. Reproducible Preprocessing Pipelines
│   │
│   ├── Lesson 20.1 — Estimators and Transformer Architecture
│   │   ├── 20.1.1 — Estimator Objects
│   │   ├── 20.1.2 — fit and Learned Transformer State
│   │   ├── 20.1.3 — transform and Output Features
│   │   ├── 20.1.4 — fit_transform Semantics
│   │   └── 20.1.5 — Training and Inference Transformation Consistency
│   │
│   ├── Lesson 20.2 — Building Preprocessing Pipelines
│   │   ├── 20.2.1 — Sequential Transformation Steps
│   │   ├── 20.2.2 — scikit-learn Pipeline
│   │   ├── 20.2.3 — ColumnTransformer
│   │   ├── 20.2.4 — Numerical and Categorical Processing Branches
│   │   ├── 20.2.5 — FeatureUnion and Combined Representations
│   │   └── 20.2.6 — Integrating Preprocessing with Model Training
│   │
│   └── Lesson 20.3 — Custom Transformers and Pipeline Validation
│       ├── 20.3.1 — FunctionTransformer
│       ├── 20.3.2 — BaseEstimator and TransformerMixin
│       ├── 20.3.3 — Custom fit and transform Methods
│       ├── 20.3.4 — Feature Name and Schema Tracking
│       ├── 20.3.5 — Verifying Pipeline Outputs
│       └── 20.3.6 — Leakage-Safe End-to-End Preprocessing
│
├── 21. Simple Linear Regression
│   │
│   ├── Lesson 21.1 — Regression Problem Foundations
│   │   ├── 21.1.1 — Continuous Target Variables
│   │   ├── 21.1.2 — Independent and Dependent Variables
│   │   ├── 21.1.3 — Regression Function and Conditional Mean
│   │   ├── 21.1.4 — Deterministic and Random Components
│   │   └── 21.1.5 — Regression versus Classification
│   │
│   ├── Lesson 21.2 — Constructing a Linear Regression Model
│   │   ├── 21.2.1 — Linear Hypothesis Function
│   │   ├── 21.2.2 — Slope and Intercept
│   │   ├── 21.2.3 — Calculating Model Predictions
│   │   ├── 21.2.4 — Residuals and Residual Plots
│   │   └── 21.2.5 — Visualizing Different Parameter Values
│   │
│   ├── Lesson 21.3 — Regression Loss Functions
│   │   ├── 21.3.1 — Sum of Squared Errors
│   │   ├── 21.3.2 — Mean Squared Error
│   │   ├── 21.3.3 — Mean Absolute Error
│   │   ├── 21.3.4 — Differentiability and Error Penalties
│   │   ├── 21.3.5 — Loss Function Geometry
│   │   └── 21.3.6 — Selecting the Training Objective
│   │
│   ├── Lesson 21.4 — Ordinary Least Squares Derivation
│   │   ├── 21.4.1 — Squared Error Objective
│   │   ├── 21.4.2 — Differentiation with Respect to the Intercept
│   │   ├── 21.4.3 — Differentiation with Respect to the Slope
│   │   ├── 21.4.4 — Solving the Stationary Point Equations
│   │   ├── 21.4.5 — Covariance and Variance Interpretation
│   │   └── 21.4.6 — Implementing Closed-Form Linear Regression
│   │
│   ├── Lesson 21.5 — Linear Regression with Gradient Descent
│   │   ├── 21.5.1 — Parameter Initialization
│   │   ├── 21.5.2 — Deriving the Slope Gradient
│   │   ├── 21.5.3 — Deriving the Intercept Gradient
│   │   ├── 21.5.4 — Simultaneous Parameter Updates
│   │   ├── 21.5.5 — Training Iterations and Loss Convergence
│   │   └── 21.5.6 — Implementing Gradient-Based Regression from Scratch
│   │
│   └── Lesson 21.6 — Practical Simple Linear Regression
│       ├── 21.6.1 — Preparing Regression Data
│       ├── 21.6.2 — Training LinearRegression with scikit-learn
│       ├── 21.6.3 — Inspecting Learned Coefficients
│       ├── 21.6.4 — Predicting Unseen Observations
│       ├── 21.6.5 — Comparing with a Mean Baseline
│       └── 21.6.6 — Comparing Closed-Form and Gradient-Based Solutions
│
├── 22. Multiple Linear Regression and Model Diagnostics
│   │
│   ├── Lesson 22.1 — Multiple Linear Regression Representation
│   │   ├── 22.1.1 — Multiple Input Features
│   │   ├── 22.1.2 — Parameter Vectors and Intercept Terms
│   │   ├── 22.1.3 — Design Matrix Construction
│   │   ├── 22.1.4 — Vectorized Linear Predictions
│   │   └── 22.1.5 — Regression Hyperplanes
│   │
│   ├── Lesson 22.2 — Matrix-Based Least Squares
│   │   ├── 22.2.1 — Residual Vector
│   │   ├── 22.2.2 — Squared Vector Norm Objective
│   │   ├── 22.2.3 — Deriving the Vector Gradient
│   │   ├── 22.2.4 — Matrix Normal Equations
│   │   ├── 22.2.5 — QR and SVD-Based Solutions
│   │   └── 22.2.6 — Rank Deficiency and Nonunique Solutions
│   │
│   ├── Lesson 22.3 — Multiple Regression Assumptions
│   │   ├── 22.3.1 — Correctly Specified Conditional Mean
│   │   ├── 22.3.2 — Zero Conditional Mean of Errors
│   │   ├── 22.3.3 — Independent or Appropriately Modeled Observations
│   │   ├── 22.3.4 — Homoskedasticity and Heteroskedasticity
│   │   ├── 22.3.5 — Multicollinearity
│   │   └── 22.3.6 — Distinguishing Estimation and Inference Assumptions
│   │
│   ├── Lesson 22.4 — Regression Coefficient Interpretation
│   │   ├── 22.4.1 — Conditional Coefficient Interpretation
│   │   ├── 22.4.2 — Numerical and Categorical Predictors
│   │   ├── 22.4.3 — Reference Categories
│   │   ├── 22.4.4 — Interaction Effects
│   │   ├── 22.4.5 — Standardized Coefficients
│   │   └── 22.4.6 — Predictive Association versus Causal Effect
│   │
│   ├── Lesson 22.5 — Regression Diagnostics
│   │   ├── 22.5.1 — Residual-versus-Fitted Plots
│   │   ├── 22.5.2 — Residual Distribution and Q-Q Plots
│   │   ├── 22.5.3 — Leverage and Influential Observations
│   │   ├── 22.5.4 — Cook's Distance
│   │   ├── 22.5.5 — Variance Inflation Factor
│   │   └── 22.5.6 — Detecting Model Misspecification
│   │
│   └── Lesson 22.6 — Statistical Inference in Linear Regression
│       ├── 22.6.1 — Error Variance Estimation
│       ├── 22.6.2 — Coefficient Standard Errors
│       ├── 22.6.3 — Coefficient Confidence Intervals
│       ├── 22.6.4 — Regression t-Tests and F-Tests
│       ├── 22.6.5 — Robust and Clustered Standard Errors
│       ├── 22.6.6 — Confidence versus Prediction Intervals
│       └── 22.6.7 — Regression Inference with statsmodels
│
├── 23. Nonlinear Features and Regularized Regression
│   │
│   ├── Lesson 23.1 — Polynomial Regression
│   │   ├── 23.1.1 — Limitations of Straight-Line Models
│   │   ├── 23.1.2 — Polynomial Basis Functions
│   │   ├── 23.1.3 — Polynomial Design Matrices
│   │   ├── 23.1.4 — Linearity in Parameters versus Inputs
│   │   ├── 23.1.5 — Polynomial Degree and Model Complexity
│   │   └── 23.1.6 — Implementing Polynomial Regression Pipelines
│   │
│   ├── Lesson 23.2 — Basis Functions and Spline Regression
│   │   ├── 23.2.1 — Feature Basis Expansions
│   │   ├── 23.2.2 — Piecewise Polynomial Functions
│   │   ├── 23.2.3 — Knots and Continuity Constraints
│   │   ├── 23.2.4 — B-Spline Basis Functions
│   │   ├── 23.2.5 — Smoothing and Extrapolation Behavior
│   │   └── 23.2.6 — Regression with SplineTransformer
│   │
│   ├── Lesson 23.3 — Ridge Regression
│   │   ├── 23.3.1 — L2-Regularized Squared Error Objective
│   │   ├── 23.3.2 — Ridge Gradient Derivation
│   │   ├── 23.3.3 — Closed-Form Ridge Solution
│   │   ├── 23.3.4 — Coefficient Shrinkage and Conditioning
│   │   ├── 23.3.5 — Ridge Regularization Geometry
│   │   ├── 23.3.6 — Regularization Strength and Coefficient Paths
│   │   └── 23.3.7 — Implementing and Evaluating Ridge Regression
│   │
│   ├── Lesson 23.4 — Lasso Regression
│   │   ├── 23.4.1 — L1-Regularized Regression Objective
│   │   ├── 23.4.2 — Nondifferentiability at Zero
│   │   ├── 23.4.3 — Subgradient and Optimality Conditions
│   │   ├── 23.4.4 — Soft-Thresholding Operator
│   │   ├── 23.4.5 — Coordinate Descent for Lasso
│   │   ├── 23.4.6 — Sparsity and Feature Selection
│   │   └── 23.4.7 — Implementing and Evaluating Lasso Regression
│   │
│   ├── Lesson 23.5 — Elastic Net Regression
│   │   ├── 23.5.1 — Combining L1 and L2 Penalties
│   │   ├── 23.5.2 — Elastic Net Objective Function
│   │   ├── 23.5.3 — Mixing Ratio and Penalty Strength
│   │   ├── 23.5.4 — Correlated Feature Groups
│   │   └── 23.5.5 — Comparing Ridge, Lasso and Elastic Net
│   │
│   └── Lesson 23.6 — Regularization and Model Selection
│       ├── 23.6.1 — Training and Validation Error Curves
│       ├── 23.6.2 — Regularization Paths
│       ├── 23.6.3 — Cross-Validated Penalty Selection
│       ├── 23.6.4 — Scaling and Intercept Treatment
│       └── 23.6.5 — Selecting a Generalizable Regression Model
│
├── 24. Robust and Specialized Regression
│   │
│   ├── Lesson 24.1 — Weighted and Generalized Least Squares
│   │   ├── 24.1.1 — Unequal Observation Reliability
│   │   ├── 24.1.2 — Weighted Squared Error
│   │   ├── 24.1.3 — Deriving Weighted Least Squares
│   │   ├── 24.1.4 — Correlated Errors and Generalized Least Squares
│   │   └── 24.1.5 — Weighted Regression Implementation
│   │
│   ├── Lesson 24.2 — Robust Regression Methods
│   │   ├── 24.2.1 — Sensitivity of Squared Loss to Outliers
│   │   ├── 24.2.2 — Huber Loss and Huber Regression
│   │   ├── 24.2.3 — Iteratively Reweighted Least Squares
│   │   ├── 24.2.4 — Theil–Sen Regression
│   │   ├── 24.2.5 — RANSAC Regression
│   │   └── 24.2.6 — Comparing Robustness and Statistical Efficiency
│   │
│   ├── Lesson 24.3 — Quantile Regression
│   │   ├── 24.3.1 — Conditional Quantile Estimation
│   │   ├── 24.3.2 — Asymmetric Pinball Loss
│   │   ├── 24.3.3 — Median Regression
│   │   ├── 24.3.4 — Quantile Regression Optimization
│   │   ├── 24.3.5 — Multiple Quantile Predictions
│   │   └── 24.3.6 — Quantile Crossing and Interval Coverage
│   │
│   ├── Lesson 24.4 — Generalized Linear Models
│   │   ├── 24.4.1 — Random Component and Linear Predictor
│   │   ├── 24.4.2 — Exponential Family Distributions
│   │   ├── 24.4.3 — Link and Inverse Link Functions
│   │   ├── 24.4.4 — Likelihood-Based GLM Estimation
│   │   └── 24.4.5 — Deviance and Residual Diagnostics
│   │
│   ├── Lesson 24.5 — Count and Positive-Target Regression
│   │   ├── 24.5.1 — Poisson Regression and Log Links
│   │   ├── 24.5.2 — Exposure and Offset Terms
│   │   ├── 24.5.3 — Overdispersion and Negative Binomial Regression
│   │   ├── 24.5.4 — Gamma Regression
│   │   ├── 24.5.5 — Tweedie Regression
│   │   └── 24.5.6 — Distribution-Aware Target and Loss Selection
│   │
│   └── Lesson 24.6 — Generalized Additive Models
│       ├── 24.6.1 — Additive Feature Effects
│       ├── 24.6.2 — Smooth Nonlinear Component Functions
│       ├── 24.6.3 — Basis Expansion and Smoothing Penalties
│       ├── 24.6.4 — Interpreting Individual Feature Effects
│       └── 24.6.5 — Additive Model Limitations and Interactions
│
├── 25. Bayesian and Probabilistic Regression
│   │
│   ├── Lesson 25.1 — Probabilistic Interpretation of Linear Regression
│   │   ├── 25.1.1 — Gaussian Observation Noise
│   │   ├── 25.1.2 — Conditional Target Distribution
│   │   ├── 25.1.3 — Gaussian Regression Likelihood
│   │   ├── 25.1.4 — Deriving Least Squares from Maximum Likelihood
│   │   └── 25.1.5 — Predictive Mean and Observation Variance
│   │
│   ├── Lesson 25.2 — Bayesian Linear Regression
│   │   ├── 25.2.1 — Gaussian Parameter Priors
│   │   ├── 25.2.2 — Posterior Parameter Distribution
│   │   ├── 25.2.3 — Posterior Mean and Covariance
│   │   ├── 25.2.4 — Bayesian Posterior Predictive Distribution
│   │   ├── 25.2.5 — Connection to Ridge Regression
│   │   └── 25.2.6 — Practical Bayesian Ridge Regression
│   │
│   └── Lesson 25.3 — Regression Model Comparison Project
│       ├── 25.3.1 — Defining a Continuous Prediction Problem
│       ├── 25.3.2 — Establishing a Regression Baseline
│       ├── 25.3.3 — Comparing Linear and Nonlinear Feature Models
│       ├── 25.3.4 — Comparing Regularized and Robust Models
│       ├── 25.3.5 — Analyzing Residuals and Prediction Errors
│       └── 25.3.6 — Selecting and Documenting the Final Model
│
```
