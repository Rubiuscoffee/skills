---
name: threejs-performance-protocol
description: >
  Autonomous Three.js and WebGL/WebGPU performance optimization protocol with
  strict anti-cheating visual-parity guardrails, GPU/CPU floor proofs,
  renderer.info and frame-time telemetry, zero-allocation hot-loop discipline,
  and iterative multi-stage benchmarking. Use when asked to optimize Three.js
  scenes, cut draw calls or frame times, eliminate shader/mount stutter, fix
  WebGL memory leaks, or prove rendering performance limits. Do NOT trigger on
  simple syntax questions or basic scene scaffolding.
---

# Three.js & WebGL/WebGPU Performance Optimization Protocol (`threeop`)

Follow these rules strictly when optimizing, profiling, benchmarking, or refactoring Three.js / WebGL / WebGPU scenes.

## 1. Core Principles, Visual Integrity & Discipline

- **No Premature Satisficing (Prove the Floor)**:
  - Minimize draw calls, GPU state switches, shader programs, VRAM footprint, startup/TTFF latency, and per-frame CPU/GC overhead with zero visual regression and zero technical debt.
  - Do not stop after lazy ~1–3% parameter tweaks or add unrequested bloat.
  - **Prove the Floor**: Stop optimizing or declare a target unreachable only after proving the physical, GPU, or algorithmic lower bound with evidence (irreducible draw calls per distinct material/pass, visible silhouette triangle budget, fragment fillrate `viewport × DPR² × overdraw`, shadow-pass texels, CPU physics/matrix update floor, or asset decode floor). If measured metrics sit well above that floor, keep iterating.
- **Zero Silent Visual Degradation**:
  - Performance wins must preserve the scene's exact visual identity, lighting, shadows, materials, motion feel, and responsiveness.
  - Never silently lower `devicePixelRatio`, disable `antialias` or `shadowMap`, strip `clearcoat`/`envMap`/lights, shrink `shadow.mapSize` until visible aliasing appears, or coarsen silhouette geometry to fake speedups. Any visual tradeoff requires explicit user authorization.
- **Zero Unsafe Escapes & Strict Hygiene**:
  - Do not add `eslint-disable*`, `oxlint-disable*`, `@ts-ignore`, `@ts-expect-error`, `any`, or non-null assertions (`x!`). Never weaken `tsconfig.json`, linter configs, or framework build configs.
  - Keep functions focused (`<= 5` params; use an options object if more) and keep source modules `<= 300` executable SLoC (split scene orchestration, materials/IBL, geometry builders, shaders, physics, and interactions cleanly).
  - Never leave commented-out code, debug `console.log`, temporary benchmark harnesses, or untracked report files in the repository. No emojis in code, comments, or logs.

## 2. GPU, CPU & Memory Engineering Rules

- **Draw-Call Consolidation & Geometry Sharing**:
  - Share immutable `BufferGeometry` and `Material` instances across repeated objects; never recreate identical `TubeGeometry`/`SphereGeometry`/`TorusGeometry`/`BoxGeometry` inside a loop.
  - Merge static multi-part sub-meshes sharing a material (`mergeGeometries` or manual indexed buffer merge) whenever sub-parts move rigidly as one assembly.
  - Use `THREE.InstancedMesh` (or `THREE.BatchedMesh` for heterogeneous geometries sharing a material) for repeated dynamic meshes, updating instance matrices in place via a single pre-allocated scratch `Matrix4`/`Object3D`.
  - Use indexed `BufferGeometry` (`Uint16Array` when `< 65,535` vertices) and strip unused vertex attributes (`uv`, `normal`, `tangent`) on meshes that do not read them.
  - **Zero Coplanar Z-Fighting & Depth Precision**: When splitting multi-material meshes into instanced bodies plus front overlays/planes, remove the occluded coplanar face from the base geometry instead of relying on sub-millimeter Z offsets (`< 0.001`), set `shadowSide = THREE.DoubleSide` on open-front shadow casters if needed, and tighten `PerspectiveCamera` `near`/`far` bounds to the actual scene depth range to preserve 16-bit/24-bit mobile depth-buffer precision.
- **Zero Per-Frame Allocations & Hot-Loop Purity**:
  - Pre-allocate all `Vector2`, `Vector3`, `Quaternion`, `Matrix4`, `Euler`, `Color`, `Box3`, `Raycaster`, and reusable hit-target arrays outside `setAnimationLoop` and pointer handlers.
  - Never call `new THREE.*()`, `.clone()`, `.filter()`, `.map()`, `.flatMap()`, or allocate per-frame closures inside the animation loop or `pointermove` handlers.
  - Never perform DOM layout reads (`getBoundingClientRect()`, `clientWidth`, `getComputedStyle()`, `dataset`) inside the render loop or raw `pointermove`; cache viewport/rect/theme state via `ResizeObserver`, `MutationObserver`, or event callbacks.
- **Shaders, Materials & Program Cache**:
  - Always define a deterministic `customProgramCacheKey` on `onBeforeCompile` materials so identical custom shaders share one compiled `WebGLProgram`.
  - Match material tier to actual features used: avoid `MeshPhysicalMaterial` on surfaces where `clearcoat`, `transmission`, `sheen`, `iridescence`, and `anisotropy` are zero or visually imperceptible (use `MeshStandardMaterial` or `MeshLambertMaterial`/`MeshBasicMaterial` when visually identical). Never set `transparent: true` on opaque meshes.
  - Push continuous deformations (splines, waves, cloth, procedural reveals) to GPU shaders instead of rebuilding CPU `BufferGeometry` every frame, pairing with a matching `customDepthMaterial` whenever `castShadow` is enabled.
  - Enforce `edge0 < edge1` in every GLSL `smoothstep()` call, prefer branchless `mix`/`step` in fragment shaders, and bypass inactive transition work cleanly once complete.
- **Lighting, Shadows & IBL (`PMREMGenerator`)**:
  - Fit `DirectionalLight` shadow camera frustums tightly around actual shadow casters; enable `castShadow` / `receiveShadow` only on meshes that cast or receive visible shadows.
  - Prefer studio IBL (`PMREMGenerator`) plus 1–2 key/rim directional lights over multiple dynamic point/spot lights. Dispose temporary `envScene` geometries/materials and `PMREMGenerator` immediately after baking `envRT`.
  - When procedural IBL or procedural `CanvasTexture`s are static across mounts, cache or generate them off the critical blocking tick (or via lightweight GPU shader / minimal power-of-two resolution verified for visual parity) to eliminate route-mount stutter.
- **Textures, Startup (TTFF) & Bundle Hygiene**:
  - Pre-compile pipelines with `renderer.compileAsync(scene, camera)` where supported to avoid first-scroll shader compilation hitching.
  - Decode large photographic textures off the hot path with `fetch` + `createImageBitmap(..., { imageOrientation: 'flipY', resizeWidth/resizeHeight })` ordered by viewport priority, pacing `renderer.initTexture(tex)` to at most 1 GPU upload per frame so `texSubImage2D` never stalls animations.
  - Set `SRGBColorSpace` on color/albedo textures only (keep normal/roughness/metalness linear), cap `anisotropy` to `Math.min(8, renderer.capabilities.getMaxAnisotropy())`, prefer WebP/AVIF or KTX2/Basis Universal for GPU-compressed VRAM, and always attach `TextureLoader` / decode `onError` fallbacks.
  - Lazy-load Three.js entrypoints behind dynamic imports so non-3D routes ship zero bytes of `three`.
- **Raycasting & Interaction Latency**:
  - Coalesce hover raycasts to at most once per animation frame (`pointerDirty` flag) instead of executing on every raw `pointermove` event (which fires at 120–1000Hz).
  - Raycast against a pre-allocated visible hit-list or lightweight bounding-box/proxy meshes rather than high-poly decorative sub-meshes.
  - Set `touch-action: none` on interactive canvases, handle `pointercancel`, and use passive listeners unless `preventDefault()` is strictly required.
- **Lifecycle, Visibility Pause & Zero-Leak Disposal**:
  - Drive rendering with `renderer.setAnimationLoop(...)` (never unmanaged `requestAnimationFrame`). Clamp `dt` (`Math.min(dt, 0.05)`).
  - Pause rendering while `document.hidden` (`visibilitychange`), when scrolled offscreen (`IntersectionObserver`), or while a SPA `document.startViewTransition` is actively animating (render 1 static frame before the transition starts so there is no blank flash, pause `setAnimationLoop` so WebGL frames do not invalidate `::view-transition-new`, and defer `compileAsync` / texture decode until the transition finishes), resetting frame timestamps on resume to prevent physics jumps.
  - Listen for `webglcontextlost` (`event.preventDefault()`) and `webglcontextrestored`.
  - On unmount, abort pending fetches (`AbortController`), close decoded `ImageBitmap`s, detach all listeners/observers, stop the animation loop, and dispose every unique `BufferGeometry`, `Material`, `Texture`, `WebGLRenderTarget`, `THREE.Light` (`shadow.map`), `AudioContext`, and `renderer.dispose()` (deduplicating shared resources with a `Set`).

## 3. Anti-Cheating & Telemetry Rules

1. **Production Builds Only**: Never measure FPS, frame times, TTFF, or bundles in `next dev` / Vite dev mode. Measure exclusively on production builds served locally.
2. **Sequential Execution**: Never run builds, browsers, profilers, or linters in parallel; concurrent GPU/CPU load corrupts frame-time and mount measurements.
3. **Mandatory Deterministic Oracles**: Capture all of the following before editing and after every pass (via CDP / headless browser / ephemeral runtime probe that is never committed):
   - **GPU Counters (`renderer.info`)**: `render.calls` (draw calls/frame), `render.triangles`, `memory.geometries`, `memory.textures`, and `renderer.info.programs.length`.
   - **Startup / TTFF (ms)**: mount-to-first-rendered-frame duration (cold and warm navigation).
   - **Frame Time (ms)**: `p50`, `p95`, `p99`, and `max` spike over `>= 180` frames during both **idle** and **active stress** (scroll/drag + pointer sweep + interactive triggers).
   - **Memory & Leak Check**: JS heap delta during sustained interaction plus `memory.geometries`/`memory.textures` across a mount -> unmount -> remount cycle (leak delta must be `0`).
   - **Visual Parity**: deterministic screenshots (desktop + mobile, idle + interacted, light/dark themes if applicable) compared against baseline; zero WebGL/console errors or warnings.
4. **Suspicious Speedup Audit**: If draw calls drop to `0`, triangle count drops `> 40%` unexpectedly, or frame time drops `> 5x` without a matching architectural cause (e.g., instancing/merging), suspect broken frustum culling, missing shadow pass, broken shader compilation, or skipped frames. Inspect screenshots and `gl.getError()` immediately.
5. **Quantitative Guardrails**:
   - `0` visual regressions, `0` console/WebGL errors, `0` leaked geometries/textures on unmount.
   - `<= 3%` max slowdown on non-target metrics (e.g., do not trade 200ms startup stutter for 0.1ms steady-state gain without explicit justification).
   - Flag any `> 5–10%` VRAM or JS bundle increase.
6. **Console Reporting Only**: Print Markdown comparison tables directly in chat rather than committing report files or benchmark scripts to the repo.

## 4. Autonomous Multi-Stage Optimization Loop

### Stage 1: True Baseline & Evidence-Guided Investigation (`>= 1.3x` Target)
1. **True Baseline**: Build for production, run the full telemetry + visual screenshot capture before any edits, and print a Markdown baseline table (`calls`, `triangles`, `geometries`, `textures`, `programs`, `TTFF ms`, idle/stress `p50/p95/p99 ms`, leak delta, bundle kB).
2. **Profile & Adaptive Read-Only Fan-Out**:
   - **Un-Anchoring**: Assume surface-level tweaks will not move draw calls, TTFF, or p99 spikes on already-working scenes. Hunt for structural GPU/CPU wins (instancing, geometry merging, material/program consolidation, procedural texture/IBL cost, raycast throttling, zero-alloc loops).
   - **Adaptive Scaling**: If parallel read-only subagents are available, scale dynamically to scene complexity (`0–2` for a single small scene, `2–5` focused lenses for multi-module scenes, up to the full menu for large engines). Always audit measurement blind spots.
   - **Lens Menu** (select only relevant lenses): (1) draw calls, geometry sharing, `mergeGeometries` & `InstancedMesh`/`BatchedMesh`, (2) shader cost, `onBeforeCompile` program cache & material tiering, (3) shadow map pass, light count & PMREM/IBL budget, (4) startup/TTFF, procedural texture generation, `compileAsync` & asset compression, (5) per-frame CPU hot loop, allocations/GC & DOM reads in loop, (6) raycasting frequency, pointermove throttling & hit proxies, (7) VRAM footprint, texture anisotropy/mipmaps & disposal leaks, (8) visibility/offscreen pause, resize/DPR & mobile GPU fillrate/touch latency, (9) module architecture (`> 300` SLoC monoliths, strict TS, clean ownership), and (10) **tautological benchmarks / visual blind spots** (probes that miss dropped frames, shadow passes, or visual drift).
   - **Evidence Discipline**: Cite exact `file:line`, tag `measured`, `read in source`, or `verify:`, and rank at most 5 ideas per lens (`0` is valid — never invent filler micro-tweaks). Read-only passes must never edit files or run builds/benchmarks.

### Stage 2: One Change per Pass, Revert on Regression & Converge
- Implement **one coherent optimization per pass** and immediately re-run production telemetry + visual parity verification sequentially.
- **Revert on Regression**: If a pass causes visual drift, console/WebGL warnings, memory leaks, or fails to improve target metrics within guardrails, revert it cleanly and log why in the **Tried-and-Rejected Ledger** before moving on.
- Print baseline-vs-current Markdown tables each pass and repeat until incremental passes yield `< 3–5%` gain across draw calls, TTFF, and frame time.

### Stage 3: Breakthrough Escalation & Floor Proof
1. **Breakthrough Pass 1**: Reject incremental tweaks already logged; attempt an architectural leap (e.g., converting repeated assemblies to `InstancedMesh`/`BatchedMesh`, replacing CPU `CanvasTexture` loops with GPU procedural shaders, unifying shadow proxies, or off-main-thread asset decode).
2. **Breakthrough Pass 2 (Prove the Floor)**: Evaluate deeper pipeline rewrites only with explicit pre-commit kill criteria verified against production telemetry and visual parity. Exit Stage 3 only when targets are met **or** you present a quantitative **Floor Proof** (irreducible draw calls, triangle floor, pixel fillrate `viewport × DPR²`, startup decode floor, and CPU physics floor vs. measured numbers).

### Stage 4: Visual, Interaction & Disposal Parity Check
- Verify rendered screenshots on desktop and mobile viewports across idle, active interaction (including angled/tilted meshes to catch mobile Z-fighting), hover, and theme states.
- Run a mount -> interact -> unmount -> remount stress check confirming `0` leaked geometries/textures/programs and `0` console/WebGL errors.
- Verify `visibilitychange` pause/resume, window resize, and `webglcontextlost` recovery without crashes or `dt` explosions.

### Stage 5: Conditional SLoC Simplification & Final Verification
- **SLoC Simplification (Conditional)**: On bloated modified modules (`> 300` SLoC), refactor into clean single-responsibility files (`<= 300` SLoC each) while preserving comments and readability. Skip forced compression on already-concise modules.
- **Mandatory Final Gates** (re-run sequentially on the final commit with zero regressions):
  - [ ] Typecheck (`tsc --noEmit`: `0` errors)
  - [ ] Linter (`oxlint` / `eslint`: `0` errors, `0` warnings) & formatter check
  - [ ] React Doctor (`100/100`, when inside a React/Next.js app)
  - [ ] Production build (`bun run build` / `npm run build`: pass)
  - [ ] Visual parity screenshots audited + `git diff` clean (no weakened configs, no leftover bench hooks or untracked artifacts)
  - [ ] Print final Markdown summary (**True Baseline** vs. **Final**, **Floor Proof**, and **Tried-and-Rejected Ledger**).
