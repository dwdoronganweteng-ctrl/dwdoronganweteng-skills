---
name: threejs
description: Build 3D scenes, animations and interactive graphics for the web with Three.js — scenes, cameras, renderers, geometry, materials, lights, loaders, animation loops and post-processing, via ES modules and import maps. Use when the user wants a 3D scene, product viewer, WebGL animation or interactive 3D page, or wants Three.js code written, debugged or rendered into a video.
---

# Three.js

- Three.js is the standard JavaScript 3D library for the web: a scene graph rendered with WebGL (and increasingly WebGPU), used for product viewers, games, data visualisation and the 3D scenes in code-generated videos. The local clone is at `~/workspace/motion-stack/repos/mrdoob_three.js` (version 0.187.0) — read `manual/` and `examples/` there before guessing at an API, and note the repo ships an `llms.txt` written for AI tools.
- Pair this skill with the GSAP skills for timeline-driven camera and object animation, and with the `awesome-opus55-videos` prompt library when the user wants a proven starting prompt for a 3D piece.

## Set up a scene

- Use ES modules with an import map; the old UMD `three.min.js` global build is gone in modern releases.

```html
<script type="importmap">
{ "imports": {
  "three": "https://unpkg.com/three@0.187.0/build/three.module.js",
  "three/addons/": "https://unpkg.com/three@0.187.0/examples/jsm/"
} }
</script>
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
</script>
```

- The irreducible core is always the same five pieces: a `Scene`, a `PerspectiveCamera` (fov, aspect, near, far), a `WebGLRenderer` with `setSize` and `setPixelRatio(Math.min(devicePixelRatio, 2))`, objects added to the scene, and a render loop on `renderer.setAnimationLoop(fn)` — never a hand-rolled `requestAnimationFrame` chain.
- For a pinned local setup instead of a CDN, install the npm package (`npm install three`) and import from `three` and `three/addons/`; the local clone's `build/three.module.js` and `examples/jsm/` are the same files.

## Build the picture

- Geometry and material make a `Mesh`: `new THREE.Mesh(new THREE.BoxGeometry(1,1,1), new THREE.MeshStandardMaterial({ color: 0xff0000 }))`. Prefer the built-in geometries (Box, Sphere, Plane, Cylinder, Torus, Text via addons) and BufferGeometry for custom shapes.
- `MeshStandardMaterial` (or `MeshPhysicalMaterial` for clearcoat, transmission and sheen) is the default choice because it reacts to lights; `MeshBasicMaterial` ignores light and is only for flat, UI-like or deliberately unlit looks.
- Lights: an `AmbientLight` or `HemisphereLight` for base fill, a `DirectionalLight` for sun-style shadows, `PointLight` and `SpotLight` for local drama. Shadows are off until you set `renderer.shadowMap.enabled = true`, `light.castShadow = true`, and `castShadow`/`receiveShadow` on the meshes — a missing one of the four is the usual "no shadows" bug.
- Colour management is automatic in modern Three.js: renderer output is sRGB by default. Set texture colours correctly instead — colour maps need `texture.colorSpace = THREE.SRGBColorSpace`, while data maps (normal, roughness) must stay linear.
- Environments make standard materials look real: use `RoomEnvironment` from the addons with `PMREMGenerator` for a free studio look (`scene.environment = pmrem.fromScene(new RoomEnvironment()).texture`) before reaching for HDR files.

## Load real assets

- Load models with `GLTFLoader` from `three/addons/loaders/GLTFLoader.js` (glTF/GLB is the web standard; add `DRACOLoader` for compressed assets), textures with `TextureLoader`, and HDR environments with `RGBELoader`.
- Loader callbacks are asynchronous: build the scene so it renders before assets land, and handle the error callback — a 404 model that fails silently is the most common blank-canvas cause after module errors.

## Animate and control

- Animate by changing properties inside the loop using a `THREE.Clock` delta and elapsed time, so motion is frame-rate independent. For choreographed sequences, drive values from a GSAP timeline (load the GSAP skills) or from Remotion/HyperFrames time when the scene is being recorded frame by frame.
- `OrbitControls` is the standard camera control for viewers; disable it (`controls.enabled = false`) or skip it entirely for fixed cinematic shots, and call `controls.update()` each frame when damping is on.
- Post-processing lives in the addons: `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`. With a composer, the final pass must be `OutputPass` or colours come out washed or dark.

## Render a video from a scene

- For deterministic output, step time manually instead of using a live clock: set object states from an explicit `t`, render, and capture each frame (canvas `toBlob` per frame, or the WebCodecs/capture tooling in the HyperFrames and Remotion pipelines), then encode with the `ffmpeg` skill. Live-loop recordings drift; stepped renders do not.
- Fix the canvas size and pixel ratio for renders; a scene that resizes with the window will change framing between frames.

## Common traps

- Black screen checklist, in order: module/import-map error in the console, camera inside or behind the geometry (near/far and position), no light with a standard material, renderer canvas zero-sized, asset still loading.
- Z-fighting on overlapping faces: offset one surface slightly or use `polygonOffset`; do not just move the camera.
- Performance: reuse geometries and materials, keep draw calls low (merge static geometry), cap pixel ratio at 2, and dispose what you remove (`geometry.dispose()`, `material.dispose()`).
- Version drift: examples copied from old posts often use removed APIs (`Geometry`, `outputEncoding`, UMD builds). Match code to the installed version's manual, not to a blog post.

## Verify the result

- Open the page and look at it: a scene that "runs" can still be an empty canvas. Check the console for module and loader errors, confirm the intended camera framing, and screenshot at least one mid-animation moment.
- For recorded output, probe the encoded file with the `ffmpeg` skill and compare duration, resolution and frame rate with the plan.

## Websites

- [Three.js manual](https://threejs.org/manual/) for the guided, example-first documentation.
- [Three.js examples](https://threejs.org/examples/) for runnable demos of nearly every feature, mirrored in the local clone under `examples/`.
- [Three.js on GitHub](https://github.com/mrdoob/three.js) for the source repository, also cloned locally under the motion stack.
