# SciPy — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Scientific Computing
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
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
| **Total** | **10** |

## Sections 01 and 02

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
```

[Full SciPy syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/SciPy.md)
