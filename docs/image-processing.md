# Image Processing

## Goal

Detect a child's drawing from:
- paper
- table
- wall
- notebook

And isolate the drawing cleanly.

---

# Requirements

The app should:
- remove background
- preserve drawing colors
- preserve texture
- support crayons/pencils/markers

---

# Recommended Technologies

- Vision Framework
- CoreImage
- VNGenerateForegroundInstanceMaskRequest

---

# Processing Pipeline

1. Capture image
2. Normalize orientation
3. Detect foreground
4. Remove background
5. Generate transparent PNG
6. Send asset to animation engine

---

# Performance

Processing should happen asynchronously.

Avoid blocking:
- gestures
- navigation
- UI rendering

---

# Constraints

Do NOT require perfect drawings.

The app must work with:
- messy drawings
- children's scribbles
- imperfect lighting

---

# Future Improvements

- multi-character detection
- automatic eye placement
- shape recognition
- emotion detection