# Heightmap Sculptor

Paint a heightmap, watch the terrain rise in 3D, set the water level, and export it for your game engine or 3D tool.

**Live:** https://sabertoothlyon.github.io/heightmap-sculptor/

## What it does

- **Paint** on the 2D heightmap with Raise / Lower / Smooth / Flatten brushes (adjustable size and strength, undo with the button or Ctrl/⌘+Z). Flatten levels to the height where your stroke starts.
- **Procedural presets** — Island, Valley (with a meandering river channel), and Mountains — from seeded value-noise fBm / ridged noise. 🎲 New seed rerolls the current preset.
- **Import** any image as a heightmap (luminance → height), so you can bring in a heightmap from elsewhere or sculpt from a photo.
- **Live 3D preview** (Three.js) with orbit / pinch / wheel zoom, a height-and-slope color ramp (sand → grass → forest → rock → snow, steep faces go rocky), a water-level slider with a translucent water plane, and a relief (vertical exaggeration) slider.
- **Resolution** 128×128 or 256×256, resampled in place when you switch.
- **Export heightmap PNG** — true **16-bit grayscale** (65,536 height levels) written by a small built-in PNG encoder, ready for Unity / Unreal / Godot / Blender displacement. Falls back to 8-bit only on browsers without `CompressionStream`.
- **Export OBJ mesh** — vertices, UVs (so the heightmap PNG lines up as a texture), and triangle faces at the current relief.

## Notes

- Single `index.html`, no build step. Three.js 0.160.0 loads from CDN (jsDelivr, with unpkg fallback); if both are unreachable the 3D pane says so and painting, presets, import, and export keep working.
- Compact two-row bottom HUD; portrait phones stack the 3D view over the paint map.
- Heights are stored 0–1; the OBJ spans 10×10 units with height = height × relief × 10.

Part of [Andy Lyon's portfolio](https://sabertoothlyon.github.io/portfolio/).
