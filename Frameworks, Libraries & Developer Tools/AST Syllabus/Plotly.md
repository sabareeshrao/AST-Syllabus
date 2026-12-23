# Plotly — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Interactive Data Visualization
- **Sections:** 5
- **Lessons:** 25
- **Sublessons:** 150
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
| 03. Styling and interaction | 5 |
| 04. Advanced chart types | 5 |
| 05. Export and projects | 5 |
| **Total** | **25** |

## Complete syllabus tree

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
│
├── 03. Styling and interaction
│   │
│   ├── Lesson 3.1 — Layout customization
│   │   ├── 3.1.1 — Templates
│   │   ├── 3.1.2 — title
│   │   ├── 3.1.3 — margins
│   │   ├── 3.1.4 — size
│   │   ├── 3.1.5 — fonts
│   │   └── 3.1.6 — responsive rendering
│   │
│   ├── Lesson 3.2 — Hover and legends
│   │   ├── 3.2.1 — Hovertemplate
│   │   ├── 3.2.2 — customdata
│   │   ├── 3.2.3 — legend groups
│   │   ├── 3.2.4 — trace names
│   │   ├── 3.2.5 — hovermode
│   │   └── 3.2.6 — test labels
│   │
│   ├── Lesson 3.3 — Axis formatting
│   │   ├── 3.3.1 — Linear and log
│   │   ├── 3.3.2 — tick formats
│   │   ├── 3.3.3 — category order
│   │   ├── 3.3.4 — axis ranges
│   │   ├── 3.3.5 — units
│   │   └── 3.3.6 — prevent misleading scales
│   │
│   ├── Lesson 3.4 — Annotations and shapes
│   │   ├── 3.4.1 — add_annotation
│   │   ├── 3.4.2 — add_shape
│   │   ├── 3.4.3 — reference lines
│   │   ├── 3.4.4 — data coordinates
│   │   ├── 3.4.5 — paper coordinates
│   │   └── 3.4.6 — inspect placement
│   │
│   └── Lesson 3.5 — Controls and animation
│       ├── 3.5.1 — Update menus
│       ├── 3.5.2 — visibility toggle
│       ├── 3.5.3 — animation frame
│       ├── 3.5.4 — slider
│       ├── 3.5.5 — consistent axis range
│       └── 3.5.6 — test transitions
│
├── 04. Advanced chart types
│   │
│   ├── Lesson 4.1 — Maps
│   │   ├── 4.1.1 — Supported map traces
│   │   ├── 4.1.2 — latitude and longitude
│   │   ├── 4.1.3 — GeoJSON keys
│   │   ├── 4.1.4 — basemap options
│   │   ├── 4.1.5 — geographic data validation
│   │   └── 4.1.6 — render map
│   │
│   ├── Lesson 4.2 — 3D charts
│   │   ├── 4.2.1 — Scatter3d
│   │   ├── 4.2.2 — surface
│   │   ├── 4.2.3 — camera
│   │   ├── 4.2.4 — z-axis units
│   │   ├── 4.2.5 — color scale
│   │   └── 4.2.6 — interpret perspective
│   │
│   ├── Lesson 4.3 — Hierarchical charts
│   │   ├── 4.3.1 — Treemap
│   │   ├── 4.3.2 — sunburst
│   │   ├── 4.3.3 — identifiers
│   │   ├── 4.3.4 — parent relationships
│   │   ├── 4.3.5 — branch values
│   │   └── 4.3.6 — inspect totals
│   │
│   ├── Lesson 4.4 — Flow and financial charts
│   │   ├── 4.4.1 — Sankey nodes
│   │   ├── 4.4.2 — link values
│   │   ├── 4.4.3 — candlestick OHLC
│   │   ├── 4.4.4 — hover labels
│   │   ├── 4.4.5 — source data validity
│   │   └── 4.4.6 — interpret different charts
│   │
│   └── Lesson 4.5 — Large data visuals
│       ├── 4.5.1 — WebGL trace support
│       ├── 4.5.2 — downsampling
│       ├── 4.5.3 — aggregation
│       ├── 4.5.4 — marker density
│       ├── 4.5.5 — memory limits
│       └── 4.5.6 — responsiveness test
│   ────────────────────────────────────────
│
└── 05. Export and projects
    │
    ├── Lesson 5.1 — HTML export
    │   ├── 5.1.1 — write_html
    │   ├── 5.1.2 — embedded versus CDN JS
    │   ├── 5.1.3 — figure responsiveness
    │   ├── 5.1.4 — local assets
    │   ├── 5.1.5 — offline test
    │   └── 5.1.6 — file inspection
    │
    ├── Lesson 5.2 — Static export
    │   ├── 5.2.1 — Image export dependency
    │   ├── 5.2.2 — PNG SVG PDF
    │   ├── 5.2.3 — scale factor
    │   ├── 5.2.4 — dimensions
    │   ├── 5.2.5 — font consistency
    │   └── 5.2.6 — verify output
    │
    ├── Lesson 5.3 — Dash integration
    │   ├── 5.3.1 — Dash app layout
    │   ├── 5.3.2 — Graph component
    │   ├── 5.3.3 — input callback
    │   ├── 5.3.4 — output figure
    │   ├── 5.3.5 — update data
    │   └── 5.3.6 — local smoke test
    │
    ├── Lesson 5.4 — Interactive analytics project
    │   ├── 5.4.1 — Prepare data
    │   ├── 5.4.2 — KPI choice
    │   ├── 5.4.3 — linked filters
    │   ├── 5.4.4 — trend and category charts
    │   ├── 5.4.5 — hover details
    │   └── 5.4.6 — test scenarios
    │
    └── Lesson 5.5 — Visualization deployment
        ├── 5.5.1 — Dependency versions
        ├── 5.5.2 — data privacy
        ├── 5.5.3 — responsive testing
        ├── 5.5.4 — error states
        ├── 5.5.5 — performance check
        └── 5.5.6 — deliver artifact
```
