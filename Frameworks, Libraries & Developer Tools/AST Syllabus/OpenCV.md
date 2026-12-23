# OpenCV — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Computer Vision
- **Sections:** 9
- **Lessons:** 45
- **Sublessons:** 270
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
| 03. Filtering and thresholds | 5 |
| 04. Contours and object geometry | 5 |
| 05. Features and matching | 5 |
| 06. Camera and video | 5 |
| 07. Calibration and 3D | 5 |
| 08. DNN inference | 5 |
| 09. Applied projects | 5 |
| **Total** | **45** |

## Complete syllabus tree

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
│
├── 03. Filtering and thresholds
│   │
│   ├── Lesson 3.1 — Smoothing
│   │   ├── 3.1.1 — Blur
│   │   ├── 3.1.2 — GaussianBlur
│   │   ├── 3.1.3 — medianBlur
│   │   ├── 3.1.4 — kernel size
│   │   ├── 3.1.5 — noise type
│   │   └── 3.1.6 — compare before after
│   │
│   ├── Lesson 3.2 — Edge-preserving filtering
│   │   ├── 3.2.1 — Bilateral filter
│   │   ├── 3.2.2 — intensity difference
│   │   ├── 3.2.3 — spatial distance
│   │   ├── 3.2.4 — parameter tuning
│   │   ├── 3.2.5 — edge check
│   │   └── 3.2.6 — latency
│   │
│   ├── Lesson 3.3 — Thresholding
│   │   ├── 3.3.1 — Binary threshold
│   │   ├── 3.3.2 — inverse threshold
│   │   ├── 3.3.3 — Otsu method
│   │   ├── 3.3.4 — adaptive threshold
│   │   ├── 3.3.5 — grayscale input
│   │   └── 3.3.6 — compare masks
│   │
│   ├── Lesson 3.4 — Morphology
│   │   ├── 3.4.1 — Structuring element
│   │   ├── 3.4.2 — erode
│   │   ├── 3.4.3 — dilate
│   │   ├── 3.4.4 — opening and closing
│   │   ├── 3.4.5 — iterations
│   │   └── 3.4.6 — clean binary mask
│   │
│   └── Lesson 3.5 — Gradient and edge detection
│       ├── 3.5.1 — Sobel
│       ├── 3.5.2 — Laplacian
│       ├── 3.5.3 — Canny
│       ├── 3.5.4 — lower upper thresholds
│       ├── 3.5.5 — noise smoothing
│       └── 3.5.6 — edge map
│
├── 04. Contours and object geometry
│   │
│   ├── Lesson 4.1 — Contour extraction
│   │   ├── 4.1.1 — findContours
│   │   ├── 4.1.2 — binary input
│   │   ├── 4.1.3 — retrieval modes
│   │   ├── 4.1.4 — approximation modes
│   │   ├── 4.1.5 — contour hierarchy
│   │   └── 4.1.6 — draw contours
│   │
│   ├── Lesson 4.2 — Contour measurements
│   │   ├── 4.2.1 — Contour area
│   │   ├── 4.2.2 — arc length
│   │   ├── 4.2.3 — moments
│   │   ├── 4.2.4 — centroid
│   │   ├── 4.2.5 — boundingRect
│   │   └── 4.2.6 — inspect shape statistics
│   │
│   ├── Lesson 4.3 — Shape approximation
│   │   ├── 4.3.1 — approxPolyDP
│   │   ├── 4.3.2 — epsilon
│   │   ├── 4.3.3 — convex hull
│   │   ├── 4.3.4 — rotated rectangle
│   │   ├── 4.3.5 — enclosing circle
│   │   └── 4.3.6 — shape comparison
│   │
│   ├── Lesson 4.4 — Connected components
│   │   ├── 4.4.1 — connectedComponentsWithStats
│   │   ├── 4.4.2 — connectivity
│   │   ├── 4.4.3 — label map
│   │   ├── 4.4.4 — bounding stats
│   │   ├── 4.4.5 — filter small components
│   │   └── 4.4.6 — count objects
│   │
│   └── Lesson 4.5 — Color object detection
│       ├── 4.5.1 — HSV range
│       ├── 4.5.2 — inRange
│       ├── 4.5.3 — mask cleanup
│       ├── 4.5.4 — contour selection
│       ├── 4.5.5 — centroid
│       └── 4.5.6 — test lighting variations
│   ────────────────────────────────────────
│
├── 05. Features and matching
│   │
│   ├── Lesson 5.1 — Corner detection
│   │   ├── 5.1.1 — Harris corners
│   │   ├── 5.1.2 — goodFeaturesToTrack
│   │   ├── 5.1.3 — corner parameters
│   │   ├── 5.1.4 — response map
│   │   ├── 5.1.5 — nonmaximum filtering
│   │   └── 5.1.6 — draw points
│   │
│   ├── Lesson 5.2 — ORB features
│   │   ├── 5.2.1 — ORB detector
│   │   ├── 5.2.2 — keypoints
│   │   ├── 5.2.3 — descriptors
│   │   ├── 5.2.4 — parameter choices
│   │   ├── 5.2.5 — descriptor shape
│   │   └── 5.2.6 — render features
│   │
│   ├── Lesson 5.3 — Feature matching
│   │   ├── 5.3.1 — BFMatcher
│   │   ├── 5.3.2 — Hamming distance
│   │   ├── 5.3.3 — knnMatch
│   │   ├── 5.3.4 — ratio test
│   │   ├── 5.3.5 — cross-check
│   │   └── 5.3.6 — draw correspondences
│   │
│   ├── Lesson 5.4 — Homography
│   │   ├── 5.4.1 — Matched points
│   │   ├── 5.4.2 — findHomography
│   │   ├── 5.4.3 — RANSAC
│   │   ├── 5.4.4 — inlier mask
│   │   ├── 5.4.5 — projected corners
│   │   └── 5.4.6 — verify alignment
│   │
│   └── Lesson 5.5 — Template matching
│       ├── 5.5.1 — matchTemplate
│       ├── 5.5.2 — scoring modes
│       ├── 5.5.3 — minMaxLoc
│       ├── 5.5.4 — search ROI
│       ├── 5.5.5 — scale limitation
│       └── 5.5.6 — inspect false match
│
├── 06. Camera and video
│   │
│   ├── Lesson 6.1 — Video capture
│   │   ├── 6.1.1 — VideoCapture
│   │   ├── 6.1.2 — file versus camera
│   │   ├── 6.1.3 — read frames
│   │   ├── 6.1.4 — frame rate
│   │   ├── 6.1.5 — resolution
│   │   └── 6.1.6 — release resources
│   │
│   ├── Lesson 6.2 — Video writing
│   │   ├── 6.2.1 — VideoWriter
│   │   ├── 6.2.2 — codec selection
│   │   ├── 6.2.3 — frame dimensions
│   │   ├── 6.2.4 — FPS
│   │   ├── 6.2.5 — output frame order
│   │   └── 6.2.6 — verify playback
│   │
│   ├── Lesson 6.3 — Motion detection
│   │   ├── 6.3.1 — Frame differencing
│   │   ├── 6.3.2 — background subtraction
│   │   ├── 6.3.3 — threshold
│   │   ├── 6.3.4 — morphology
│   │   ├── 6.3.5 — contour boxes
│   │   └── 6.3.6 — false alarms
│   │
│   ├── Lesson 6.4 — Optical flow
│   │   ├── 6.4.1 — Sparse Lucas-Kanade
│   │   ├── 6.4.2 — feature tracking
│   │   ├── 6.4.3 — status mask
│   │   ├── 6.4.4 — dense Farneback flow
│   │   ├── 6.4.5 — visualize vectors
│   │   └── 6.4.6 — motion limitations
│   │
│   └── Lesson 6.5 — Object tracking
│       ├── 6.5.1 — Supported tracker APIs
│       ├── 6.5.2 — initialization ROI
│       ├── 6.5.3 — update box
│       ├── 6.5.4 — lost track
│       ├── 6.5.5 — compatibility check
│       └── 6.5.6 — evaluate sequence
│   ────────────────────────────────────────
│
├── 07. Calibration and 3D
│   │
│   ├── Lesson 7.1 — Camera calibration
│   │   ├── 7.1.1 — Chessboard corners
│   │   ├── 7.1.2 — object coordinates
│   │   ├── 7.1.3 — image coordinates
│   │   ├── 7.1.4 — calibration matrix
│   │   ├── 7.1.5 — distortion coefficients
│   │   └── 7.1.6 — reprojection error
│   │
│   ├── Lesson 7.2 — Image undistortion
│   │   ├── 7.2.1 — Calibration result
│   │   ├── 7.2.2 — undistort
│   │   ├── 7.2.3 — optimal camera matrix
│   │   ├── 7.2.4 — ROI
│   │   ├── 7.2.5 — compare straight edges
│   │   └── 7.2.6 — preserve dimensions
│   │
│   ├── Lesson 7.3 — Pose estimation
│   │   ├── 7.3.1 — 2D-3D correspondences
│   │   ├── 7.3.2 — solvePnP
│   │   ├── 7.3.3 — rotation vector
│   │   ├── 7.3.4 — translation vector
│   │   ├── 7.3.5 — projectPoints
│   │   └── 7.3.6 — verify reprojection
│   │
│   ├── Lesson 7.4 — Stereo vision
│   │   ├── 7.4.1 — Rectified image pair
│   │   ├── 7.4.2 — disparity
│   │   ├── 7.4.3 — StereoBM or SGBM
│   │   ├── 7.4.4 — depth scale
│   │   ├── 7.4.5 — invalid disparity
│   │   └── 7.4.6 — visualize disparity
│   │
│   └── Lesson 7.5 — Image stitching
│       ├── 7.5.1 — Feature correspondences
│       ├── 7.5.2 — homography
│       ├── 7.5.3 — canvas warping
│       ├── 7.5.4 — seam and overlap
│       ├── 7.5.5 — Stitcher API
│       └── 7.5.6 — inspect panorama
│
├── 08. DNN inference
│   │
│   ├── Lesson 8.1 — DNN model loading
│   │   ├── 8.1.1 — Supported model formats
│   │   ├── 8.1.2 — readNet
│   │   ├── 8.1.3 — backend target
│   │   ├── 8.1.4 — model input description
│   │   ├── 8.1.5 — load errors
│   │   └── 8.1.6 — inspect layers
│   │
│   ├── Lesson 8.2 — Image preprocessing for DNN
│   │   ├── 8.2.1 — blobFromImage
│   │   ├── 8.2.2 — resize policy
│   │   ├── 8.2.3 — mean subtraction
│   │   ├── 8.2.4 — scale factor
│   │   ├── 8.2.5 — channel swap
│   │   └── 8.2.6 — verify tensor shape
│   │
│   ├── Lesson 8.3 — Image classification
│   │   ├── 8.3.1 — Network forward
│   │   ├── 8.3.2 — output scores
│   │   ├── 8.3.3 — labels
│   │   ├── 8.3.4 — top-k
│   │   ├── 8.3.5 — normalization assumptions
│   │   └── 8.3.6 — sample prediction
│   │
│   ├── Lesson 8.4 — Object detection
│   │   ├── 8.4.1 — Detection model output
│   │   ├── 8.4.2 — bounding box decode
│   │   ├── 8.4.3 — confidence
│   │   ├── 8.4.4 — NMS
│   │   ├── 8.4.5 — class IDs
│   │   └── 8.4.6 — overlay results
│   │
│   └── Lesson 8.5 — Segmentation inference
│       ├── 8.5.1 — Output tensor shape
│       ├── 8.5.2 — class mask
│       ├── 8.5.3 — resize mask
│       ├── 8.5.4 — color palette
│       ├── 8.5.5 — blending
│       └── 8.5.6 — inspect boundaries
│   ────────────────────────────────────────
│
└── 09. Applied projects
    │
    ├── Lesson 9.1 — Document scanner
    │   ├── 9.1.1 — Detect edges
    │   ├── 9.1.2 — largest quadrilateral
    │   ├── 9.1.3 — order corners
    │   ├── 9.1.4 — perspective transform
    │   ├── 9.1.5 — threshold
    │   └── 9.1.6 — compare output
    │
    ├── Lesson 9.2 — Quality inspection
    │   ├── 9.2.1 — Lighting normalization
    │   ├── 9.2.2 — reference geometry
    │   ├── 9.2.3 — defect mask
    │   ├── 9.2.4 — connected components
    │   ├── 9.2.5 — measurement
    │   └── 9.2.6 — false positive check
    │
    ├── Lesson 9.3 — Traffic video analysis
    │   ├── 9.3.1 — Frame capture
    │   ├── 9.3.2 — supported detector
    │   ├── 9.3.3 — object tracking
    │   ├── 9.3.4 — anonymous counts
    │   ├── 9.3.5 — aggregate statistics
    │   └── 9.3.6 — evaluate errors
    │
    ├── Lesson 9.4 — Real-time vision pipeline
    │   ├── 9.4.1 — Capture thread
    │   ├── 9.4.2 — processing queue
    │   ├── 9.4.3 — frame resizing
    │   ├── 9.4.4 — inference or filters
    │   ├── 9.4.5 — FPS timing
    │   └── 9.4.6 — cleanup
    │
    └── Lesson 9.5 — Deployment and testing
        ├── 9.5.1 — Dependency pinning
        ├── 9.5.2 — headless runtime
        ├── 9.5.3 — synthetic test images
        ├── 9.5.4 — reproducible metrics
        ├── 9.5.5 — input validation
        └── 9.5.6 — benchmark report
```
