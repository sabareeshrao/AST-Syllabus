# SciPy — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Scientific Computing
- **Sections:** 7
- **Lessons:** 35
- **Sublessons:** 210
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://docs.scipy.org/doc/scipy/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small numerical arrays with stated units, dtype, domain assumptions and tolerance; show inputs, numerical output and an independent residual or reference check. Distinguish library behavior from mathematical theory.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Numerical workflow | 5 |
| 02. Linear algebra and sparse matrices | 5 |
| 03. Optimization and root finding | 5 |
| 04. Integration and interpolation | 5 |
| 05. Statistics | 5 |
| 06. Signal and spatial processing | 5 |
| 07. Image and applied projects | 5 |
| **Total** | **35** |

## Complete syllabus tree

```text
SciPy
│
├── 01. Numerical workflow
│   │
│   ├── Lesson 1.1 — Environment and modules
│   │   ├── 1.1.1 — Install SciPy
│   │   ├── 1.1.2 — NumPy dependency
│   │   ├── 1.1.3 — module imports
│   │   ├── 1.1.4 — version compatibility
│   │   ├── 1.1.5 — simple array
│   │   └── 1.1.6 — smoke test
│   │
│   ├── Lesson 1.2 — Array compatibility
│   │   ├── 1.2.1 — NumPy ndarray
│   │   ├── 1.2.2 — dtype
│   │   ├── 1.2.3 — shape
│   │   ├── 1.2.4 — broadcasting
│   │   ├── 1.2.5 — finite checks
│   │   └── 1.2.6 — SciPy function input
│   │
│   ├── Lesson 1.3 — Numerical precision
│   │   ├── 1.3.1 — Floating-point rounding
│   │   ├── 1.3.2 — absolute tolerance
│   │   ├── 1.3.3 — relative tolerance
│   │   ├── 1.3.4 — NaN and infinity
│   │   ├── 1.3.5 — allclose comparison
│   │   └── 1.3.6 — failure test
│   │
│   ├── Lesson 1.4 — Random experiments
│   │   ├── 1.4.1 — NumPy Generator
│   │   ├── 1.4.2 — seeded samples
│   │   ├── 1.4.3 — SciPy distribution integration
│   │   ├── 1.4.4 — shape
│   │   ├── 1.4.5 — reproducibility
│   │   └── 1.4.6 — compare runs
│   │
│   └── Lesson 1.5 — Scientific workflow
│       ├── 1.5.1 — Express numerical problem
│       ├── 1.5.2 — choose submodule
│       ├── 1.5.3 — units
│       ├── 1.5.4 — validate input
│       ├── 1.5.5 — inspect result object
│       └── 1.5.6 — check residual
│
├── 02. Linear algebra and sparse matrices
│   │
│   ├── Lesson 2.1 — Solving equations
│   │   ├── 2.1.1 — scipy.linalg.solve
│   │   ├── 2.1.2 — coefficient matrix
│   │   ├── 2.1.3 — right-hand side
│   │   ├── 2.1.4 — solution shape
│   │   ├── 2.1.5 — singular matrix
│   │   └── 2.1.6 — verify residual
│   │
│   ├── Lesson 2.2 — Matrix decomposition
│   │   ├── 2.2.1 — LU
│   │   ├── 2.2.2 — QR
│   │   ├── 2.2.3 — Cholesky
│   │   ├── 2.2.4 — applicability
│   │   ├── 2.2.5 — reconstruction
│   │   └── 2.2.6 — compare residual
│   │
│   ├── Lesson 2.3 — Eigenvalues and SVD
│   │   ├── 2.3.1 — eig versus eigh
│   │   ├── 2.3.2 — singular values
│   │   ├── 2.3.3 — left and right vectors
│   │   ├── 2.3.4 — rank estimate
│   │   ├── 2.3.5 — reconstruction
│   │   └── 2.3.6 — stability
│   │
│   ├── Lesson 2.4 — Sparse arrays and matrices
│   │   ├── 2.4.1 — CSR
│   │   ├── 2.4.2 — CSC
│   │   ├── 2.4.3 — COO
│   │   ├── 2.4.4 — sparse construction
│   │   ├── 2.4.5 — indexing restrictions
│   │   └── 2.4.6 — memory comparison
│   │
│   └── Lesson 2.5 — Sparse solvers
│       ├── 2.5.1 — spsolve
│       ├── 2.5.2 — iterative solver
│       ├── 2.5.3 — preconditioner concept
│       ├── 2.5.4 — tolerance
│       ├── 2.5.5 — convergence code
│       └── 2.5.6 — residual check
│   ────────────────────────────────────────
│
├── 03. Optimization and root finding
│   │
│   ├── Lesson 3.1 — Scalar minimization
│   │   ├── 3.1.1 — minimize_scalar
│   │   ├── 3.1.2 — bounded interval
│   │   ├── 3.1.3 — objective function
│   │   ├── 3.1.4 — result status
│   │   ├── 3.1.5 — optimum value
│   │   └── 3.1.6 — boundary check
│   │
│   ├── Lesson 3.2 — Multivariable optimization
│   │   ├── 3.2.1 — minimize
│   │   ├── 3.2.2 — initial vector
│   │   ├── 3.2.3 — gradients
│   │   ├── 3.2.4 — bounds
│   │   ├── 3.2.5 — constraints
│   │   └── 3.2.6 — convergence report
│   │
│   ├── Lesson 3.3 — Root finding
│   │   ├── 3.3.1 — root_scalar
│   │   ├── 3.3.2 — bracketing
│   │   ├── 3.3.3 — Newton-style methods
│   │   ├── 3.3.4 — root function
│   │   ├── 3.3.5 — convergence flag
│   │   └── 3.3.6 — substitute result
│   │
│   ├── Lesson 3.4 — Least squares
│   │   ├── 3.4.1 — least_squares
│   │   ├── 3.4.2 — residual vector
│   │   ├── 3.4.3 — initial parameters
│   │   ├── 3.4.4 — robust loss
│   │   ├── 3.4.5 — bounds
│   │   └── 3.4.6 — inspect residuals
│   │
│   └── Lesson 3.5 — Curve fitting
│       ├── 3.5.1 — curve_fit
│       ├── 3.5.2 — model equation
│       ├── 3.5.3 — x and y data
│       ├── 3.5.4 — starting values
│       ├── 3.5.5 — parameter covariance
│       └── 3.5.6 — residual plot
│
├── 04. Integration and interpolation
│   │
│   ├── Lesson 4.1 — Quadrature
│   │   ├── 4.1.1 — quad
│   │   ├── 4.1.2 — integrand
│   │   ├── 4.1.3 — integration limits
│   │   ├── 4.1.4 — error estimate
│   │   ├── 4.1.5 — singular behavior
│   │   └── 4.1.6 — known-integral check
│   │
│   ├── Lesson 4.2 — Sampled integration
│   │   ├── 4.2.1 — trapezoid
│   │   ├── 4.2.2 — simpson
│   │   ├── 4.2.3 — sample spacing
│   │   ├── 4.2.4 — cumulative integration
│   │   ├── 4.2.5 — irregular sampling
│   │   └── 4.2.6 — compare estimates
│   │
│   ├── Lesson 4.3 — Differential equations
│   │   ├── 4.3.1 — solve_ivp
│   │   ├── 4.3.2 — derivative function
│   │   ├── 4.3.3 — initial state
│   │   ├── 4.3.4 — time span
│   │   ├── 4.3.5 — tolerances
│   │   └── 4.3.6 — plot solution
│   │
│   ├── Lesson 4.4 — One-dimensional interpolation
│   │   ├── 4.4.1 — CubicSpline
│   │   ├── 4.4.2 — PchipInterpolator
│   │   ├── 4.4.3 — sorted knots
│   │   ├── 4.4.4 — boundary conditions
│   │   ├── 4.4.5 — extrapolation policy
│   │   └── 4.4.6 — error check
│   │
│   └── Lesson 4.5 — Multidimensional interpolation
│       ├── 4.5.1 — RegularGridInterpolator
│       ├── 4.5.2 — griddata
│       ├── 4.5.3 — coordinate arrays
│       ├── 4.5.4 — method choice
│       ├── 4.5.5 — out-of-bounds handling
│       └── 4.5.6 — compare estimates
│   ────────────────────────────────────────
│
├── 05. Statistics
│   │
│   ├── Lesson 5.1 — Probability distributions
│   │   ├── 5.1.1 — stats distribution objects
│   │   ├── 5.1.2 — parameters
│   │   ├── 5.1.3 — pdf and cdf
│   │   ├── 5.1.4 — ppf
│   │   ├── 5.1.5 — rvs
│   │   └── 5.1.6 — numerical example
│   │
│   ├── Lesson 5.2 — Descriptive and robust statistics
│   │   ├── 5.2.1 — describe
│   │   ├── 5.2.2 — variation
│   │   ├── 5.2.3 — skewness
│   │   ├── 5.2.4 — kurtosis
│   │   ├── 5.2.5 — median absolute deviation
│   │   └── 5.2.6 — outlier comparison
│   │
│   ├── Lesson 5.3 — Hypothesis tests
│   │   ├── 5.3.1 — ttest_ind
│   │   ├── 5.3.2 — paired test
│   │   ├── 5.3.3 — nonparametric alternative
│   │   ├── 5.3.4 — assumptions
│   │   ├── 5.3.5 — p-value and effect interpretation
│   │   └── 5.3.6 — synthetic example
│   │
│   ├── Lesson 5.4 — Correlation and association
│   │   ├── 5.4.1 — pearsonr
│   │   ├── 5.4.2 — spearmanr
│   │   ├── 5.4.3 — rank ties
│   │   ├── 5.4.4 — significance
│   │   ├── 5.4.5 — confidence interpretation
│   │   └── 5.4.6 — nonlinear example
│   │
│   └── Lesson 5.5 — Distribution fitting and resampling
│       ├── 5.5.1 — fit supported distributions
│       ├── 5.5.2 — empirical comparison
│       ├── 5.5.3 — bootstrap
│       ├── 5.5.4 — confidence intervals
│       ├── 5.5.5 — random seed
│       └── 5.5.6 — goodness check
│
├── 06. Signal and spatial processing
│   │
│   ├── Lesson 6.1 — Signal filtering
│   │   ├── 6.1.1 — Butterworth design
│   │   ├── 6.1.2 — sample rate
│   │   ├── 6.1.3 — cutoff
│   │   ├── 6.1.4 — SOS representation
│   │   ├── 6.1.5 — sosfiltfilt
│   │   └── 6.1.6 — compare filtered signal
│   │
│   ├── Lesson 6.2 — Frequency analysis
│   │   ├── 6.2.1 — scipy.fft
│   │   ├── 6.2.2 — frequency bins
│   │   ├── 6.2.3 — magnitude spectrum
│   │   ├── 6.2.4 — sampling frequency
│   │   ├── 6.2.5 — windowing
│   │   └── 6.2.6 — peak inspection
│   │
│   ├── Lesson 6.3 — Peak detection
│   │   ├── 6.3.1 — find_peaks
│   │   ├── 6.3.2 — height
│   │   ├── 6.3.3 — prominence
│   │   ├── 6.3.4 — distance
│   │   ├── 6.3.5 — peak properties
│   │   └── 6.3.6 — validate peaks
│   │
│   ├── Lesson 6.4 — Spatial distances
│   │   ├── 6.4.1 — distance.cdist
│   │   ├── 6.4.2 — distance.pdist
│   │   ├── 6.4.3 — metric parameter
│   │   ├── 6.4.4 — squareform
│   │   ├── 6.4.5 — pairwise shapes
│   │   └── 6.4.6 — inspect nearest pairs
│   │
│   └── Lesson 6.5 — Nearest-neighbor search
│       ├── 6.5.1 — KDTree
│       ├── 6.5.2 — spatial coordinates
│       ├── 6.5.3 — k query
│       ├── 6.5.4 — distance bounds
│       ├── 6.5.5 — ball query
│       └── 6.5.6 — compare brute force
│   ────────────────────────────────────────
│
└── 07. Image and applied projects
    │
    ├── Lesson 7.1 — Array image filters
    │   ├── 7.1.1 — ndimage.gaussian_filter
    │   ├── 7.1.2 — median_filter
    │   ├── 7.1.3 — boundary modes
    │   ├── 7.1.4 — channels
    │   ├── 7.1.5 — inspect difference
    │   └── 7.1.6 — benchmark
    │
    ├── Lesson 7.2 — Multidimensional transformations
    │   ├── 7.2.1 — ndimage.rotate
    │   ├── 7.2.2 — shift
    │   ├── 7.2.3 — spline order
    │   ├── 7.2.4 — coordinate mapping
    │   ├── 7.2.5 — fill value
    │   └── 7.2.6 — output comparison
    │
    ├── Lesson 7.3 — Special functions
    │   ├── 7.3.1 — scipy.special
    │   ├── 7.3.2 — gamma function
    │   ├── 7.3.3 — erf
    │   ├── 7.3.4 — stable evaluation
    │   ├── 7.3.5 — domain restrictions
    │   └── 7.3.6 — compare known values
    │
    ├── Lesson 7.4 — Scientific computation project
    │   ├── 7.4.1 — Synthetic measurements
    │   ├── 7.4.2 — fit model
    │   ├── 7.4.3 — quantify error
    │   ├── 7.4.4 — integrate prediction
    │   ├── 7.4.5 — sensitivity test
    │   └── 7.4.6 — reproducible report
    │
    └── Lesson 7.5 — Signal analysis project
        ├── 7.5.1 — Load samples
        ├── 7.5.2 — remove noise
        ├── 7.5.3 — frequency spectrum
        ├── 7.5.4 — peak detection
        ├── 7.5.5 — validate target
        └── 7.5.6 — report uncertainty
```
