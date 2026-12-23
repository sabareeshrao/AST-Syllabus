# OpenCV — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Computer Vision
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://docs.opencv.org/4.x/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use small synthetic or authorized images and videos; show image shapes, pixel coordinates, BGR/RGB differences and before/after results. Avoid storing identifiable information; verify GUI and contrib package availability.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Images and environment | 5 |
| 02. Geometry and pixel operations | 5 |
| **Total** | **10** |

## Sections 01 and 02

```text
OpenCV
│
├── 01. Images and environment
│   │
│   ├── Lesson 1.1 — OpenCV setup
│   │   ├── 1.1.1 — Python virtual environment
│   │   ├── 1.1.2 — package variants
│   │   ├── 1.1.3 — import cv2
│   │   ├── 1.1.4 — version check
│   │   ├── 1.1.5 — sample image
│   │   └── 1.1.6 — headless test
│   │
│   ├── Lesson 1.2 — Read and write images
│   │   ├── 1.2.1 — imread
│   │   ├── 1.2.2 — imwrite
│   │   ├── 1.2.3 — path checks
│   │   ├── 1.2.4 — read flags
│   │   ├── 1.2.5 — output encoding
│   │   └── 1.2.6 — verify saved image
│   │
│   ├── Lesson 1.3 — Image arrays
│   │   ├── 1.3.1 — Height width channels
│   │   ├── 1.3.2 — NumPy dtype
│   │   ├── 1.3.3 — pixel indexing
│   │   ├── 1.3.4 — region slicing
│   │   ├── 1.3.5 — memory layout
│   │   └── 1.3.6 — inspect pixels
│   │
│   ├── Lesson 1.4 — Color spaces
│   │   ├── 1.4.1 — BGR order
│   │   ├── 1.4.2 — RGB conversion
│   │   ├── 1.4.3 — grayscale
│   │   ├── 1.4.4 — HSV conversion
│   │   ├── 1.4.5 — channel split
│   │   └── 1.4.6 — compare color samples
│   │
│   └── Lesson 1.5 — Image display
│       ├── 1.5.1 — imshow support
│       ├── 1.5.2 — waitKey
│       ├── 1.5.3 — destroy windows
│       ├── 1.5.4 — notebook display alternative
│       ├── 1.5.5 — resize preview
│       └── 1.5.6 — headless fallback
│
├── 02. Geometry and pixel operations
│   │
│   ├── Lesson 2.1 — Resize and crop
│   │   ├── 2.1.1 — resize
│   │   ├── 2.1.2 — interpolation choices
│   │   ├── 2.1.3 — aspect ratio
│   │   ├── 2.1.4 — ROI slicing
│   │   ├── 2.1.5 — output dimensions
│   │   └── 2.1.6 — compare quality
│   │
│   ├── Lesson 2.2 — Image transformations
│   │   ├── 2.2.1 — Translation matrix
│   │   ├── 2.2.2 — rotation matrix
│   │   ├── 2.2.3 — warpAffine
│   │   ├── 2.2.4 — border modes
│   │   ├── 2.2.5 — transformed bounds
│   │   └── 2.2.6 — verify landmarks
│   │
│   ├── Lesson 2.3 — Perspective correction
│   │   ├── 2.3.1 — getPerspectiveTransform
│   │   ├── 2.3.2 — four correspondences
│   │   ├── 2.3.3 — warpPerspective
│   │   ├── 2.3.4 — ordering points
│   │   ├── 2.3.5 — output canvas
│   │   └── 2.3.6 — rectify document
│   │
│   ├── Lesson 2.4 — Pixel arithmetic
│   │   ├── 2.4.1 — add and subtract
│   │   ├── 2.4.2 — saturation
│   │   ├── 2.4.3 — multiply
│   │   ├── 2.4.4 — blending
│   │   ├── 2.4.5 — mask application
│   │   └── 2.4.6 — inspect pixel values
│   │
│   └── Lesson 2.5 — Drawing and annotation
│       ├── 2.5.1 — Line and rectangle
│       ├── 2.5.2 — circles
│       ├── 2.5.3 — polygons
│       ├── 2.5.4 — putText
│       ├── 2.5.5 — coordinate bounds
│       └── 2.5.6 — label detections
│   ────────────────────────────────────────
```

[Full OpenCV syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/OpenCV.md)
