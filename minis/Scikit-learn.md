# Scikit-learn — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Machine Learning
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://scikit-learn.org/stable/user_guide.html

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small tabular or text datasets, show fit/transform/predict inputs and outputs, keep preprocessing inside training folds, and never select parameters on the held-out test set.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Setup and estimator workflow | 5 |
| 02. Preprocessing | 5 |
| **Total** | **10** |

## Sections 01 and 02

```text
Scikit-learn
│
├── 01. Setup and estimator workflow
│   │
│   ├── Lesson 1.1 — Environment setup
│   │   ├── 1.1.1 — Virtual environment
│   │   ├── 1.1.2 — package install
│   │   ├── 1.1.3 — version check
│   │   ├── 1.1.4 — import convention
│   │   ├── 1.1.5 — sample dataset
│   │   └── 1.1.6 — smoke test
│   │
│   ├── Lesson 1.2 — Dataset interface
│   │   ├── 1.2.1 — Load bundled data
│   │   ├── 1.2.2 — inspect data and target
│   │   ├── 1.2.3 — feature names
│   │   ├── 1.2.4 — shapes and dtypes
│   │   ├── 1.2.5 — sample rows
│   │   └── 1.2.6 — convert to DataFrame
│   │
│   ├── Lesson 1.3 — Estimator lifecycle
│   │   ├── 1.3.1 — Instantiate estimator
│   │   ├── 1.3.2 — hyperparameters
│   │   ├── 1.3.3 — fit method
│   │   ├── 1.3.4 — learned attributes
│   │   ├── 1.3.5 — predict method
│   │   └── 1.3.6 — inspect predictions
│   │
│   ├── Lesson 1.4 — Train and test split
│   │   ├── 1.4.1 — Independent test set
│   │   ├── 1.4.2 — test_size
│   │   ├── 1.4.3 — random_state
│   │   ├── 1.4.4 — stratify option
│   │   ├── 1.4.5 — separate arrays
│   │   └── 1.4.6 — verify split
│   │
│   └── Lesson 1.5 — Baseline models
│       ├── 1.5.1 — DummyClassifier
│       ├── 1.5.2 — DummyRegressor
│       ├── 1.5.3 — baseline strategy
│       ├── 1.5.4 — fit baseline
│       ├── 1.5.5 — score baseline
│       └── 1.5.6 — compare candidate
│
├── 02. Preprocessing
│   │
│   ├── Lesson 2.1 — Missing values
│   │   ├── 2.1.1 — Inspect nulls
│   │   ├── 2.1.2 — SimpleImputer strategies
│   │   ├── 2.1.3 — fit on training
│   │   ├── 2.1.4 — transform test
│   │   ├── 2.1.5 — indicator feature
│   │   └── 2.1.6 — verify shape
│   │
│   ├── Lesson 2.2 — Feature scaling
│   │   ├── 2.2.1 — StandardScaler
│   │   ├── 2.2.2 — MinMaxScaler
│   │   ├── 2.2.3 — RobustScaler
│   │   ├── 2.2.4 — fit statistics
│   │   ├── 2.2.5 — transform features
│   │   └── 2.2.6 — compare scales
│   │
│   ├── Lesson 2.3 — Categorical encoding
│   │   ├── 2.3.1 — OneHotEncoder
│   │   ├── 2.3.2 — unknown categories
│   │   ├── 2.3.3 — OrdinalEncoder
│   │   ├── 2.3.4 — sparse output
│   │   ├── 2.3.5 — feature names
│   │   └── 2.3.6 — inspect transformed row
│   │
│   ├── Lesson 2.4 — ColumnTransformer
│   │   ├── 2.4.1 — Numeric columns
│   │   ├── 2.4.2 — categorical columns
│   │   ├── 2.4.3 — named transformers
│   │   ├── 2.4.4 — remainder behavior
│   │   ├── 2.4.5 — output names
│   │   └── 2.4.6 — combined transform
│   │
│   └── Lesson 2.5 — Pipelines
│       ├── 2.5.1 — Step naming
│       ├── 2.5.2 — chained transformers
│       ├── 2.5.3 — final estimator
│       ├── 2.5.4 — fit predict
│       ├── 2.5.5 — nested parameters
│       └── 2.5.6 — leakage check
│   ────────────────────────────────────────
```

[Full Scikit-learn syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Scikit-learn.md)
