# Xbot in 3D — browser viewer

An interactive WebGL viewer for a rigged character: orbit, zoom, pan, switch between seven
animations, toggle the floor and auto-rotation.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Page, styles and the viewer script (ES modules, import map) |
| `Xbot.glb` | The rigged model (glTF 2.0 binary, 2.9 MB) |

No build step and no package manager: `three.js` is loaded from the jsDelivr CDN through an
import map, and the model is fetched at runtime.

## What is in the model

- Generator: `Khronos glTF Blender I/O v1.1.46`
- 70 nodes, 2 meshes, 2 materials, 1 skinned skeleton, 49,112 triangles
- 7 animation clips: `idle`, `walk`, `run`, `agree`, `headShake`, `sad_pose`, `sneak_pose`

The character is the **X Bot** rig exported from Mixamo (Adobe), used here as a rendering demo.

## Behaviour

- Loads with a progress bar; shows a plain-language message if WebGL or the CDN is unavailable.
- `prefers-reduced-motion: reduce` starts with auto-rotation off and the animation paused.
- No horizontal scrolling at 320 / 768 / 1440 px; controls are at least 44 px tall for touch.
- Works with JavaScript disabled via a `<noscript>` explanation.

## Run it locally

The page must be served over `http://` (ES modules and `fetch` are blocked on `file://`):

```bash
npx serve .
```

Self-initiated and AI-assisted portfolio piece.
