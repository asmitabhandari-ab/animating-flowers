# Botanical Point-Lines Studio

A self-contained, zero-dependency **WebGL 1 generative botanical art studio** contained entirely inside [`Botanical Point-Lines Studio.html`](Botanical%20Point-Lines%20Studio.html) (453 lines). It procedurally constructs 12 interactive 3D flower bouquets as dense shaded point clouds (`gl.POINTS`), animated marginal cilia (`gl.LINES`), and horizontal atmospheric thread webs (`gl.LINES`) rendered on a pure black canvas.

![Lily — Botanical Point-Lines Studio Preview](previews/lily.png)

---

## Preview Gallery (All 12 Species)

| Lily | Garden Rose | Sunflower |
| :---: | :---: | :---: |
| ![Lily](previews/lily.png) | ![Garden Rose](previews/rose.png) | ![Sunflower](previews/sunflower.png) |
| **Tulip** | **Daisy** | **Cherry Blossom** |
| ![Tulip](previews/tulip.png) | ![Daisy](previews/daisy.png) | ![Cherry Blossom](previews/cherry.png) |
| **Poppy** | **Lotus** | **Peony** |
| ![Poppy](previews/poppy.png) | ![Lotus](previews/lotus.png) | ![Peony](previews/peony.png) |
| **Dahlia** | **Cosmos** | **Marigold** |
| ![Dahlia](previews/dahlia.png) | ![Cosmos](previews/cosmos.png) | ![Marigold](previews/marigold.png) |

---

## Controls & Interaction

| Input | Action |
| :--- | :--- |
| **Bottom Pill Bar** | Click any flower pill to trigger a closing/opening bloom transition to that species. |
| **Arrow Keys** (`←` / `↑` / `→` / `↓`) | Cycle backward or forward through the 12 species (with directional twist). |
| **Number Keys** (`1` – `9`) | Jump directly to the first 9 species (`Lily` through `Peony`). |
| **Spacebar** | Pause or resume ambient time (`t`). |
| **Mouse Hover / Pointer Drag** | Smoothly tilts the 3D camera (`uR`) and emits **hover scatter pulses**. |
| **Click / Tap** | Emits a stronger burst pulse (`strength = 1.6`) that swirls and lifts nearby points. |
| **Mouse Wheel / Two-Finger Pinch** | Zooms camera field-of-view multiplier between `0.55×` and `2.1×`. |

---

## How the Website Is Made

Everything—HTML markup, CSS styling, procedural 3D geometry generators, GLSL shaders, and the WebGL render loop—lives inside a single file with no build step, external frameworks, or texture assets.

### 1. Layout & Glassmorphic UI
- **Canvas & Viewport (`#gl`)**: A fixed full-viewport `<canvas>` (`100vw × 100vh`) scaled up to `min(devicePixelRatio, 2)` for crisp high-DPI points (`cv.width`, `cv.height`).
- **Top Badge (`#badge`)**: Displays the active bouquet title (e.g., `LILY · POINT-LINES`) and fades smoothly during species switches (`140 ms` swap).
- **Floating Pill Selector (`#ui`)**: A horizontally scrollable translucent capsule at the bottom styled with `backdrop-filter: blur(14px)` and a `1px` low-opacity border. Selecting a pill calls `scrollIntoView({ behavior: 'smooth', inline: 'center' })`.

### 2. Deterministic Math & Local Coordinate Frames
- **Seeded PRNG (`seedRng` / `rand`)**: Every time a flower is built (`applyFlower`), the Linear Congruential Generator (`_s = (_s * 1664525 + 1013904223) >>> 0`) is re-seeded to `20261110`. This guarantees identical, reproducible bouquets across reloads.
- **Orthonormal Basis Frames (`frame(center, axis)`)**: Constructs a local 3D coordinate system `(X, Y, Z)` aligned to any stem tip or bloom orientation vector `axis`, falling back to `[1, 0, 0]` when `axis` is nearly vertical. Both point positions (`fr.pt`) and normal/hair vectors (`fr.dir`) transform cleanly from petal-local coordinates into world space.
- **Lighting Vector (`LIGHT`)**: Fixed normalized directional light `norm([-0.35, 0.55, 0.78])` illuminating the bouquet from upper-left-front.

### 3. Procedural Botanical Geometry

All geometry is sampled directly into CPU vertex arrays before being uploaded to WebGL:

1. **Stems (`addStem`)**:
   - Evaluates a quadratic Bézier spine from bloom center `a` through control point `ctrl` to `root` (`m²·a + 2mt·ctrl + t²·b`).
   - Scatters points radially around a cylinder of radius `rad` (`0.028`–`0.038`), shading each point with directional cylindrical lighting and random luminance jitter. Every 45th point is saved to `surf` for line connections.
2. **Parametric Petal Surface (`petalSurface`)**:
   - Integrates a `N = 130`-step longitudinal spine curve `(R[i], Zt[i], PH[i])` using cumulative tangent angle $\phi(u) = \phi_0 + a_1 u + a_2 u^3$, smoothly sculpting cup-like buds (`phi0` small) or reflexed lily tepals (`a2` large).
   - Evaluates petal half-width as `W · sin(π · u^p1)^p2`.
   - Applies cross-sectional surface deformation (`off`): parabolic cupping (`-k·v²`), multi-frequency edge ruffling (`ruf·sin(...)` gated by `smooth(0.15, 0.6, u)`), a central keel ridge (`-keel·exp(-v²/0.02)`), longitudinal twist (`tw·u`), and tangential bend (`bend·u²·L`).
3. **Petal Point Cloud & Marginal Cilia (`petalCloud` & `addLeaf`)**:
   - Samples `u = rand()^0.85` and `v ∈ [-1, 1]` over `petalSurface`, computes finite-difference surface tangents (`Pu`, `Pv`) to obtain an outward normal aligned against `S.inner(u)`, and flips/detects front vs. back faces (`nn[2] > 0`).
   - Evaluates a species-specific color callback `colFn(u, |v|, front, v)`, multiplies by directional shading + base ambient occlusion + `5%` bright sparkle highlights (`1.45×`), and logs every 16th point into `surf`.
   - Along both petal margins (`v = ±1`), generates `nHair` line segments (`HAIR`) storing a base point (`flag = 0`) and a tip point (`flag = 1`) carrying a directional/jittered displacement vector `aVec`.
   - `addLeaf` reuses `petalCloud` with green color stops, a pale midrib highlight (`|v| < 0.07`), and `120` edge hairs.
4. **Horizontal Point-Lines Web (`addConnections`)**:
   - Spatially hashes sampled `surf` points into vertical Y-bins (`bh = 0.022`).
   - Pairs points from the same or neighboring Y-bins whose horizontal distance `|a.x - b.x|` falls in `[0.24, 1.48]`, pushes both endpoints backward in Z (`min(a.z, b.z) - rnd(0.22, 0.54)`), and emits `CONN` line segments (`4,500`–`5,000` per scene), creating the signature horizontal wireframe streaks behind the blooms.

### 4. Bespoke Builders vs. Data-Driven Species Engine

The 12 flowers are divided into **3 custom species builders** and **9 data-driven presets** (`EXTRA`):

- **Lily (`buildLily` / `addLily`)**: 3 blooms on curved stems, each with 2 alternating whorls of 3 tepals (6 total), distinct back-face pink/green coloring, yellow nectary base, procedural crimson spots (`sin(u·80+sp)·sin(v·34+sp) > 0.82`), `480` edge hairs per tepal, and 6 arched stamens topped with dusty orange/brown pollen clusters.
- **Garden Rose (`buildRose` / `addRose`)**: 5 blooms (`crimson`, `blush`, `coral` palettes), each with a 900-point green receptacle base and `20`–`24` spiraled petals placed via the **golden angle** (`G = 2.3999632` rad $\approx 137.508^\circ$), progressively opening from tight vertical inner petals to flared outer petals.
- **Sunflower (`buildSunflower` / `addSunflower`)**: 3 heads (`30`, `26`, `24` ray florets) with `13,000`-point central discs arranged in a **Vogel golden-angle phyllotaxis spiral** (`r = discR·√(idx/900)`, `θ = idx·G`), ringed by alternating double-layered ribbed golden ray petals.
- **Data-Driven Engine (`addBloom`, `simpleScene`, `EXTRA`)**: Powers **Tulip**, **Daisy**, **Cherry Blossom**, **Poppy**, **Lotus**, **Peony**, **Dahlia**, **Cosmos**, and **Marigold** using declarative presets specifying bloom count (`nb`), layer count (`layers`), petal count (`n`), inner/outer opening angles (`o0`, `o1`), shape exponents (`wp1`, `wp2`), layer scaling (`sh`), ruffling (`ruf`, `fr`), optional central `disc`, optional stamen ring (`stam`), and gradient stops (`base`, `mid`, `rim`, `dark`).

### 5. WebGL 1 Vertex Format & Shaders

#### Vertex Buffer Layout (44 bytes / 11 floats per vertex)
All geometry buffers (`B.pts`, `B.hair`, `B.fil`, `B.conn`) share the same interleaved vertex stride:

| Attribute | Type | Byte Offset | Meaning |
| :--- | :--- | :---: | :--- |
| `aPos` | `vec3` | `0` | 3D world-space position |
| `aCol` | `vec3` | `12` | Pre-lit base RGB color |
| `aVec` | `vec3` | `24` | Displacement vector for animated edge cilia (`HAIR`) |
| `aSF` | `vec2` | `36` | `(seed, flag)`: `[0, 1)` random phase & `0.0` (base) / `1.0` (hair tip) |

*(Note: `B.fil` is initialized and drawn in the render loop with `uAlpha = 0.88` and `uBias = 0.002` when populated, though current builders populate `PTS`, `HAIR`, and `CONN`.)*

#### Vertex Shader (`VS`) Pipeline
1. **Staggered Bloom / Unfurl (`uBloom`, `uDir`)**: Computes per-point stagger from normalized height `hn`, radial distance, and `seed`. Applies an overshoot easing curve (`unfurl`), twists points around the stem anchor `(0, -2.55, -0.2)` by `(1 - unfurl) · 1.35 · uDir`, and expands radially from `6%` to `100%`.
2. **Organic Flow & Hair Sway (`flow(p, uT)`, `uHair`)**: Perturbs positions with two octaves of 3D trigonometric turbulence (`0.042` + `0.011`), high-frequency micro-shimmer (`0.0035`), and tip-only (`tip = 1`) hair oscillation modulated by `uHair = 1 + 0.45·sin(t·0.55)`.
3. **Interactive Scatter Pulses (`uPulse[8]`)**: Evaluates a ring buffer of up to 8 active pointer pulses (`2.4 s` lifetime). Points within `0.95` world units of a pulse receive radial + swirling tangential displacement, an upward size boost (`1 + 0.7·lift`), and additive brightness (`+0.16·lift`).
4. **Camera & Perspective Projection**: Rotates by `uR` (idle dual-sine sway + exponentially damped pointer offset) and projects with `w = uCamW - q.z`, aspect-fitted `uF = viewF()`, and depth-scaled `gl_PointSize`.

#### Fragment Shader (`FS`) & Two-Pass Draw Order
1. **Pass 1 — Opaque Circular Points (`B.pts`)**: `gl.disable(gl.BLEND)`, `gl.depthMask(true)`, `uRound = 1`. The fragment shader discards pixels outside radius `0.5` (`dot(gl_PointCoord - 0.5, ...) > 0.25`) so every vertex renders as a crisp circle with proper Z-occlusion.
2. **Pass 2 — Translucent Lines (`B.conn`, `B.fil`, `B.hair`)**: `gl.enable(gl.BLEND)` (`SRC_ALPHA, ONE_MINUS_SRC_ALPHA`), `gl.depthMask(false)`, `uRound = 0`. Draws `CONN` (`alpha = 0.20`), `FIL` (`alpha = 0.88`, `bias = 0.002` if non-empty), and `HAIR` (`alpha = 0.72`, `bias = 0.004`).

### 6. Animation State Machine (`loop`)
- **Closing (`0.42 s`)**: `bloom.progress` animates from `1 → 0`, twisting and collapsing the current bouquet into the anchor.
- **Swap (`applyFlower`)**: Reseeds PRNG, rebuilds `PTS`/`HAIR`/`CONN`, uploads `STATIC_DRAW` buffers, and updates the badge/pill state.
- **Opening (`1.50 s`)**: `bloom.progress` animates from `0 → 1` with `smoothstep` easing before settling into `idle`.

---

## Running Locally

Open [`Botanical Point-Lines Studio.html`](Botanical%20Point-Lines%20Studio.html) directly in any modern browser with WebGL enabled (Chrome, Edge, Firefox, Safari). No build tools, package installation, or local server are required.
