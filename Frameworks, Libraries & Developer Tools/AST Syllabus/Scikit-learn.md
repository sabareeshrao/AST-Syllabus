# Scikit-learn — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Machine Learning
- **Sections:** 9
- **Lessons:** 45
- **Sublessons:** 270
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
| 03. Regression estimators | 5 |
| 04. Classification estimators | 5 |
| 05. Model evaluation | 5 |
| 06. Tuning and selection | 5 |
| 07. Unsupervised workflows | 5 |
| 08. Practical data workflows | 5 |
| 09. Deployment and projects | 5 |
| **Total** | **45** |

## Complete syllabus tree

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
│
├── 03. Regression estimators
│   │
│   ├── Lesson 3.1 — Linear regression
│   │   ├── 3.1.1 — LinearRegression
│   │   ├── 3.1.2 — feature matrix
│   │   ├── 3.1.3 — target vector
│   │   ├── 3.1.4 — coefficient attributes
│   │   ├── 3.1.5 — intercept
│   │   └── 3.1.6 — residual check
│   │
│   ├── Lesson 3.2 — Regularized linear models
│   │   ├── 3.2.1 — Ridge
│   │   ├── 3.2.2 — Lasso
│   │   ├── 3.2.3 — ElasticNet
│   │   ├── 3.2.4 — alpha parameter
│   │   ├── 3.2.5 — compare coefficients
│   │   └── 3.2.6 — validation score
│   │
│   ├── Lesson 3.3 — Tree regression
│   │   ├── 3.3.1 — DecisionTreeRegressor
│   │   ├── 3.3.2 — depth limit
│   │   ├── 3.3.3 — leaf size
│   │   ├── 3.3.4 — predictions
│   │   ├── 3.3.5 — tree visualization
│   │   └── 3.3.6 — overfit check
│   │
│   ├── Lesson 3.4 — Ensemble regression
│   │   ├── 3.4.1 — RandomForestRegressor
│   │   ├── 3.4.2 — tree count
│   │   ├── 3.4.3 — random seed
│   │   ├── 3.4.4 — feature importance
│   │   ├── 3.4.5 — validation
│   │   └── 3.4.6 — compare baseline
│   │
│   └── Lesson 3.5 — Gradient boosting regression
│       ├── 3.5.1 — GradientBoostingRegressor
│       ├── 3.5.2 — stages
│       ├── 3.5.3 — learning rate
│       ├── 3.5.4 — depth
│       ├── 3.5.5 — residual error
│       └── 3.5.6 — score comparison
│
├── 04. Classification estimators
│   │
│   ├── Lesson 4.1 — Logistic regression
│   │   ├── 4.1.1 — LogisticRegression
│   │   ├── 4.1.2 — regularization C
│   │   ├── 4.1.3 — class labels
│   │   ├── 4.1.4 — predict_proba
│   │   ├── 4.1.5 — decision threshold
│   │   └── 4.1.6 — probability inspection
│   │
│   ├── Lesson 4.2 — Nearest neighbors
│   │   ├── 4.2.1 — KNeighborsClassifier
│   │   ├── 4.2.2 — neighbors parameter
│   │   ├── 4.2.3 — distance metric
│   │   ├── 4.2.4 — scaling pipeline
│   │   ├── 4.2.5 — class vote
│   │   └── 4.2.6 — validation
│   │
│   ├── Lesson 4.3 — Support vector classifier
│   │   ├── 4.3.1 — SVC
│   │   ├── 4.3.2 — kernel choice
│   │   ├── 4.3.3 — C and gamma
│   │   ├── 4.3.4 — decision_function
│   │   ├── 4.3.5 — scaling
│   │   └── 4.3.6 — evaluate boundaries
│   │
│   ├── Lesson 4.4 — Decision trees
│   │   ├── 4.4.1 — DecisionTreeClassifier
│   │   ├── 4.4.2 — split criterion
│   │   ├── 4.4.3 — max_depth
│   │   ├── 4.4.4 — class probability
│   │   ├── 4.4.5 — plot_tree
│   │   └── 4.4.6 — prune comparison
│   │
│   └── Lesson 4.5 — Forest and boosting classifiers
│       ├── 4.5.1 — RandomForestClassifier
│       ├── 4.5.2 — HistGradientBoostingClassifier
│       ├── 4.5.3 — class weights
│       ├── 4.5.4 — parameter contrasts
│       ├── 4.5.5 — prediction outputs
│       └── 4.5.6 — baseline comparison
│   ────────────────────────────────────────
│
├── 05. Model evaluation
│   │
│   ├── Lesson 5.1 — Regression metrics
│   │   ├── 5.1.1 — MAE
│   │   ├── 5.1.2 — MSE
│   │   ├── 5.1.3 — RMSE
│   │   ├── 5.1.4 — R-squared
│   │   ├── 5.1.5 — residual plot
│   │   └── 5.1.6 — metric selection
│   │
│   ├── Lesson 5.2 — Classification metrics
│   │   ├── 5.2.1 — Confusion matrix
│   │   ├── 5.2.2 — accuracy
│   │   ├── 5.2.3 — precision
│   │   ├── 5.2.4 — recall
│   │   ├── 5.2.5 — F1
│   │   └── 5.2.6 — classification report
│   │
│   ├── Lesson 5.3 — Probability and ranking metrics
│   │   ├── 5.3.1 — ROC curve
│   │   ├── 5.3.2 — ROC AUC
│   │   ├── 5.3.3 — precision-recall curve
│   │   ├── 5.3.4 — average precision
│   │   ├── 5.3.5 — probability score
│   │   └── 5.3.6 — threshold tradeoff
│   │
│   ├── Lesson 5.4 — Cross-validation
│   │   ├── 5.4.1 — KFold
│   │   ├── 5.4.2 — StratifiedKFold
│   │   ├── 5.4.3 — cross_val_score
│   │   ├── 5.4.4 — cross_validate
│   │   ├── 5.4.5 — fold variability
│   │   └── 5.4.6 — holdout preservation
│   │
│   └── Lesson 5.5 — Specialized data splits
│       ├── 5.5.1 — GroupKFold
│       ├── 5.5.2 — TimeSeriesSplit
│       ├── 5.5.3 — group leakage
│       ├── 5.5.4 — chronological order
│       ├── 5.5.5 — fold indices
│       └── 5.5.6 — compare random splits
│
├── 06. Tuning and selection
│   │
│   ├── Lesson 6.1 — Grid search
│   │   ├── 6.1.1 — Parameter grid
│   │   ├── 6.1.2 — GridSearchCV
│   │   ├── 6.1.3 — scoring
│   │   ├── 6.1.4 — CV splitter
│   │   ├── 6.1.5 — best_params_
│   │   └── 6.1.6 — refit result
│   │
│   ├── Lesson 6.2 — Random search
│   │   ├── 6.2.1 — Parameter distributions
│   │   ├── 6.2.2 — RandomizedSearchCV
│   │   ├── 6.2.3 — n_iter
│   │   ├── 6.2.4 — scoring
│   │   ├── 6.2.5 — random seed
│   │   └── 6.2.6 — compare search cost
│   │
│   ├── Lesson 6.3 — Learning and validation curves
│   │   ├── 6.3.1 — Training sizes
│   │   ├── 6.3.2 — learning_curve
│   │   ├── 6.3.3 — validation_curve
│   │   ├── 6.3.4 — parameter axis
│   │   ├── 6.3.5 — train and validation scores
│   │   └── 6.3.6 — diagnose gap
│   │
│   ├── Lesson 6.4 — Feature selection
│   │   ├── 6.4.1 — SelectKBest
│   │   ├── 6.4.2 — scoring function
│   │   ├── 6.4.3 — model-based selection
│   │   ├── 6.4.4 — pipeline placement
│   │   ├── 6.4.5 — selected mask
│   │   └── 6.4.6 — validate score
│   │
│   └── Lesson 6.5 — Calibration
│       ├── 6.5.1 — Calibration curve
│       ├── 6.5.2 — CalibratedClassifierCV
│       ├── 6.5.3 — sigmoid method
│       ├── 6.5.4 — isotonic method
│       ├── 6.5.5 — held-out check
│       └── 6.5.6 — compare reliability
│   ────────────────────────────────────────
│
├── 07. Unsupervised workflows
│   │
│   ├── Lesson 7.1 — K-means
│   │   ├── 7.1.1 — KMeans
│   │   ├── 7.1.2 — cluster count
│   │   ├── 7.1.3 — initialization
│   │   ├── 7.1.4 — labels and centers
│   │   ├── 7.1.5 — inertia
│   │   └── 7.1.6 — visualize clusters
│   │
│   ├── Lesson 7.2 — Density and hierarchical clustering
│   │   ├── 7.2.1 — DBSCAN
│   │   ├── 7.2.2 — eps and min_samples
│   │   ├── 7.2.3 — noise label
│   │   ├── 7.2.4 — AgglomerativeClustering
│   │   ├── 7.2.5 — linkage choice
│   │   └── 7.2.6 — compare assignments
│   │
│   ├── Lesson 7.3 — PCA
│   │   ├── 7.3.1 — PCA components
│   │   ├── 7.3.2 — scaling
│   │   ├── 7.3.3 — fit_transform
│   │   ├── 7.3.4 — explained variance ratio
│   │   ├── 7.3.5 — projected features
│   │   └── 7.3.6 — reconstruction
│   │
│   ├── Lesson 7.4 — Anomaly detection
│   │   ├── 7.4.1 — IsolationForest
│   │   ├── 7.4.2 — contamination
│   │   ├── 7.4.3 — score_samples
│   │   ├── 7.4.4 — novelty distinction
│   │   ├── 7.4.5 — thresholds
│   │   └── 7.4.6 — review flagged rows
│   │
│   └── Lesson 7.5 — Cluster evaluation
│       ├── 7.5.1 — Silhouette score
│       ├── 7.5.2 — adjusted rand score
│       ├── 7.5.3 — cluster sizes
│       ├── 7.5.4 — noise treatment
│       ├── 7.5.5 — projection plot
│       └── 7.5.6 — sensitivity check
│
├── 08. Practical data workflows
│   │
│   ├── Lesson 8.1 — Text features
│   │   ├── 8.1.1 — CountVectorizer
│   │   ├── 8.1.2 — TfidfVectorizer
│   │   ├── 8.1.3 — vocabulary
│   │   ├── 8.1.4 — n-grams
│   │   ├── 8.1.5 — sparse matrix
│   │   └── 8.1.6 — text pipeline
│   │
│   ├── Lesson 8.2 — Imbalanced classification
│   │   ├── 8.2.1 — Class distribution
│   │   ├── 8.2.2 — class_weight
│   │   ├── 8.2.3 — stratified split
│   │   ├── 8.2.4 — balanced metrics
│   │   ├── 8.2.5 — threshold selection
│   │   └── 8.2.6 — compare baseline
│   │
│   ├── Lesson 8.3 — Custom transformers
│   │   ├── 8.3.1 — BaseEstimator
│   │   ├── 8.3.2 — TransformerMixin
│   │   ├── 8.3.3 — fit contract
│   │   ├── 8.3.4 — transform contract
│   │   ├── 8.3.5 — parameter introspection
│   │   └── 8.3.6 — test pipeline
│   │
│   ├── Lesson 8.4 — Model interpretation
│   │   ├── 8.4.1 — Permutation importance
│   │   ├── 8.4.2 — repeated permutations
│   │   ├── 8.4.3 — held-out score
│   │   ├── 8.4.4 — correlated features
│   │   ├── 8.4.5 — partial dependence
│   │   └── 8.4.6 — limitations
│   │
│   └── Lesson 8.5 — Incremental estimation
│       ├── 8.5.1 — partial_fit support
│       ├── 8.5.2 — batch generator
│       ├── 8.5.3 — initial classes
│       ├── 8.5.4 — incremental scaling
│       ├── 8.5.5 — monitoring score
│       └── 8.5.6 — compare batch fit
│   ────────────────────────────────────────
│
└── 09. Deployment and projects
    │
    ├── Lesson 9.1 — Persistence
    │   ├── 9.1.1 — joblib serialization
    │   ├── 9.1.2 — trusted artifact loading
    │   ├── 9.1.3 — version metadata
    │   ├── 9.1.4 — pipeline saving
    │   ├── 9.1.5 — reload prediction
    │   └── 9.1.6 — equivalence test
    │
    ├── Lesson 9.2 — Prediction service
    │   ├── 9.2.1 — Input schema
    │   ├── 9.2.2 — preprocessing reuse
    │   ├── 9.2.3 — inference function
    │   ├── 9.2.4 — output labels
    │   ├── 9.2.5 — bad input handling
    │   └── 9.2.6 — smoke test
    │
    ├── Lesson 9.3 — Reproducible experiment
    │   ├── 9.3.1 — Pinned environment
    │   ├── 9.3.2 — dataset fingerprint
    │   ├── 9.3.3 — random seeds
    │   ├── 9.3.4 — config file
    │   ├── 9.3.5 — metrics logging
    │   └── 9.3.6 — rerun check
    │
    ├── Lesson 9.4 — Monitoring models
    │   ├── 9.4.1 — Feature drift
    │   ├── 9.4.2 — missing rate
    │   ├── 9.4.3 — label availability
    │   ├── 9.4.4 — score degradation
    │   ├── 9.4.5 — alert thresholds
    │   └── 9.4.6 — retraining decision
    │
    └── Lesson 9.5 — Capstone tabular prediction
        ├── 9.5.1 — Define task
        ├── 9.5.2 — construct split
        ├── 9.5.3 — create pipeline
        ├── 9.5.4 — tune candidate
        ├── 9.5.5 — evaluate once
        └── 9.5.6 — package model
```
