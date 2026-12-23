# Keras — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Deep Learning
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://keras.io/guides/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Show tensor shapes and batch axes at each stage; identify the Keras backend and backend-specific APIs; explain compile, fit and inference behavior without assuming TensorFlow-only functionality.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Setup and model building | 5 |
| 02. Training workflow | 5 |
| **Total** | **10** |

## Sections 01 and 02

```text
Keras
│
├── 01. Setup and model building
│   │
│   ├── Lesson 1.1 — Keras environment
│   │   ├── 1.1.1 — Keras installation
│   │   ├── 1.1.2 — supported backend selection
│   │   ├── 1.1.3 — backend configuration
│   │   ├── 1.1.4 — import check
│   │   ├── 1.1.5 — device visibility
│   │   └── 1.1.6 — smoke test
│   │
│   ├── Lesson 1.2 — Tensor inputs
│   │   ├── 1.2.1 — Batch axis
│   │   ├── 1.2.2 — feature shape
│   │   ├── 1.2.3 — dtype
│   │   ├── 1.2.4 — Input layer
│   │   ├── 1.2.5 — tensor inspection
│   │   └── 1.2.6 — shape mismatch
│   │
│   ├── Lesson 1.3 — Sequential model
│   │   ├── 1.3.1 — Dense layers
│   │   ├── 1.3.2 — input shape
│   │   ├── 1.3.3 — activations
│   │   ├── 1.3.4 — model summary
│   │   ├── 1.3.5 — output width
│   │   └── 1.3.6 — forward pass
│   │
│   ├── Lesson 1.4 — Functional model
│   │   ├── 1.4.1 — Input tensors
│   │   ├── 1.4.2 — layer calls
│   │   ├── 1.4.3 — connected outputs
│   │   ├── 1.4.4 — branching
│   │   ├── 1.4.5 — model construction
│   │   └── 1.4.6 — summary
│   │
│   └── Lesson 1.5 — Subclassed models
│       ├── 1.5.1 — Model subclass
│       ├── 1.5.2 — __init__
│       ├── 1.5.3 — call method
│       ├── 1.5.4 — tracked layers
│       ├── 1.5.5 — build on sample input
│       └── 1.5.6 — inspect variables
│
├── 02. Training workflow
│   │
│   ├── Lesson 2.1 — Compile configuration
│   │   ├── 2.1.1 — Optimizer choice
│   │   ├── 2.1.2 — loss matching output
│   │   ├── 2.1.3 — metric selection
│   │   ├── 2.1.4 — compile
│   │   ├── 2.1.5 — logits setting
│   │   └── 2.1.6 — sanity check
│   │
│   ├── Lesson 2.2 — Training with fit
│   │   ├── 2.2.1 — Epochs
│   │   ├── 2.2.2 — batch size
│   │   ├── 2.2.3 — validation_data
│   │   ├── 2.2.4 — callbacks argument
│   │   ├── 2.2.5 — History object
│   │   └── 2.2.6 — plot curves
│   │
│   ├── Lesson 2.3 — Prediction and evaluation
│   │   ├── 2.3.1 — evaluate method
│   │   ├── 2.3.2 — predict method
│   │   ├── 2.3.3 — batch outputs
│   │   ├── 2.3.4 — label decoding
│   │   ├── 2.3.5 — held-out metrics
│   │   └── 2.3.6 — error cases
│   │
│   ├── Lesson 2.4 — Data adapters
│   │   ├── 2.4.1 — NumPy arrays
│   │   ├── 2.4.2 — backend-compatible datasets
│   │   ├── 2.4.3 — batches
│   │   ├── 2.4.4 — shuffling
│   │   ├── 2.4.5 — prefetch support
│   │   └── 2.4.6 — input validation
│   │
│   └── Lesson 2.5 — Callbacks
│       ├── 2.5.1 — EarlyStopping
│       ├── 2.5.2 — ModelCheckpoint
│       ├── 2.5.3 — ReduceLROnPlateau
│       ├── 2.5.4 — CSVLogger
│       ├── 2.5.5 — monitor direction
│       └── 2.5.6 — restore best weights
│   ────────────────────────────────────────
```

[Full Keras syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Keras.md)
