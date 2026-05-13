# DrawAlive - Architecture

## Overview

DrawAlive is an iOS/iPadOS application for children.

The user can:
- draw directly in the app OR
- take a photo of a real drawing

The application detects the drawing, isolates it from the background,
and transforms it into a small animated creature.

The app must feel:
- magical
- calm
- playful
- extremely responsive

This is NOT a social media app.
This is NOT an AI-heavy app.
This is a local-first creative app.

---

# Platforms

- iPhone
- iPad

macOS support is NOT required initially.

---

# Tech Stack

- Swift
- SwiftUI
- SpriteKit
- Vision Framework
- CoreImage
- AVFoundation

---

# Architecture

Use:

- MVVM
- Feature-based folders
- Protocol-oriented design
- Dependency injection without heavy frameworks

Avoid:
- Massive ViewModels
- Singleton abuse
- Overengineering

---

# Folder Structure

/Features
/Home
/Camera
/Drawing
/Animation
/Gallery

/Core
/DesignSystem
/Extensions
/Utilities
/Services

/Domain
/Models
/UseCases
/Protocols

/Data
/Repositories
/Storage

---

# Principles

1. UI must remain reactive.
2. Heavy image processing must happen off the main thread.
3. Animations must maintain 60fps whenever possible.
4. The app should work offline.
5. Privacy-first approach.
6. Avoid unnecessary third-party dependencies.

---

# State Management

Prefer:
- @StateObject
- @Observable
- @Environment

Avoid Redux-like complexity.

---

# Performance Goals

- App launch under 2 seconds
- Animation start under 1 second after photo capture
- Minimal battery consumption

---

# Future Possibilities

- AI-assisted animation
- Shared family albums
- Story mode
- Voice interaction