# The Watcher – Night Shift

**[Play Live Demo →](https://ytape233.github.io/The-watcher-Night-Shift/)**

A real-time browser-based 3D survival horror rendering engine built with **Three.js** and custom **GLSL shaders** for COMP SCI 559 (Computer Graphics) at UW–Madison. Supports both desktop (Pointer Lock + keyboard/mouse) and mobile (responsive touch HUD).

![The Watcher - Night Shift](assets/preview.png)

## Graphics & Performance Engineering
- **Custom Volumetric GLSL Particle Shaders (`particleShader.js`):** Renders up to **800,000** additive-blended atmospheric dust particles using a custom vertex shader (perspective depth-scaled point sizes) and fragment shader that performs per-fragment **dot-product cone culling** (`dot(toParticle, correctedDir)` + `smoothstep`) to illuminate particles exclusively inside the dynamic flashlight cone.
- **Full PBR Material & Lighting Pipeline (`main.js`):** Configures 1K physically-based texture maps (`diffuse`, `normal`, `roughness`, `ambient occlusion`, `displacement`, and `metalness`) across architectural surfaces and security doors, paired with `MeshPhysicalMaterial` refractive window glass (`transmission: 1.0`, `ior: 1.5`), `PCFSoftShadowMap`, exponential fog, and flickering `SpotLight` illumination.
- **Performance Mode & Explicit GPU Memory Management (`main.js`, `enemy.js`):** Includes a live toggleable Performance / Safe Mode (`P` key or mobile `FPS` button) that downscales the WebGL framebuffer to **1/4× resolution**, disables shadow-map passes, and reallocates the particle buffer from **800,000 down to 5,000** while explicitly calling `geometry.dispose()` and `material.dispose()` to avoid GPU memory leaks.
- **5-State Enemy AI & Interaction Mechanics (`enemy.js`, `flashlight.js`):** Implements a finite state machine (`wander`, `approach`, `stalk`, `attack`, `retreat`) with billboarding, darkness-triggered teleportation, dot-product flashlight irradiation checks (`dot > 0.9` for 2.0s banishment), physical door-jamming damage with camera shake, and a procedural 3D camera-mounted flashlight with a 6-bar battery drain/cooldown/recharge state machine.

## Controls
| Action | Desktop | Mobile |
| :--- | :--- | :--- |
| Look Around | Mouse (Pointer Lock) | Touch & Drag |
| Toggle Left / Right Door | `Q` / `E` | `DOOR L` / `DOOR R` |
| Flashlight | Left Click | `LIGHT` |
| Performance Mode (800k ↔ 5k particles) | `P` | `FPS` |

## Project Structure
- `main.js` — Scene graph, 1K PBR texture & OBJ/MTL loaders, lighting, door physics, input handling, and Performance Mode toggle
- `particleShader.js` — Custom GLSL vertex/fragment shaders for flashlight-culled volumetric dust and procedural radial particle textures
- `enemy.js` — 5-state enemy FSM, flashlight exposure detection, door collision callbacks, and dynamic particle-buffer reallocation
- `flashlight.js` — Procedural 3D flashlight geometry, LED battery indicator, and drain/depletion/passive-recharge state machine
- `index.html` — CCTV/CRT overlay (scanlines, vignette, flicker), responsive mobile touch HUD, and ES import map
- `assets/` — 3D models (`.obj`/`.mtl`) and 1K PBR texture sets

## Running Locally
Because the engine uses ES modules and loads local 3D models/textures, serve the directory with a local static HTTP server:
```bash
python3 -m http.server 8000
