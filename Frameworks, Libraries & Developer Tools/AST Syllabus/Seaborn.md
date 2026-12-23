# Seaborn — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Statistical Visualization
- **Sections:** 4
- **Lessons:** 20
- **Sublessons:** 120
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://seaborn.pydata.org/tutorial.html

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small tidy synthetic datasets, show exactly how columns map to plot marks, label units and explain the statistic or aggregation. Include the actual generated plot when illustrating the result, not misleading precision or causal claims.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Getting started | 5 |
| 02. Distributions and categories | 5 |
| 03. Multivariable visualization | 5 |
| 04. Applied visualization | 5 |
| **Total** | **20** |

## Complete syllabus tree

```text
Seaborn
│
├── 01. Getting started
│   │
│   ├── Lesson 1.1 — Library setup
│   │   ├── 1.1.1 — Install seaborn
│   │   ├── 1.1.2 — pandas input
│   │   ├── 1.1.3 — Matplotlib backend
│   │   ├── 1.1.4 — set_theme
│   │   ├── 1.1.5 — dataset sample
│   │   └── 1.1.6 — figure render
│   │
│   ├── Lesson 1.2 — Data organization
│   │   ├── 1.2.1 — Long-form data
│   │   ├── 1.2.2 — wide-form data
│   │   ├── 1.2.3 — variable mapping
│   │   ├── 1.2.4 — hue grouping
│   │   ├── 1.2.5 — missing values
│   │   └── 1.2.6 — reshape example
│   │
│   ├── Lesson 1.3 — Axes and figures
│   │   ├── 1.3.1 — Axes-level functions
│   │   ├── 1.3.2 — figure-level functions
│   │   ├── 1.3.3 — shared axes
│   │   ├── 1.3.4 — figure size
│   │   ├── 1.3.5 — layout
│   │   └── 1.3.6 — save output
│   │
│   ├── Lesson 1.4 — Color and styling
│   │   ├── 1.4.1 — Color palettes
│   │   ├── 1.4.2 — categorical versus sequential
│   │   ├── 1.4.3 — theme context
│   │   ├── 1.4.4 — axes labels
│   │   ├── 1.4.5 — accessible contrasts
│   │   └── 1.4.6 — compare styles
│   │
│   └── Lesson 1.5 — Relational plots
│       ├── 1.5.1 — scatterplot
│       ├── 1.5.2 — lineplot
│       ├── 1.5.3 — x and y mapping
│       ├── 1.5.4 — hue size style
│       ├── 1.5.5 — aggregation behavior
│       └── 1.5.6 — inspect plot
│
├── 02. Distributions and categories
│   │
│   ├── Lesson 2.1 — Histogram and ECDF
│   │   ├── 2.1.1 — histplot
│   │   ├── 2.1.2 — bins
│   │   ├── 2.1.3 — normalization
│   │   ├── 2.1.4 — ecdfplot
│   │   ├── 2.1.5 — group comparison
│   │   └── 2.1.6 — inspect distribution
│   │
│   ├── Lesson 2.2 — Density plots
│   │   ├── 2.2.1 — kdeplot
│   │   ├── 2.2.2 — bandwidth
│   │   ├── 2.2.3 — common normalization
│   │   ├── 2.2.4 — filled densities
│   │   ├── 2.2.5 — bounded-variable caveat
│   │   └── 2.2.6 — compare shapes
│   │
│   ├── Lesson 2.3 — Categorical scatter
│   │   ├── 2.3.1 — stripplot
│   │   ├── 2.3.2 — swarmplot
│   │   ├── 2.3.3 — jitter
│   │   ├── 2.3.4 — dodge
│   │   ├── 2.3.5 — overcrowding
│   │   └── 2.3.6 — compare groups
│   │
│   ├── Lesson 2.4 — Box and violin plots
│   │   ├── 2.4.1 — boxplot
│   │   ├── 2.4.2 — quartiles
│   │   ├── 2.4.3 — whiskers
│   │   ├── 2.4.4 — violin density
│   │   ├── 2.4.5 — inner marks
│   │   └── 2.4.6 — inspect outliers
│   │
│   └── Lesson 2.5 — Estimate plots
│       ├── 2.5.1 — barplot
│       ├── 2.5.2 — pointplot
│       ├── 2.5.3 — estimator
│       ├── 2.5.4 — errorbar options
│       ├── 2.5.5 — sample counts
│       └── 2.5.6 — interpretation check
│   ────────────────────────────────────────
│
├── 03. Multivariable visualization
│   │
│   ├── Lesson 3.1 — Faceting
│   │   ├── 3.1.1 — relplot
│   │   ├── 3.1.2 — catplot
│   │   ├── 3.1.3 — displot
│   │   ├── 3.1.4 — row and col
│   │   ├── 3.1.5 — shared scales
│   │   └── 3.1.6 — facet labels
│   │
│   ├── Lesson 3.2 — Pair plots
│   │   ├── 3.2.1 — pairplot
│   │   ├── 3.2.2 — numerical selection
│   │   ├── 3.2.3 — hue
│   │   ├── 3.2.4 — diagonal kind
│   │   ├── 3.2.5 — corner layout
│   │   └── 3.2.6 — inspect relationships
│   │
│   ├── Lesson 3.3 — Joint plots
│   │   ├── 3.3.1 — jointplot
│   │   ├── 3.3.2 — marginal distributions
│   │   ├── 3.3.3 — kind selection
│   │   ├── 3.3.4 — group limitations
│   │   ├── 3.3.5 — annotate axes
│   │   └── 3.3.6 — inspect dependence
│   │
│   ├── Lesson 3.4 — Regression plots
│   │   ├── 3.4.1 — regplot
│   │   ├── 3.4.2 — lmplot
│   │   ├── 3.4.3 — fitted line
│   │   ├── 3.4.4 — confidence interval
│   │   ├── 3.4.5 — residual inspection
│   │   └── 3.4.6 — avoid causal inference
│   │
│   └── Lesson 3.5 — Heatmaps and clustering
│       ├── 3.5.1 — heatmap
│       ├── 3.5.2 — pivoted matrix
│       ├── 3.5.3 — colorbar
│       ├── 3.5.4 — annotations
│       ├── 3.5.5 — clustermap
│       └── 3.5.6 — interpret ordering
│
└── 04. Applied visualization
    │
    ├── Lesson 4.1 — Objects interface
    │   ├── 4.1.1 — Plot object
    │   ├── 4.1.2 — mark selection
    │   ├── 4.1.3 — variable mapping
    │   ├── 4.1.4 — stat and move transforms
    │   ├── 4.1.5 — scales
    │   └── 4.1.6 — render composition
    │
    ├── Lesson 4.2 — Matplotlib customization
    │   ├── 4.2.1 — Access Axes
    │   ├── 4.2.2 — titles
    │   ├── 4.2.3 — ticks
    │   ├── 4.2.4 — legend placement
    │   ├── 4.2.5 — layout adjustment
    │   └── 4.2.6 — export
    │
    ├── Lesson 4.3 — Statistical uncertainty
    │   ├── 4.3.1 — Sample variability
    │   ├── 4.3.2 — confidence intervals
    │   ├── 4.3.3 — bootstrap settings
    │   ├── 4.3.4 — unequal groups
    │   ├── 4.3.5 — transparent labels
    │   └── 4.3.6 — compare estimates
    │
    ├── Lesson 4.4 — Exploratory dashboard
    │   ├── 4.4.1 — Prepare tidy data
    │   ├── 4.4.2 — distribution view
    │   ├── 4.4.3 — group comparison
    │   ├── 4.4.4 — correlation matrix
    │   ├── 4.4.5 — consistent palette
    │   └── 4.4.6 — export figures
    │
    └── Lesson 4.5 — Publication-quality report
        ├── 4.5.1 — Choose plot types
        ├── 4.5.2 — validate axis units
        ├── 4.5.3 — readable annotations
        ├── 4.5.4 — accessible colors
        ├── 4.5.5 — image format
        └── 4.5.6 — final inspection
```
