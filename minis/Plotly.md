# Plotly — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Interactive Data Visualization
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://plotly.com/python/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small synthetic datasets, show trace and layout configuration, label axes and hover fields, and demonstrate the chart output. Teach interactions in code while keeping lesson cards and SVG diagrams static.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Figures and quick charts | 5 |
| 02. Analytical visualization | 5 |
| **Total** | **10** |

## Sections 01 and 02

```text
Plotly
│
├── 01. Figures and quick charts
│   │
│   ├── Lesson 1.1 — Setup and rendering
│   │   ├── 1.1.1 — Install plotly
│   │   ├── 1.1.2 — notebook renderer
│   │   ├── 1.1.3 — browser renderer
│   │   ├── 1.1.4 — sample data
│   │   ├── 1.1.5 — fig.show
│   │   └── 1.1.6 — export check
│   │
│   ├── Lesson 1.2 — Plotly Express
│   │   ├── 1.2.1 — DataFrame input
│   │   ├── 1.2.2 — x y mapping
│   │   ├── 1.2.3 — color grouping
│   │   ├── 1.2.4 — labels
│   │   ├── 1.2.5 — hover_data
│   │   └── 1.2.6 — inspect figure
│   │
│   ├── Lesson 1.3 — Graph objects
│   │   ├── 1.3.1 — Figure
│   │   ├── 1.3.2 — trace objects
│   │   ├── 1.3.3 — layout
│   │   ├── 1.3.4 — add_trace
│   │   ├── 1.3.5 — update_traces
│   │   └── 1.3.6 — inspect JSON
│   │
│   ├── Lesson 1.4 — Scatter and line charts
│   │   ├── 1.4.1 — Scatter marks
│   │   ├── 1.4.2 — line ordering
│   │   ├── 1.4.3 — grouping
│   │   ├── 1.4.4 — missing values
│   │   ├── 1.4.5 — axis labels
│   │   └── 1.4.6 — verify trends
│   │
│   └── Lesson 1.5 — Bar charts
│       ├── 1.5.1 — Bar orientation
│       ├── 1.5.2 — grouped bars
│       ├── 1.5.3 — stacked bars
│       ├── 1.5.4 — category order
│       ├── 1.5.5 — text labels
│       └── 1.5.6 — compare data
│
├── 02. Analytical visualization
│   │
│   ├── Lesson 2.1 — Distribution charts
│   │   ├── 2.1.1 — Histogram bins
│   │   ├── 2.1.2 — histnorm
│   │   ├── 2.1.3 — box plots
│   │   ├── 2.1.4 — violin plots
│   │   ├── 2.1.5 — outliers
│   │   └── 2.1.6 — compare distributions
│   │
│   ├── Lesson 2.2 — Heatmaps and matrices
│   │   ├── 2.2.1 — imshow
│   │   ├── 2.2.2 — Heatmap trace
│   │   ├── 2.2.3 — color scales
│   │   ├── 2.2.4 — colorbar range
│   │   ├── 2.2.5 — matrix labels
│   │   └── 2.2.6 — inspect values
│   │
│   ├── Lesson 2.3 — Time-series visualization
│   │   ├── 2.3.1 — Datetime parsing
│   │   ├── 2.3.2 — date axes
│   │   ├── 2.3.3 — range selector
│   │   ├── 2.3.4 — range slider
│   │   ├── 2.3.5 — missing periods
│   │   └── 2.3.6 — zoom behavior
│   │
│   ├── Lesson 2.4 — Facets and subplots
│   │   ├── 2.4.1 — Facet rows and columns
│   │   ├── 2.4.2 — make_subplots
│   │   ├── 2.4.3 — shared axes
│   │   ├── 2.4.4 — subplot labels
│   │   ├── 2.4.5 — secondary axis
│   │   └── 2.4.6 — verify readability
│   │
│   └── Lesson 2.5 — Statistical and uncertainty plots
│       ├── 2.5.1 — Error bars
│       ├── 2.5.2 — confidence bands
│       ├── 2.5.3 — reference lines
│       ├── 2.5.4 — regression trend support
│       ├── 2.5.5 — hover precision
│       └── 2.5.6 — explain uncertainty
│   ────────────────────────────────────────
```

[Full Plotly syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Plotly.md)
