# Three.js GLTF Viewer

A small learning experiment with **React, Vite and Three.js**: loading an animated GLTF model into a WebGL scene and exploring it with orbit controls.

![Three.js](https://img.shields.io/badge/Three.js-WebGL-black) ![React](https://img.shields.io/badge/React-18-61dafb) ![Vite](https://img.shields.io/badge/Vite-6-646cff)

## What it does

- Loads `public/models/LittlestTokyo.glb` with `GLTFLoader` (Draco-compressed geometry supported via `DRACOLoader`)
- Plays the model's built-in animation with `THREE.AnimationMixer`
- Lights the scene with a `RoomEnvironment` PMREM environment map — no manual light rig
- Orbit controls with damping (drag to rotate, scroll to zoom; pan disabled)
- FPS stats overlay and resize handling

## Run it

Requires Node.js 18+.

```bash
npm install
npm run dev      # local dev server
npm run build    # production build to dist/
npm run preview  # preview the production build
```

## Project structure

```
src/
  App.jsx             Renders the scene component
  ThreeAnimation.jsx  Three.js scene: renderer, camera, GLTF load, animation loop
public/models/        GLTF sample models
```

## Notes

This started as a hands-on experiment while exploring 3D on the web — the same curiosity that later fed into the interactive demos at [NanbanInfo](https://business.nanbaninfo.in/). Sample models are the standard Three.js examples (`LittlestTokyo`, `RobotExpressive`).

## Author

**Gokul Rathinam** — Senior Software Developer, Chennai
[LinkedIn](https://www.linkedin.com/in/gokul-rathinam/) · [NanbanInfo](https://business.nanbaninfo.in/)
