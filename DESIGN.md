# 3D Shape Drawing Helper — Design

## Goal
Given a point in 3D space (x, y, z), output a 2D point (u, v) on paper.

## Coordinate conventions

### 3D world (input)
- Origin (0, 0, 0).
- Right-handed coordinate system.
- Y is up.
- X points right.
- Z points toward the viewer.

### 2D paper (output)
- Origin (0, 0).
- u increases to the right.
- v increases upward.

## Projection: Isometric
The three world axes project onto paper at these angles:
- X axis → 30° below horizontal, to the right
- Z axis → 30° below horizontal, to the left
- Y axis → straight up