# Coordinate Renderer

A coordinate renderer used for pixel visualization, with the future goal of representing individual pixels as drones in a drone light show.

## Files

- `render2d.html` — Basic rendering demo.
- `index.html` — Extended renderer with image, coordinate, and combined display options.

## CSV to 3D Rendering Pipeline

Pixel coordinates (x, y) in image space are normalized to the range of -1 to 1 expected by the renderer.

```javascript
vertex.x = (x / width) * 2 - 1;
vertex.y = -((y / height) * 2 - 1); // Flip the Y-axis
vertex.z = 0;                      // Flat plane
```

The coordinates are processed through the original rendering pipeline:

```
rotate_xz → translate_z → project → screen
```

The flat point cloud rotates along the XZ plane, creating a natural 3D perspective.

## Features

- **CSV Input** — Paste CSV data containing `file`, `width`, `height`, `x`, `y`, and `class` columns and press **LOAD**.
- **Demo Mode** — Press **DEMO** to test with sample data.
- **Image Tabs** — Switch between different source images.
- **Display Modes** — Display images, coordinates, or both.
- **Class Legend** — Toggle individual classes, each represented by a distinct color.
- **Rendering Controls**
  - Rotation toggle
  - Rotation speed
  - Depth (Z-axis distance)
  - Point size
  - Optional class connection lines

## Usage

1. Open `index.html` in a web browser.
2. Load CSV data or select the demo.
3. Select an image and display mode.
4. Adjust rendering controls as needed.

## Future Development

- Represent individual points as drones.
- Translate normalized coordinates into physical drone positions.
- Implement drone separation and collision constraints.
- Integrate with drone swarm simulation.
