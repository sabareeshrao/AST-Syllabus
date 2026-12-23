# XGBoost — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Gradient Boosting
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://xgboost.readthedocs.io/en/stable/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small synthetic tabular datasets, distinguish native and sklearn-compatible APIs, show evaluation curves and model outputs, prevent leakage and preserve the held-out test set.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Getting started and data | 5 |
| 02. Objectives and tree configuration | 5 |
| **Total** | **10** |

## Sections 01 and 02

```text
XGBoost
│
├── 01. Getting started and data
│   │
│   ├── Lesson 1.1 — XGBoost environment
│   │   ├── 1.1.1 — Install package
│   │   ├── 1.1.2 — version inspection
│   │   ├── 1.1.3 — imports
│   │   ├── 1.1.4 — CPU device
│   │   ├── 1.1.5 — small dataset
│   │   └── 1.1.6 — smoke test
│   │
│   ├── Lesson 1.2 — Data interface
│   │   ├── 1.2.1 — Feature matrix
│   │   ├── 1.2.2 — labels
│   │   ├── 1.2.3 — DMatrix
│   │   ├── 1.2.4 — feature names
│   │   ├── 1.2.5 — missing values
│   │   └── 1.2.6 — inspect shape
│   │
│   ├── Lesson 1.3 — Scikit-learn wrappers
│   │   ├── 1.3.1 — XGBClassifier
│   │   ├── 1.3.2 — XGBRegressor
│   │   ├── 1.3.3 — fit
│   │   ├── 1.3.4 — predict
│   │   ├── 1.3.5 — predict_proba
│   │   └── 1.3.6 — learned booster
│   │
│   ├── Lesson 1.4 — Training API
│   │   ├── 1.4.1 — xgboost.train
│   │   ├── 1.4.2 — parameter dictionary
│   │   ├── 1.4.3 — num_boost_round
│   │   ├── 1.4.4 — evaluation list
│   │   ├── 1.4.5 — Booster object
│   │   └── 1.4.6 — predict DMatrix
│   │
│   └── Lesson 1.5 — Train validation test splits
│       ├── 1.5.1 — Random split
│       ├── 1.5.2 — stratification
│       ├── 1.5.3 — time or group split
│       ├── 1.5.4 — leakage checks
│       ├── 1.5.5 — evaluation set
│       └── 1.5.6 — held-out preservation
│
├── 02. Objectives and tree configuration
│   │
│   ├── Lesson 2.1 — Regression objectives
│   │   ├── 2.1.1 — Squared error objective
│   │   ├── 2.1.2 — absolute-error support
│   │   ├── 2.1.3 — target units
│   │   ├── 2.1.4 — eval metric
│   │   ├── 2.1.5 — residual inspection
│   │   └── 2.1.6 — baseline comparison
│   │
│   ├── Lesson 2.2 — Binary classification
│   │   ├── 2.2.1 — Logistic objective
│   │   ├── 2.2.2 — probability predictions
│   │   ├── 2.2.3 — class labels
│   │   ├── 2.2.4 — logloss metric
│   │   ├── 2.2.5 — decision threshold
│   │   └── 2.2.6 — confusion matrix
│   │
│   ├── Lesson 2.3 — Multiclass classification
│   │   ├── 2.3.1 — Class encoding
│   │   ├── 2.3.2 — multiclass objective
│   │   ├── 2.3.3 — class count
│   │   ├── 2.3.4 — probability matrix
│   │   ├── 2.3.5 — argmax
│   │   └── 2.3.6 — confusion matrix
│   │
│   ├── Lesson 2.4 — Tree construction
│   │   ├── 2.4.1 — Tree booster
│   │   ├── 2.4.2 — max_depth
│   │   ├── 2.4.3 — min_child_weight
│   │   ├── 2.4.4 — tree_method
│   │   ├── 2.4.5 — split parameters
│   │   └── 2.4.6 — inspect tree
│   │
│   └── Lesson 2.5 — Boosting controls
│       ├── 2.5.1 — Learning rate
│       ├── 2.5.2 — boosting rounds
│       ├── 2.5.3 — subsample
│       ├── 2.5.4 — column sampling
│       ├── 2.5.5 — regularization
│       └── 2.5.6 — compare validation curves
│   ────────────────────────────────────────
```

[Full XGBoost syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/XGBoost.md)
