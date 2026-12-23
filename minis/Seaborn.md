# Seaborn — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Statistical Visualization
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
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
| **Total** | **10** |

## Sections 01 and 02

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
```

[Full Seaborn syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Seaborn.md)
