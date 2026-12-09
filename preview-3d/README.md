# preview-3d — 云雾茶舍 3D 背景预览

Standalone preview of two candidate background effects for the Yunwu Tea House
homepage. The live homepage (`/index.html`) is **not** modified by anything in
this directory.

- **茶汤水波 (tea-soup ripples)** — fullscreen GLSL shader plane.
- **雾气 (mist particles)** — `THREE.Points` with a soft procedural sprite.

## Provenance / license

- All code in `index.html` was written from scratch for this repository and is
  released under the MIT license.
- Techniques follow the structure of two official three.js examples (MIT):
  [`webgl_shader2`](https://github.com/mrdoob/three.js/tree/r170/examples)
  (animated ShaderMaterial plane) and
  [`webgl_points_billboards`](https://github.com/mrdoob/three.js/tree/r170/examples)
  (billboard point sprites). No example code or third-party artwork is copied.
- three.js r170 is bundled at `vendor/three.module.min.js` (MIT, authors
  2010–2024 three.js authors; see `vendor/three.LICENSE`). Pinned version, no
  CDN dependency, no external scripts.

## Compatibility notes

- WebGL1/WebGL2 via three.js `WebGLRenderer`. **No WebGPU required**, so it runs
  on iPhone Safari (WebGPU is only partially available there).
- If WebGL context creation fails, the page falls back to a static CSS
  gradient and hides the effect switcher.
- `devicePixelRatio` capped at 2, particle count reduced on small screens,
  rendering pauses when the tab is hidden, and `prefers-reduced-motion`
  freezes the animation.
- No accounts, no network calls, no cost.
