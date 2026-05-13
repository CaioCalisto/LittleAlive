# Phase 04 - Camera Import

## Goal

Allow the user to:
- take a photo
- import from gallery
- preview the drawing image

DO NOT implement:
- image processing
- background removal
- animation

---

# Requirements

Implement:

1. Camera capture
2. Photo library picker
3. Image preview screen
4. Retake flow
5. Continue flow

---

# UX Goals

The experience must feel:
- simple
- fast
- safe for parents

---

# Technical Requirements

- PhotosPicker
- AVFoundation if needed
- Proper permission handling
- Async image loading

---

# Error Handling

Handle:
- denied permissions
- failed capture
- unsupported images

---

# Deliverables

Generate:
- CameraView
- ImagePreviewView
- Import flow navigation
- Permission handling