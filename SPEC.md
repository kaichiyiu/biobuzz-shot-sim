# BIOBUZZ Shot Sim — build spec

An in-browser simulator for FTC 2026-27 BIOBUZZ. The user drags the shooter mouth **anywhere on the
field**, picks a **goBILDA 8 mm REX (hex) shaft motor** and a flywheel setup, and the sim
finds the arc needed to put POLLEN or NECTAR into their alliance's upward HIVE CELL, then
gives exactly one of three verdicts:

| Verdict | Meaning |
|---|---|
| **POSSIBLE** | makes the shot reliably (hit rate ≥ 80 %) and the motor has headroom |
| **NOT CONSISTENT** | the shot exists but misses often (40–80 %), or the motor is near its limit |
| **WON'T WORK** | no clear arc, motor can't reach the speed, or hit rate < 40 % |

Only those three labels, ever. Everything else (hit %, reasons) is supporting detail.

> **Superseded (owner decision 2026-11-11):** the verdicts above are no longer shown anywhere in the UI or the exports. The sim reports the scoring window and, when the team enters a tolerance, a margin (§7.6, §13, §14). The engine still computes the verdict internally.

Paths used below:
- Project root: `C:/Users/hiheo/Claude/biobuzz-shot-sim`
- Reference scratch (read-only, never committed): `SCR = C:/Users/hiheo/AppData/Local/Temp/claude/C--Users-hiheo-Claude/0efbfc1b-5386-4b88-ba3d-a83b0a03bd21/scratchpad`
  - `SCR/manual.txt` — full text of Competition Manual V1 (page-delimited `===== PAGE n =====`)
  - `SCR/img/*.png|jpg` — figures extracted from the manual (p69–p74 HIVE/CELL/FLOWER, p83 staging)
  - `SCR/pdfimg.py`, `SCR/pdftext.py` — pure-Python PDF text/image extractors (manual at `SCR/manual.pdf`)
  - `SCR/pollen.step`, `SCR/nectar.step` — AndyMark CAD
  - `SCR/shooter_out.txt` — output of the earlier 2-D in-plane Python model
- Earlier 2-D reference model: `C:/Users/hiheo/Claude/ftc-base/shooter/shooter_math.py`

Nothing in this project may be committed with FIRST manual text/images or vendor CAD files.

---------------------------------------------------------------------------------------
## 1. Files

```
data/motors.json       goBILDA 5203 Yellow Jacket lineup (research output)
data/field.json        field element layout + HIVE geometry constants (research output)
data/shooter.json      flywheel wheel presets, inertia presets, model constants (research output)
src/engine.js          physics + geometry + search + verdict + motor model (no DOM).
                       UMD: window.ShotEngine / self.ShotEngine (worker) / module.exports (Node)
src/worker.js          worker wrapper around the engine (protocol in §7)
src/units.js           display-unit layer (metric / imperial) and user-frame (origin corner) transforms; UMD
src/app.js             UI
src/styles.css         UI styles
src/markup.html        page markup (tools/build.mjs wraps it with CSS, data and scripts)
tools/build.mjs        writes src/data.js from data/*.json and inlines data + css + js (+ engine and
                       worker source as a string for a Blob worker) into dist/biobuzz-shot-sim.html
tests/engine.test.mjs  node --test suite (tests/load-data.mjs loads data + engine for Node)
tests/units-mouth.test.mjs  units, origin-corner transforms, mouth position, aim heading
tests/crosscheck/      independent Python oracle + comparison harness
dist/biobuzz-shot-sim.html   single self-contained page (this is what gets published)
README.md
```

No npm dependencies. Node 24 and Python 3.14 (numpy, scipy, matplotlib) are available.
The built page may load only: Google Fonts CSS, and scripts from
`https://cdnjs.cloudflare.com/ajax/libs/...` (three.js r128 UMD is allowed:
`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`). No fetch/XHR at runtime;
all data is inlined. The page must still work (minus the 3-D view) if that script fails to load.

---------------------------------------------------------------------------------------
## 2. Units and coordinate frame

- Geometry in **inches**, physics in SI internally; UI shows in, m/s and ft/s, rpm, degrees.
- Field frame: origin at field center on the tile surface. **+x** toward the BLUE alliance wall
  (right, seen from the audience). **+y** away from the audience. **+z** up.
  Field interior is |x| ≤ 72, |y| ≤ 72. Tiles are a 6×6 grid of 24 in squares.
- Headings ψ are measured in the x-y plane from +x, counter-clockwise, degrees.
- **User field frame (UI only).** Positions are shown and typed relative to an inside wall corner
  the user picks as (0, 0): x runs along the audience / far wall, y along the alliance wall, both
  into the field, so the whole field is 0 … 2·half (141 in / 358.1 cm). Default origin: the **red
  alliance, audience-side corner** (engine (−half, −half)) — the red alliance wall is −x and the
  audience is −y in `data/field.json`; this corner keeps both axes parallel to the engine axes, so
  user = engine + half and headings are identical. Other corners flip one or both axes
  (x_u = half − fx·x, y_u = half − fy·y with fx, fy = ±1 the corner's side). Headings shown to
  the user are degrees from user +x toward user +y (0–360). Choice saved in localStorage
  (`biobuzz-shot-sim.origin`); `?origin=red-audience|blue-audience|red-far|blue-far` overrides.
  Imperial shows inches, metric centimetres (`src/units.js`).

---------------------------------------------------------------------------------------
## 3. Field geometry (from Manual V1; research refines `data/field.json`)

### 3.1 HIVE structure (center of field)
- Two HIVEs share one frame. Pivot axis is parallel to **x**, at y = 0, z = **43.95**.
- RED HIVE pivot center x = **−12.75**, BLUE HIVE x = **+12.75** (HIVE center-to-center 25.5 in).
- Each HIVE is a rigid bistable body tilted **30°**. Its two CELLs swing in the y-z plane.
- **upSide** σ ∈ {−1, +1}: the sign of y on which that HIVE's upward CELL sits.
  Match start (Fig 10-2): **red σ = −1** (audience side), **blue σ = +1**. Each TIP flips σ.
- HIVE body coordinates for a HIVE with center x = hx and upSide σ:
  - w = x − hx  (across the CELL width)
  - u = σ·y     (horizontal distance from the pivot line toward the up side)
  - a =  u·cos30 + (z − 43.95)·sin30   (along the arm, toward the up CELL)
  - b = −u·sin30 + (z − 43.95)·cos30   (perpendicular to the arm, "up" in the body)
  - inverse: u = a·cos30 − b·sin30, z = 43.95 + a·sin30 + b·cos30
- CELL = right pentagonal prism, axis along the arm.
  - Up CELL: a ∈ [A_IN, A_OUT] = [**9.42, 21.46**] (18.84/2 and 18.84/2 + 12.04). Open end at a = A_OUT.
  - Down CELL: a ∈ [−21.46, −9.42]. Open end at a = −21.46 (treated as a solid obstacle).
  - Cross-section in (w, b), identical for both cells: b0 = **−1.3625** (base below the arm line),
    vertices (−10, b0), (10, b0), (10, b0+7.61), (0, b0+14), (−10, b0+7.61).
    (20 in wide, 14 in tall, 7.61 in to the shoulders.)
  - Check (must hold, unit-tested): the up-CELL mouth lip (a = 21.46, b = b0) maps to z = 53.50,
    u = 19.27; the mouth apex (a = 21.46, b = b0+14) maps to z = 65.62, u = 12.27.
    Published: lip 53.5 in, top 65.6 in.
  - Mouth outward normal (world) = σ·ŷ·cos30 + ẑ·sin30. A ball scores by entering the open end
    moving inward (toward the pivot and/or down).
  - Mouth centroid (aim reference): (w, b) = (0, b0 + 5.5597) at a = A_OUT → u ≈ 16.49, z ≈ 58.31.
  - Manual Fig 9-10 labels "bottom of HIVE 25.5 in" but its own drawing and the lip/top numbers
    give ≈ 32 in for the down CELL's lowest corner. Use the self-consistent geometry for ball
    collisions; use 25.5 in (conservative) only for the "robot under the HIVE" warning.
- HIVE connecting assembly (arm bar) per HIVE: capsule polyline in body coords at w = 0, radius 1.0:
  (a, b) = (−21.46, −2.4) → (−5, −2.4) → (0, 0) → (5, −2.4) → (21.46, −2.4).
- Frame (A-frame "sawhorse", ~1.5 in tube → capsule radius 0.75):
  - 4 legs: (±24.73, ±19.475, 0) → (±13.25, 0, 43.95) (top x has the same sign as the base x)
  - crossbar: (−13.25, 0, 43.95) → (13.25, 0, 43.95)
  - base footprint 49.46 (x) × 38.95 (y). Under-tile strips are not obstacles.
  - BIOBUZZ logo panels: ignore unless research gives trustworthy geometry.

### 3.2 Perimeter and other elements (drawing + robot placement)
- Walls at |x| = 72, |y| = 72, height **12.25** (ball collision if z < 12.25 + r beyond 72 − r).
- FLOWERs on the walls (approx centers): (−24, +72), (+72, +24), (+24, −72), (−72, −24);
  top opening Ø4 in at 21.5 in; draw with an ~8 in footprint.
- LOADING ZONE (23 × 11 in, against the wall): red x ∈ [−72, −61], y ∈ [24, 47];
  blue x ∈ [61, 72], y ∈ [−47, −24].
- GARDEN (23 × 2 in strip): red y ∈ [−72, −70], x ∈ [−72, −49]; blue y ∈ [70, 72], x ∈ [49, 72].
- ALLIANCE AREA (outside the field, 97 wide × 54 deep): red x < −72, blue x > 72, y ∈ [−48.5, 48.5].
- Tile seams every 24 in.

---------------------------------------------------------------------------------------
## 4. Ball flight

- Balls (hollow polyethylene, 26 holes):
  - POLLEN: D = 2.80 in, m = 0.055 lb (24.948 g), wall 0.070 in
  - NECTAR: D = 91.948 mm (3.620 in), m = 0.091 lb (41.277 g), wall 2.159 mm
  - I = 0.4·m·(R⁵ − Ri⁵)/(R³ − Ri³)
- Air ρ = 1.20 kg/m³, g = 9.81, C_D = 0.45, C_L(S) = 0.20·min(S, 1) for backspin.
- Spin: launch spin ratio S0 (from the shooter config, §6). ω = S0·v0/r held constant in flight;
  S = ω·r/|v| each step.
- 2-D flight in the vertical plane of the launch heading (drag, lift and gravity all lie in that
  plane, so the path never leaves it). State (ρ, z, vρ, vz), relative to the exit point:
  - a = −kd·|v|·v + kl·|v|·(−vz, vρ) − g·ẑ,  kd = ½ρC_D·A/m,  kl = ½ρC_L·A/m
  - RK4, dt = 2.5 ms.
- 3-D position: P(t) = (x0 + ρ·cos ψ, y0 + ρ·sin ψ, h0 + z) with shooter exit (x0, y0, h0).
  The shooter exit (mouth) is set directly: `params.mouth = {x, y, height}` (engine frame, inches;
  height h0 above the tiles 4–29 in; 29 in = R105 height limit). (x0, y0) is clamped to
  |x|, |y| ≤ half − r_ball (69.1 in for POLLEN) so the ball starts inside the walls. Legacy
  `params.robot {x, y}` / `params.h0` are still read as the mouth position / height. No robot body,
  size or heading is modelled. The aim yaw ψ is searched freely (turret-style); the result's
  `aimHeadingDeg` (best ψ, else ψ0) is the heading to point the mouth, converted to the user frame in the UI.
- Trajectory table (per ball + S0): pitch θ = 10°…89° step 1° (80), speed v = 2.0 × 1.02^j m/s up to
  16 m/s (≈106). Store positions as Int16 millimetres every 5 ms. Truncate when descending and
  z < 0.55 m (no h0 ≤ 29 in can still reach the mouth), or t > 2.6 s, or ρ > 5.6 m.
  Rebuild only when ball or S0 changes. Must take < 1.5 s on a desktop.

---------------------------------------------------------------------------------------
## 5. Hit test (per trajectory, per yaw)

Sphere radius r = D/2 (inches). A shot **scores** only if the ball passes cleanly into the target
up-CELL: the centre crosses the open end moving inward with (w, b) inside the pentagon, and reaches
f < −r (f = a − A_OUT, outward positive) without the sphere ever touching any obstacle.
Any contact anywhere = miss (no bounce-ins).

Distances (inches), collision when distance < r:
- **Solid prism** (down CELL of the target HIVE, both CELLs of the other HIVE):
  d = hypot(dPoly(w, b), dInt(a, [amin, amax])); dPoly = distance to the pentagon region (0 inside),
  dInt = distance to the interval (0 inside). Exact for a right prism.
- **Target up-CELL shell** (open at a = A_OUT):
  - f > 0: d = hypot(dEdge(w, b), f)   (dEdge = distance to the pentagon boundary polyline)
  - −12.04 ≤ f ≤ 0: if (w, b) inside the pentagon, d = dEdge(w, b); else d = dPoly(w, b)
  - f < −12.04: d = hypot(dPoly(w, b), f + 12.04)
- **Capsules**: distance to segment − radius (arm bars, legs, crossbar).
- **Floor**: z < r → miss. **Walls**: beyond 72 − r in x or y with z < 12.25 + r → miss.
  Beyond ±78 → miss (left the field).
- **Can't score any more**: descending and z < 53.50 − r and not inside the target → miss.
- Sub-sample between stored samples so the ball moves ≤ 0.4·r per check, but only while the segment's
  bounding box touches the HIVE bounding box (|x| ≤ 27, |y| ≤ 27, z ≤ 68, expanded by r).
  Outside that box only the floor / wall / can't-score checks run.
- Miss cause (for explanations): `short` (fell below the mouth before reaching it along the heading),
  `long` (passed beyond it), `lip` (target shell contact near the base edge, b < b0 + 1.5),
  `roof` (target shell contact elsewhere: rim, roof, sides), `cell` (another CELL),
  `frame` (legs, crossbar, arm bar), `wall`, `floor`.

---------------------------------------------------------------------------------------
## 6. Motor + flywheel model

`data/motors.json`: every goBILDA 5203 Series Yellow Jacket planetary gear motor with the 8 mm REX
shaft (all ratios; 24 mm / 48 mm shaft lengths share specs): `{id, sku, ratio, freeRpm,
stallTorqueKgCm, stallTorqueNm, stallCurrentA, freeCurrentA, encoderPPR, voltage, url}`.

Shooter config (UI):
- `type`: `single` (one wheel + fixed hood) or `dual` (bottom + top wheels, ball between them).
- `wheelDiameterMm` (presets from shooter.json + custom), `motorsPerWheel` (1 or 2),
  `gear` G = wheel rpm ÷ motor rpm (1 = direct drive; 1.5 = geared up …).
- `dual` only: `topRatio` k = top wheel surface speed ÷ bottom (0…1). The bottom wheel is the fast one.
- `inertiaPreset` → flywheel inertia per wheel shaft, kg·m² (shooter.json).
- `shotInterval` Δt seconds between consecutive shots (0.2–2.0, default 0.5).

Exit speed and spin:
- single: v_exit = η_single·v_wheel (η_single = 0.45 default; ideal rolling on a hood = 0.5), S0 = 1.
- dual: v_exit = η_dual·(v_bottom + v_top)/2 (η_dual = 0.90), v_top = k·v_bottom, S0 = (1 − k)/(1 + k).
- Required wheel rpm n_w = v_wheel/(π·D)·60 (the bottom wheel for dual). Motor rpm n_m = n_w / G.
- **Headroom** h = n_m / freeRpm. h > 1.00 → unreachable.

Speed consistency (fractions, combined in quadrature):
- σ_shooter from the precision preset (§8).
- σ_motor(h): h ≤ 0.80 → 0.005; 0.80→0.95 linear 0.005→0.030; 0.95→1.00 linear 0.030→0.060.
- Flywheel dip and recovery (wheel shaft driven by n = motorsPerWheel motors through G):
  - ω0 = n_w·2π/60, ω_wf = freeRpm·G·2π/60, T_ws = n·stallTorqueNm/G, τ = I·ω_wf/T_ws
  - E = lossFactor(2.0)·(½mv² + ½I_ball·(S0·v/r)²)·share (share = 1 single; dual: the bottom wheel's impulse share s_B below)
  - ω1 = sqrt(max(0, ω0² − 2E/I)), dip d = 1 − ω1/ω0
  - recovery t_rec = τ·ln((ω_wf − ω1)/(ω_wf − ω0))  (∞ if ω0 ≥ ω_wf)
  - after Δt: ω(Δt) = ω_wf − (ω_wf − ω1)·e^(−Δt/τ); residual d_res = max(0, 1 − ω(Δt)/ω0)
  - σ_recovery = d_res/2
  - spin-up from rest: t_spin = τ·ln(ω_wf/(ω_wf − ω0))
  - **dual wheel (impulse-momentum split, issue M2):** the ball gets a forward tangential impulse from each wheel,
    J_B + J_T = m·v and r·(J_B − J_T) = I_ball·ω with ω = S0·v/r, so J_B − J_T = c·S0·m·v (c = I_ball/(m·r²), POLLEN 0.634).
    Work drawn from a wheel = J·(its surface speed) with V_T = k·V_B, and the calibrated total E_tot = lossFactor·(…) is only split:
    s_B = (1 + c·S0)/((1 + c·S0) + k·(1 − c·S0)), E_B = s_B·E_tot, E_T = (1 − s_B)·E_tot (c = 0 gives the old 1/(1 + k)).
    Each wheel: ω1 = sqrt(max(0, ω0² − 2E/I)), top starts at k·ω0_bottom, I_top = I_bottom (one per-shaft inertia), same motor / gear / τ.
    The next ball leaves at a speed ∝ V_B + V_T, so the exit-speed dip dip_x = (dip_B + k·dip_T)/(1 + k) and the leftover
    d_res = (res_B + k·res_T)/(1 + k) (σ_recovery = d_res/2); bursts use dip_x. The wheel energies are the lossFactor-calibrated λ·KE split by the impulse shares, not the raw J·V work (which would be about 8 % different); this keeps the dual model consistent with the single-wheel calibration. Recovery time = the slower wheel; spin-up = bottom wheel.
    Headline dip and the motors table stay the bottom-wheel dip; the top-wheel and exit-speed dips are extra rows in Show the math.
- σ_v = sqrt(σ_shooter² + σ_motor² + σ_recovery²). σ_v depends on the aim speed (through h).

---------------------------------------------------------------------------------------
## 7. Search, hit rate and verdict

Scatter model: independent Gaussians on pitch (σθ), yaw (σψ) and ln(speed) (σ_v).

1. **Coarse**: ψ0 = heading from the shooter mouth (x0, y0) to the mouth centroid.
   Yaws ψ0 + k·Δψ, k = −8…8, Δψ = max(0.5°, atan2(14, dist)/8) (dist = horizontal distance to the
   centroid, inches). Run every table trajectory at every yaw → boolean hit grid H[θ, v, ψ]
   plus the miss cause per cell.
2. If H is empty → **WON'T WORK**, reason from the most common miss cause among trajectories that
   came within 12 in of the mouth centroid (fallback: all).
3. Speed cap: v_cap = exit speed at h = 1.00 for the chosen motor setup. Cells with v > v_cap are
   misses. If nothing remains → **WON'T WORK** ("needs ≥ X m/s = N motor rpm; this motor tops out
   at M rpm").
4. Hit rate for an aim point (θa, va, ψa) = Σ over hit cells of the Gaussian probability mass of
   that cell (per-axis erf differences; each cell spans half a step either side; mass outside the
   grid counts as a miss). σ_v evaluated at va.
5. **Fine** (full mode only): around the coarse best aim point, a local grid θ ± max(3°, 3σθ) step
   0.25°, ψ ± max(3°, 3σψ) step 0.25°, ln v ± max(0.06, 3σ_v) step 0.005, integrated on the fly with
   the same integrator. Best aim = argmax hit rate on the fine grid (speed cap applied).
6. No verdict is shown (owner decision 2026-11-11): the UI and exports never print POSSIBLE / NOT CONSISTENT / WON'T WORK
   or a hit rate on the main screen; teams judge from the scoring ranges against their own accuracy. When the team has
   entered a tolerance, the **margin** (§13) is reported as a plain number with its limiting axis ("1.6× margin",
   "out of reach" when the motor cannot produce the shot); without a tolerance there is no badge. The engine still computes
   `verdict` / `hitRate` internally (unchanged, not displayed or exported). The reason line states physical facts only
   (no arc and why, needed motor speed, or the scoring window and the share of free speed used).
7. The result also reports: best θ, ψ (absolute heading and offset from ψ0), v (m/s, ft/s), hit rate,
   angle / speed / yaw windows (contiguous scoring range through the aim point along each axis),
   apex height, time to CELL, entry speed, wheel rpm, motor rpm, h, dip %, recovery ms, spin-up ms,
   σ breakdown, the 3-D trajectory polyline, and ghost trajectories at the speed-window edges.
8. Motor comparison: for the current position and settings, coarse hit rate + verdict for every
   motor in motors.json (same gearing and wheel), so the UI shows all goBILDA ratios side by side.
9. Field scan (heat map): coarse verdict at mouth positions on a 6 in grid, |x|, |y| ≤ 66, progressive.

Performance budget (desktop, single thread): table build < 1.5 s, coarse evaluate < 120 ms,
full evaluate < 400 ms, full field scan < 45 s (progressive; use 1–4 workers when available).

Worker protocol (`src/worker.js`): messages `{type:'init', data}`, `{type:'table', ball, S0}`,
`{type:'evaluate', id, params, mode:'coarse'|'full'}`, `{type:'motors', id, params}`,
`{type:'scan', id, params}` → replies `{type:'result'|'motors'|'scanCell'|'scanDone'|'error', id, ...}`.
The app must fall back to main-thread execution (chunked with setTimeout) if a Blob worker can't
be created or doesn't answer within 2 s (the published page runs under a strict CSP).

---------------------------------------------------------------------------------------
## 8. UI

Precision presets (σθ, σψ, σ_shooter): **Dialed-in** (0.5°, 0.5°, 1.0 %), **Typical** (1.0°, 1.0°,
1.5 %, default), **Rough** (2.0°, 2.0°, 3.0 %).

Controls: ball (Pollen / Nectar) · target alliance (Red / Blue) · up-CELL side for that HIVE
(audience side / far side) + a "TIP" button that flips it · motor (all goBILDA 5203 ratios, labels like
"6000 rpm · 1:1") · motors per wheel · shooter type · wheel diameter · gearing G · top-wheel
ratio (dual only) · flywheel inertia preset · shooter exit height · robot precision · time between
shots · shooter mouth x / y number inputs (user frame) · origin corner select ·
metric / imperial display toggle (in·ft/s·oz or cm·m/s·g; engine stays in inches and m/s; saved in
localStorage, `?units=metric` overrides).

Views:
- **Field (top-down)** — the main surface, square, drawn to scale: tiles, perimeter, alliance areas,
  loading zones, gardens, flowers, HIVE frame footprint, both HIVEs' CELL footprints (target up-CELL
  highlighted, mouth edge marked), the origin corner with its x / y axes, the shooter mouth marker
  with a tick along the aim heading, aim line and the trajectory's ground track. Drag the mouth
  anywhere (pointer + touch); arrow keys nudge 1 in / 1 cm (Shift = 6) when the field is focused. While dragging run coarse; on release run full.
  Toggle: verdict heat map overlay (field scan) with a progress indicator.
- **Side view** — orthographic projection onto the shot's vertical plane: floor, the recommended
  arc, ghost arcs at the speed-window edges, projected outlines of the HIVE parts (convex hulls of
  projected prism vertices; target CELL emphasised, mouth rim highlighted), apex label. To scale.
- **3-D view** (three.js r128, simple custom orbit: drag rotates, wheel/pinch zooms): tiles, walls,
  HIVE frame, CELLs (translucent), a post up to the mouth height, trajectory line, ball at the mouth. Hidden if THREE
  is unavailable.
- **Verdict panel** — the one bold element: POSSIBLE / NOT CONSISTENT / WON'T WORK with an icon
  (check / exclamation / cross) + hit-rate % + one-sentence reason. aria-live polite.
- **Required arc readout** — launch angle, exit speed (m/s + ft/s), heading, apex, time to CELL,
  scoring windows.
- **Motor readout** — wheel rpm, motor rpm, % of free speed (meter), dip per shot, recovery ms,
  spin-up time, σ breakdown.
- **All goBILDA motors table** — one row per ratio: free rpm, motor rpm needed, % of free speed,
  recovery ms, hit %, verdict chip. Selected motor highlighted; clicking a row selects it.
- Warnings as chips: shooter mouth on a HIVE frame leg (within leg radius + ball radius of a leg
  base); shooter taller than the 25.5 in HIVE swing clearance while the mouth is under the HIVE;
  mouth outside the field (clamped).
- A short "How this works / assumptions" disclosure.

Design (follow exactly):
- Subject world = FTC field: grey foam tiles, alliance red/blue tape, pollen yellow. The user's
  existing FTC tool uses Barlow Semi Condensed + Barlow + JetBrains Mono — use the same families
  (Google Fonts, with fallbacks `'Arial Narrow', system-ui` / `system-ui, 'Segoe UI'` /
  `ui-monospace, Consolas`). Numbers in JetBrains Mono, tabular-nums in tables and readouts.
- Tokens on bare `:root` (light), redefined under
  `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {…} }` and again under
  `:root[data-theme="dark"]`. body background from a token. No color defined only inside a theme block.
  Canvas/SVG drawing code reads colors from the CSS tokens (getComputedStyle) and redraws when the
  theme changes (matchMedia listener + MutationObserver on data-theme).
- Light: ground #EEF1EE, panel #FAFBF9, panel-2 #F3F5F2, ink #151A17, ink-2 #48524C, ink-3 #6B756F,
  rule #D3D9D2, tile #DADFD9, tile-seam #C4CBC3. Pollen accent #D69A00 (marks) / #7A5300 (text).
  Red alliance #C8352E, blue alliance #2D6FD6. Status good #1C7A33 on rgba(12,163,12,.10),
  warn #855700 on rgba(250,178,25,.20), bad #AD312A on rgba(208,59,59,.09).
- Dark: ground #0E1210, panel #161B18, panel-2 #1B211D, ink #E3E9E4, ink-2 #A9B3AD, ink-3 #7F8A84,
  rule #2A312D, tile #202622, tile-seam #2D352F. Pollen #E0A800 / text #E8B84A. Red #E0574F,
  blue #5A98EE. Status good #4CC56A on rgba(12,163,12,.16), warn #F2C253 on rgba(250,178,25,.14),
  bad #F07A72 on rgba(208,59,59,.17).
- Layout: app shell, max-width ~1440 px. Left: field (square, dominant). Right column (≈380 px):
  verdict panel, required-arc readout, motor readout, controls grouped (Shot / Motor & flywheel /
  Robot). Below: side view + 3-D view (tabs or side-by-side), then the all-motors table.
  Stacks to one column under 960 px; the field stays square; no horizontal page scroll.
- Borders/radius by role (panels 6 px radius, hairline rules; not everything a card). No emoji.
  Uppercase micro-labels with letter-spacing. Visible focus rings. prefers-reduced-motion respected.
- `<title>BIOBUZZ Shot Sim</title>`. Opens in a realistic working state: Pollen, RED target
  (σ = −1), 6000 rpm motor, single wheel 96 mm hood, shooter mouth at engine (−12.75, −48) = user (57.75, 22.5) in from the red-audience corner, Typical precision.
- Text colors always come from ink tokens (never the alliance/verdict color on body text);
  alliance and verdict meaning always carry a label or icon too.

---------------------------------------------------------------------------------------
## 9. Tests (node --test) — minimum set
- Geometry: lip / top / centroid mapping (§3.1) within 0.02 in; world↔body transform round trip.
- Distance functions: pentagon inside / outside / edge cases; prism distance vs brute-force sampling.
- Flight: the no-air limit (C_D = C_L = 0) matches the analytic parabola within 1 mm at 1 s;
  POLLEN terminal speed 15.1 m/s ± 0.1.
- In-plane cross-check vs the 2-D Python model (`ftc-base/shooter/shooter_math.py`, pickleball lift,
  S0 = 1): robot at x = hx, y = σ·u0 aiming along ψ toward the pivot. POLLEN, h0 = 16 in:
  u0 = 48 → the θ = 70.5° row scores for v in ≈ [4.80, 5.31] m/s and the v = 5.05 m/s column scores
  for θ in ≈ [65.5°, 75.5°]; u0 = 30 → θ = 81.5° row ≈ [4.57, 5.20]. Agreement within one grid step
  (numbers from `SCR/shooter_out.txt`; the 3-D model adds side walls and the frame, which these
  in-plane shots do not touch).
- Motor model: 6000 rpm, 96 mm, single hood, v_exit 5.05 m/s → wheel ≈ 2233 rpm, h ≈ 0.372;
  I = 4e-4 kg·m², POLLEN → dip ≈ 4.9 %, recovery ≈ 50 ms (1 motor).
- Verdict: robot directly under the target pivot (hx, 0) → WON'T WORK; (hx, σ·48) with the
  6000 rpm motor, Typical precision → POSSIBLE; the slowest motor at G = 1 → WON'T WORK with a
  "tops out" reason.

---------------------------------------------------------------------------------------
## 10. Decisions after research (these override earlier sections where they conflict)

- **Field size:** use the measured field in `data/field.json`: `field.half` = 70.5 (inside wall
  faces, 141 in field), tile pitch 23.5, wall height 11.6 above the tile top. Everywhere this spec
  says 72, use `field.half`. "Left the field" = beyond half + 6. Shooter mouth clamp:
  |x|, |y| ≤ half − r_ball. Field scan grid: 6 in step, centres −66 … +66 (23 × 23).
- **Zones, gardens, alliance areas, FLOWERs:** from `data/field.json`. FLOWERs are drawn, not ball obstacles.
- **Frame obstacles:** legs, crossbar and cornerBlocks from `data/field.json` (capsules with the listed
  radii). footBars and logoPanels are drawn only (floor-level / may be absent at events).
- **Arm bar:** the 6-point polyline and radius 0.8 from `data/field.json`.
- **CELL:** ringThickness and lugBelowBase are drawing details; ball collisions use the
  zero-thickness shell of §5.
- **Motors:** `data/motors.json` (11 × 5203 series, 24 mm REX shaft; the 5204 series with the 80 mm
  REX shaft has identical specs — say so in the UI help). Usable free speed =
  freeRpm × `shooter.model.freeSpeedFactor` (0.97, goBILDA's tested 5800 vs 6000 theoretical); use it for
  headroom h, v_cap and ω_wf. The §9 motor test therefore expects h ≈ 0.384 (2233 / 5820).
- **Exit efficiency:** η_single default 0.45, exposed as an "advanced" control 0.30–0.50
  (`etaSingleRange`; published hooded-shooter data spans 0.30–0.45). η_dual default 0.90, advanced
  0.80–0.95.
- **Flywheel:** wheel and inertia presets from `data/shooter.json`; default inertia preset "medium" (4.0e-4 kg·m²).
- **Scan API default:** `ShotEngine.scanPoints(6, field.half − 10.5)` → centres −60 … +60.

## 11. Additions (v1.1)

- **Battery voltage** (`shooter.batteryV`, default 12.0, UI 11.0–13.5): usable free speed and stall torque scale with V/12.
- **Speed control** (`shooter.control`): `pid` keeps the §6 model (full-power recovery, σ_motor(h), 92 % downgrade);
  `power` = open loop: recovery toward the setpoint with the same τ and no boost (residual = dip·e^(−Δt/τ)),
  σ_motor = openLoopSwingV / (V·√12), no headroom downgrade. PID never raises the top speed.
- **Flywheel inertia** from the chosen wheel: wheels-per-shaft × wheel inertia + optional goBILDA steel flywheel(s) + hubs
  (replaces the fixed inertia presets in the UI).
- **Show the math** dialog: every formula with this spot's numbers (sections: rpm chain, battery/PID, flywheel,
  wheel comparison table, flight, hit rate/verdict). `motorModel(...).details` and `ShotEngine.constants()` feed it.

## 12. Fork additions (kaichiyiu/biobuzz-shot-sim)

- **Units toggle (#16):** see §2 and §8. Engine units are unchanged (inches, m/s, kg). `src/units.js` converts length, speed and mass only at the UI edge. RPM, degrees and seconds are never converted. The choice is persisted in localStorage `biobuzz-shot-sim.units`; `?units=` overrides it. Switching units re-renders without re-running physics.
- **Mouth-centric positioning (#1):** see §2, §4 and §8. The user places the shooter mouth (x, y, height) directly; there is no robot body, offsets or robot heading. The mouth is clamped to half − r_ball. Aim yaw is solved freely (turret-style). The result reports `mouth` and `aimHeadingDeg`, and the UI shows it in the user frame (0° = user +x, counter-clockwise, 0–360). The legacy `params.robot` / `params.h0` are accepted as the mouth position / height. Warnings use the mouth point (frame leg: point-near-leg test).
- **Origin corner:** selectable corner (default red-audience), persisted in `biobuzz-shot-sim.origin`; `?origin=` overrides. Field 0…141 in / 0…358.1 cm.
- **Tests:** the default mouth reproduces pre-fork results exactly (checked against 427b5e9 at 4 spots). Round trips cover 4 corners × 2 unit systems, plus known headings, clamping, and mouth height vs. required speed.
- **Results panel (#18):** the right column is Robot config (folded; ball, mouth height, hood, motor & flywheel incl. η, precision, control, battery, shot interval, origin) · Current shot (alliance, up-CELL "Audience / Scoring", mouth x / y) · Required arc (badge `icon LABEL · NN%`, reason + warning chips, mouth yaw from +x, launch angle from horizon, launch speed + motor rpm, scoring window, Show the math) · Motor & flywheel (rows + headroom meter) · Reference data (folded; angle to CELL centre, offset, distance, apex, time to CELL). Section titles take the alliance colour (≥ 4.5:1). Fold state is saved in `biobuzz-shot-sim.folds`. This replaces the verdict panel and the Required-arc list of §8.
- **Rectangular scoring window (#3):** a grid cell is a *rect hit* when it scores on the pentagon test and the ball centre crosses the mouth plane with |w| ≤ W2 − r and r ≤ B ≤ SH − r (opening 2·W2 × SH = 20 × 7.6 in). `rectHits` sits beside `hits` in the coarse grid and fine view. `res.best.scoringWindow` = the rect-hit runs (θ, v, yaw) through the aim, or through the nearest rect hit (`moved`), plus motor / wheel rpm at the speed edges; `null` when nothing fits. `res.best.windows` (pentagon) is unchanged. Hit rate and verdict stay on the pentagon.
- **Hood (#2):** `params.hood = { mode: 'fixed' | 'adjustable', angleDeg, minDeg, maxDeg }` (UI default adjustable 45–80°, saved in `biobuzz-shot-sim.hood`). *Window* = the ranges that score when every input is exactly as set. Adjustable: the angle with the widest RPM window (ties → range, middle recommended). Fixed: the entered angle (1–89°; missing / invalid → `res.error`, no calculation; the UI shows the reminder in every calculated field). The advised aim centres speed and yaw in their windows together (D15); hit rate and verdict are a what-if at that aim with the precision setting. `res.hood` carries the angle / range, RPM window and ±1° / ±2° sensitivity. Fixed mode adds an RPM-vs-distance card fed by a background sweep (`sweep` / `sweepRow` / `sweepDone` / `cancelSweep` worker messages, `E.sweepPoints`). Without `params.hood` the engine behaves exactly as before.
- **Engine extensions:** `engine.js` keeps a small registry (`_internal.register` / `ext`); `engine-rect.js`, `engine-hood-core.js`, `engine-hood.js` and `engine-sweep.js` load after it (page and worker). New files are limited to 200 lines (`tests/file-size.test.mjs`).
- **Planned:** the yaw range as position tolerance (#7).

## 13. Additions 2026-11

All of these are opt-in or default to the earlier behaviour: without their params the engine and the page give the results of §12.

- **Spin direction (#10):** `params.shooter.spin: 'back' | 'top'` (default back; single wheel only; UI `biobuzz-shot-sim.spin`). Topspin presses the ball down from above: it needs a little more exit speed and lands flatter (launch-spin ratio S0 = −1 instead of +1 in §4 / §6, so the Magnus lift points down).
- **Entry rule (#12):** `params.entry = { rule: 'any' | 'descending' | 'maxSpeed', maxSpeedMps }`. The grid always keeps the raw entry data (`view.entry`: entry angle, < 0 = descending, and speed at each rect-hit cell); the rule is applied on a copy of the view, so the cached grid is rule-independent. `res.entry = { rule, kept, dropped, best: { angleDeg, speedMps }, coarse }`. `E.classifyShot` reports the exact `entryAngleDeg`. Rule `any` is the legacy path.
- **Config v1 (#14):** one JSON document `{ v: 1, field, robot, display, entry, tolerance, calibration, export, ext }` (`ShotConfig.schema`, `ShotConfig.io`, UI `ui-config.js`): download / import, share link (`#cfg=` hash), localStorage `biobuzz-shot-sim.config.v1`. Precedence: URL hash > stored v1 > legacy keys over defaults > defaults. A UI module persists through a `configSlice { key, get, set }` on the hook bus; the keys `tolerance`, `calibration`, `export` map to their own sections, any other key to `ext`.
- **Eta calibration (#11):** a guided in-tool form: the team shoots a planned set (about 15 shots), enters the measured motor rpm and the landing distance of each ball (optionally a launch-angle offset from video), and the tool fits the exit efficiency η (one value, or a per-rpm curve applied only when converting speed ↔ rpm) and the shot-to-shot rpm spread (`fit.spreadRpm`, a 90 % half-width = 1.645 × pooled standard deviation). The record is stored in config slice `calibration`; no C_D / C_L fit.
- **Export and on-robot solver (#4):** a 1-D distance-keyed table of full-accuracy results (never coarse; goBILDA motors only): launch / hood angle, exit speed, motor rpm window and ticks/s, reachability, a valid-bearing range and a `margin` column (the §13 margin, null without a tolerance); formats CSV / JSON / Java. Beside the table the tool writes an on-robot Java flight solver (`ShotSolver.java`, the engine's flight model: quadratic drag + lift, RK4; its JS reference is checked against the engine) and a LaTeX derivation of the model. Running the export skips the best-setpoint search.
- **Tolerance model (#7, #8; owner decision 4: bounded errors, no distribution):** the team enters ± bounds for yaw, launch angle, motor rpm and position (`params.tolerance = { yawDeg, angleDeg, rpm, posIn, source: 'measured' | 'preset', best }`; all zero or absent = no tolerance, nothing computed). **Margin** = the largest scale s such that the box around the setpoint with sides s × (± yaw, ± angle, ± rpm, ± position) scores everywhere inside it (s = 1: the stated errors just fit; capped at 4 = "at least 4×"). Mechanics: the box is searched on the rect-hit grid (`H[angle, speed, yaw]`, only cells that also pass the entry rule count) with a summed-volume table and a monotone bisection over the exact breakpoints of the integer box; the speed axis converts rpm to ln-speed steps at the setpoint (exit speed ∝ motor rpm at fixed η); the yaw window is the yaw tolerance plus the aim-equivalent of the lateral position error, atan(posIn / distance); the position along the shooting line is probed separately (`alongRange`: the mouth moves along the line, shot and aim kept, rect-hit and entry rule per probe) and its margin is min(minus, plus) / posIn. `margin = min(box, along)`. Reported: `limitingAxis` / `limitingSide` (the error to improve first), per-axis margins, the position tolerance the shot allows (lateral ±, along −a / +b), `lowerBound` (the view edge or a probe cap ended the search: the margin is at least this), `cappedBy` (internal verdict: not shown, §7 item 6), `mode` (`coarse` = a 1° preview, shown as "preview") and `bestSetpoint` (the most forgiving cell of the same grid for these tolerances; report only, the aim and the hood's own pick are not changed). Presets Dialed / Typical / Rough are only starting values (2σ of the old precision presets, position 1 in) and are labelled a guess; "use calibration spread" fills the rpm tolerance from the calibration. No verdict is shown: the badge reads "m× margin" (one neutral style; "out of reach" when the margin is null; hidden without a tolerance); the reason line, the motors table (Hit rate and Verdict columns hidden), the export (no verdict column) and the About text carry no verdict, and the precision control is hidden. Show the math keeps the hit rate under "6 · Hit rate (old scatter model, for reference)". Maths and decisions: `process_docs/issue-7/design.md` (not in git).
- **Done:** the margin map over the field (#15), see §14. The tolerance model above replaces §12's "yaw range as position tolerance (#7)" plan.

## 14. Additions 2026-11 (Phases 2–4)

Same rule as §13: opt-in or default to earlier behaviour. No verdict is shown anywhere (§7.6); `verdict` and `hitRate` stay in the engine output and in the cells of the margin scan, unused by the UI.

- **Conservative margin (Phase 2 fixes):** the box at scale s covers the index range [c − ceil(s·neg), c + ceil(s·pos)] (extents rounded up) and the reported margin is `sLo`, the largest s the monotone bisection proves, not `sHi`. So margin ≥ 1 guarantees every point of the box scores; the margin can be lower than the true box but never higher. The sideways position tolerance comes from the yaw axis alone; the along-line probe reads the entry rule per probe. `res.tolerance.grid = { thStep, lnStep, yawStep, kA, kY, wY }` echoes the grid steps and index rates the margin used (Show the derivation reads it). Core file `engine-tolerance-core.js` is unchanged since Phase 2.
- **Margin map and footprint (#15):** a "Margin map" toggle in the field toolbar (`ui-margin-map.js`, drawing in `ui-margin-map-draw.js`, canvas overlay in `#mapHost` with pointer-events off). `MarginRunner.run(params, opts)` drives `worker-margin.js` (its own worker, main-thread fallback): mouth positions on passes of 12 then 6 in, full accuracy only (D14), `tolerance.best` forced false, one `MarginCell { x, y, pass, feasible, reason, margin, verdict, limitingAxis, lowerBound, capped, rpmWidthPct, motorRpm }` per spot (infeasible spots carry only x, y, pass, feasible, reason). About 529 spots, 300 evaluated, about 60 s. `ShotFootprint.feasible(mouth, headingDeg, robot, field) -> { ok, reason: '' | 'wall' | 'hive' }`: the robot is a rectangle (default 18 × 18 in, `{ lengthIn, widthIn, mouthForwardIn: 0 }`, mouth at the centre, length along the heading toward the CELL centre) that must stay inside the walls and clear of the HIVE foot bars (capsules) and leg bases (circles); everything above 30 in is ignored. Colour: one ramp (the focus colour), alpha 0.08 to 0.9 over margin 0 to 2×, a dark contour where margin = 1, infeasible spots hatched grey; "colour by" margin or rpm window width (the only mode without a tolerance). The tooltip gives the margin, the limiting axis in words, the rpm window % and the motor rpm, or why the robot does not fit. The upstream verdict heat map button (`#scanBtn`) is hidden once the module loads.
- **Burst (#9):** `E.burstPlan(result, params, { shots, intervalS?, setpointRpm? })` (`engine-burst.js`) returns the motor rpm of each shot, `steadyDeficitPct`, `minIntervalS` (1 ms resolution, null = not even 60 s) and the window / setpoint it was measured against (window of the hood or the scoring window; setpoint = the window centre; single-η model, so after a per-rpm calibration the export rpm can differ slightly). PID: recovery to the set speed at full power; fixed power: relaxation with the same τ and no boost. A dual shooter uses the exit-speed dip (§6). UI: `ui-burst.js` in `#burstHost`: rpm bars for 1–5 shots, an "include burst in margin" switch (config slice `burst` → `cfg.ext.burst`).
- **Burst in the margin (fixed offset):** with `params.tolerance.burstShots = n ≥ 2` the burst's largest speed loss is a fixed offset, not a tolerance: the rect-hit grid is eroded along the speed axis by B = ceil(−ln(1 − speedPct/100) / lnStep) cells (`erodeLow` in `engine-tolerance-burst.js`; a cell stays a hit only if it and the B cells below it hit; below the view counts as a miss) before the summed volume and the box search. The earlier scaling of the deficit by s was optimistic for margin < 1.
- **Burst-aware setpoint (owner decision 6, 2026-11-13):** with the burst included, the engine's setpoint (window centre) lies in the lowest B cells of the eroded run, so the headline margin would be 0. `pick()` therefore keeps the angle and yaw cell and searches only the speed axis for the cell with the largest margin (min of box, along and the cap; ties go to the cell nearest the centre of the shift): `res.tolerance.burstSetpoint = { motorRpm, exitSpeedMps, v, shiftPct, cells, cell, thetaDeg, yawDeg }`, `res.bias.fits`. The headline margin, limiting axis and position tolerance refer to that cell; `res.tolerance.setpoint` stays the engine's. When no cell has a positive margin, `burstSetpoint` is null, `bias.fits` is false and the engine setpoint stays (margin 0). The first shot is fired at `burstSetpoint`, so the later shots stay in the window; the burst panel and the tolerance panel say "setpoint raised by +x %", and the export row centre uses it when `shiftPct > 0` (lo / hi stay the window). Without a burst nothing changes.
- **Custom wheel and motor (#5):** `ui-flywheel.js` in `#flywheelHost` (config slice `flywheelCustom` → `cfg.ext.flywheelCustom`, localStorage `biobuzz-shot-sim.flywheelCustom`). Custom wheel (`flywheel-custom.js`): diameter and either the shaft inertia or mass + rim / disc shape; `applyToParams` returns a copy of the params whose `shooter` carries `wheelDiameterMm` and `inertiaKgM2` (the engine already honours both; no engine change). Custom motor (`motor-custom.js`, engine extension `motorCustom`): `params.motorId = 'custom'` with `params.customMotor = { freeRpm, stallTorqueNm, encoderPPR }` (free rpm = no-load at 12 V, stall torque at 12 V in N·m, counts per motor revolution, default 28); the engine applies its 0.97 factor and the battery voltage as for goBILDA rows. One guarded line in `engine.js` registers it; a missing or invalid `customMotor` falls back to the default motor, and a custom motor equal to yj6000's numbers gives an identical result. Limits: diameter 20–250 mm, inertia 1e-6–0.05 kg·m², mass 5–5000 g, free rpm 10–30000, stall torque 0.001–50 N·m, counts 1–100000. Values are text fields (decimal comma accepted; an invalid entry keeps the last good value and shows a message). The custom motor never appears in the motors table.
- **Design help:** the all-goBILDA motors table of §8, folded (closed by default) under "Design help" (`#designHelp`; ids unchanged). Columns: free speed, motor rpm needed, % of free speed, gear-up for 80 %, recovery (the Hit rate and Verdict columns are hidden, §13). A row click selects that motor.
- **Dual-wheel split:** see §6 (issue M2, owner decision 7); not repeated here. Single-wheel outputs are bit-identical to before; dual-wheel dip, recovery, burst and the baseline fixture changed. `npm run crosscheck:motor` compares `E.motorModel` with the independent `oracle_motor.py` (impulse system, RK4 energy draw and recovery). Show the math adds a note when the top wheel stalls (very small top / bottom speed ratio).
- **Show the derivation (#6):** `ui-derive.js` appends a collapsed "Show the derivation" block to the Show the math dialog (hook, no storage). `derive-window.js`, `derive-hood.js`, `derive-margin.js`, `derive-burst.js` and `derive-flight.js` each build sections of rows { what, symbolic form, numbers, result } in the order the code works: ball flight (3 sections, from the export template), scoring window, hood, exit speed → rpm, margin, burst. Each section is built in its own try / catch, so a failing section is skipped and never breaks the dialog. `derive-tex.js` renders a small TeX subset to HTML without a CDN, escaping every character. `derive-latex.js` writes the same sections (except the flight ones, which the template already has) into the `derivation.tex` export, ASCII only; the file compiles with pdflatex (amsmath). Show the math section 6 is kept as "Hit rate (old scatter model, for reference)" by `ui-noverdict.js`.
- **Decisions in force:** 5 no verdicts (roadmap §6) · 6 burst-aware setpoint (above) · 7 dual-wheel split approved, 8 exit offset dropped, 9 shoot on the move (#13) deferred (roadmap §7). Deferred: 2-D export grid.
- **Tests:** `npm run test:all` (all `tests/*.test.mjs`), `npm run crosscheck`, `crosscheck:ext`, `crosscheck:motor`, `oracle:selftest`; browser smoke `tests/smoke/app.smoke.mjs` (Playwright, not part of `test:all`). `npm test` is a quick subset only.
