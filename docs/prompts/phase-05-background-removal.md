# Phase 05 - Background Removal

## Goal

Extract the child's drawing from the image background.

This phase should ONLY implement:
- foreground extraction
- transparent background generation
- preview result

DO NOT implement:
- animation
- SpriteKit
- saving
- gallery

---

# Requirements

Use:
- Vision Framework
- VNGenerateForegroundInstanceMaskRequest

---

# Processing Pipeline

1. Receive image
2. Normalize orientation
3. Detect foreground
4. Remove background
5. Generate transparent image
6. Show preview

---

# UX Goals

Processing should feel:
- fast
- magical
- reliable

---

# Technical Requirements

- Async processing
- Background threads
- No UI blocking

---

# Error Handling

Gracefully handle:
- failed detection
- blurry photos
- unsupported images

---

# Deliverables

Generate:
- ImageProcessingService
- BackgroundRemovalView
- Processing states
- Result preview