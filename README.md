# BIOBUZZ Shot Sim

**Try it: https://kaichiyiu.github.io/biobuzz-shot-sim/**

> Fork of [LILRINO71/biobuzz-shot-sim](https://github.com/LILRINO71/biobuzz-shot-sim) by **LILRINO71**, who built the original simulator: physics engine, HIVE geometry, motor model and Python cross-check. This fork adds features on top. See [What's new in this fork](#whats-new-in-this-fork). The original live version is at https://lilrino71.github.io/biobuzz-shot-sim/.

A shot simulator for the **FTC 2026–27 game BIOBUZZ**. Drag your shooter mouth anywhere on the field and pick a goBILDA Yellow Jacket motor and flywheel setup. The sim finds the arc that puts POLLEN or NECTAR into your alliance's upward HIVE CELL and gives you the numbers to take to the robot:

- **Aim, launch angle, launch speed and motor rpm**, each as a **scoring window**: the range that still scores when the other two are exact.
- **Tolerance margin.** Enter how far off your robot can be (± aim, ± launch angle, ± motor rpm, ± position). The sim shows how many times those errors fit inside the scoring region (**1.5× margin** means you could be 50% sloppier; 1.0× means your limits just fit), which error runs out first, and the most forgiving setting for your accuracy.
- **Margin map** of the whole field, so you can see where your robot's accuracy is enough.

The sim gives no pass/fail verdict. You judge from the scoring ranges and the margin against your own measured accuracy.

![Margin map: the darker the blue, the more margin; the dark line is where your limits just fit; hatched cells are spots where the robot does not fit](docs/margin-map.png)

## What's new in this fork

**2026-10**

- **Metric / imperial toggle** ([#16](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/16)): in, ft/s, oz or cm, m/s, g. Saved between visits; `?units=` in the URL overrides it.
- **Shooter mouth placed directly in field coordinates** ([#1](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/1)): pick which corner is (0,0) (`?origin=`). The sim reports the heading to point the mouth.
- **New results panel** ([#18](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/18)): Robot config (folded) · Current shot · Required arc (mouth yaw, launch angle, launch speed + rpm, scoring window) · Motor & flywheel · Reference data (folded).
- **Rectangular scoring window** ([#3](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/3)): the yaw / angle / speed ranges assume the parallel-sided part of the CELL mouth, so they mean the same thing at every yaw.
- **Hood setting** ([#2](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/2)): *Adjustable* (default 45–80°) picks the angle with the widest rpm window; *Fixed* uses the launch angle you enter and plots min / max rpm against distance. The advised aim is the centre of the scoring window. Shows how the window shrinks for a ±1° angle error.

**2026-11**

*Decide where to shoot*
- **Tolerance margin, no verdicts** ([#7](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/7), [#8](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/8)): enter ± limits for aim, launch angle, motor rpm and position. The sim reports the margin as a plain number ("1.5× margin"), the error to improve first, the position error the shot allows, and the most forgiving setting. The old hit-rate percentage and the POSSIBLE / NOT CONSISTENT / WON'T WORK verdicts are gone from the screen and the exports.
- **Margin map** ([#15](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/15)): colours the field by margin (or by rpm window width) for your current settings. Spots where an 18 × 18 in robot cannot stand (against a wall or HIVE foot bar) are hatched. Hover for the margin and the limiting error.
- **Burst fire** ([#9](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/9)): motor rpm of shots 1–5 against the scoring window, and the shortest shot interval that keeps every shot inside it. Optionally the margin includes the speed lost by the later shots, and the recommended setpoint is raised so the whole burst stays in the window (the export table follows).

*Numbers you can put on the robot*
- **Export table, Java solver, LaTeX derivation** ([#4](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/4)): a distance-keyed table (CSV, JSON or Java arrays) with hood angle, exit speed, motor rpm window, ticks per second, time of flight, bearing range and margin; an on-robot `ShotSolver.java` that integrates the same flight model; and a `.tex` derivation of the model.
- **η calibration** ([#11](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/11)): shoot about 15 balls, enter the motor rpm and landing distance of each, and the tool fits your exit efficiency. See the [calibration guide](docs/calibration-guide.md).
- **Save and share** ([#14](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/14)): one config file (download / import), a share link, and automatic saving between visits.

*Shot and hardware options*
- **Spin direction** ([#10](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/10)): backspin (wheel below) or topspin (wheel above) for a single-wheel shooter.
- **Entry rule** ([#12](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/12)): count any entry, only descending entries, or entries under a maximum speed. Entry angle and speed are always shown.
- **Custom wheel and custom motor** ([#5](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/5)): your own wheel diameter and inertia (or mass and rim / disc shape), and any motor from free rpm, stall torque and encoder counts per revolution. **Design help** (folded) lists every goBILDA motor for the current spot with the gear-up each would need.
- **Dual-wheel energy split:** for top + bottom wheels, the speed each wheel loses per shot now follows the impulse each wheel gives the ball (both wheels dip). Dual-wheel dip, recovery and burst numbers changed slightly; single-wheel numbers are unchanged.

*Explain it*
- **Show the derivation** ([#6](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/6)): inside *Show the math*, a folded block that derives the scoring window, hood choice, exit speed and rpm, margin and burst with your numbers plugged in, plus the ball-flight equations. The `.tex` export includes it.

**Planned** (see [Issues](https://github.com/kaichiyiu/biobuzz-shot-sim/issues)): shoot on the move ([#13](https://github.com/kaichiyiu/biobuzz-shot-sim/issues/13)) is deferred until teams ask for it; the export table already carries time of flight, so robot code can do the usual lead correction. A 2-D export grid (several bearings per distance) is deferred too.

## Features

- **Shooter mouth anywhere:** drag or click on a to-scale top view of the field (141 in between walls), or type x / y. Coordinates start at a field corner you choose (default: red alliance, audience side), so the whole field runs 0–141 in (0–358 cm). The aim is solved turret-style and the sim tells you which heading to point the mouth.
- **Every goBILDA 5203 Yellow Jacket motor** (8 mm REX shaft), 6000 rpm down to 30 rpm, or a **custom motor** from two numbers. *Design help* lists each goBILDA motor for the current spot, with the gear-up it would need.
- **Shooter setups:** one wheel + hood, or top + bottom wheels with adjustable backspin. Also adjustable: goBILDA wheel (diameter and mass) or a custom wheel, wheels per shaft, a goBILDA steel flywheel, gearing, 1 or 2 motors, time between shots and exit efficiency (η). Single-wheel shooters can use topspin.
- **PID vs fixed power, and battery voltage:** PID holds speed and recovers at full power after each shot; fixed power drifts with the battery and creeps back. Battery voltage sets the real top speed for both.
- **The required arc:** launch angle, exit speed, aim, apex, time to the CELL, entry angle and speed, and the scoring window (yaw, launch angle, speed and the motor rpm range), plus a side view and a 3-D view drawn to scale.
- **Tolerance margin:** your ± limits in, a margin out, with the limiting error, the position you can tolerate and the most forgiving setting.
- **Margin map:** the whole field coloured by margin, with robot-footprint limits.
- **Burst fire:** rpm of each shot in a burst against the window, and the shortest interval that keeps them all in.
- **Export and calibration:** the distance table, the Java solver, the LaTeX derivation, and the η calibration from landing tests.
- **Show the math / Show the derivation:** one button opens every formula for the current spot with the numbers plugged in, from exit speed to wheel rpm, motor headroom, flywheel dip and recovery, ball flight and the margin, plus a folded step-by-step derivation.
- **TIP button:** the upward CELL flips sides after every TIP, just like in a match.
- **Warnings:** the mouth sitting on a HIVE frame leg, or a tall shooter sitting under a HIVE that can swing down onto it.
- **Config:** download, import or share your whole setup as a link.
- Light and dark themes. Physics runs in Web Workers, with a main-thread fallback.

![Dark theme](docs/dark.png)

## How the model works

**Ball flight.** Each shot is integrated with RK4 (2.5 ms steps) in the vertical plane of the launch heading. The model includes quadratic air drag (C_D = 0.45) and backspin lift (C_L = 0.20 · min(spin ratio, 1)); with topspin the lift points down. Both values are measured for 26-hole pickleball-style balls, which is what POLLEN (2.80 in, 24.9 g) and NECTAR (3.62 in, 41.3 g) are.

**HIVE geometry.** Each CELL is a pentagonal prism, 20 × 14 in and 12.04 in deep, on a HIVE arm tilted 30° around a pivot 43.95 in up. The geometry reproduces the manual's published mouth heights (53.5 in lip, 65.6 in top). A shot only counts if the ball passes cleanly through the open end. Touching the rim, the roof, the frame legs, the arm bar, another CELL, a wall or the floor is a miss, and nothing bounces in. The *entry rule* setting can also require a descending entry or a maximum entry speed, because no one has measured what a real CELL does with a fast flat shot.

**Scoring window.** The sim searches a trajectory table for scoring shots and takes the parallel-sided part of the mouth (20 × 7.6 in) as a rectangle. The window is the range of launch angle, speed and yaw that scores while the other two are exactly as set. A robot is off in all three at once, so the usable tolerance is smaller than any single range. That is what the margin measures.

**Tolerance margin.** You enter bounded errors (no distribution): ± aim, ± launch angle, ± motor rpm, ± position. The sim finds the largest box around the setpoint, with sides in proportion to those limits, in which every shot scores. The margin is the scale of that box: 1.0× means your stated errors just fit, 2× means twice as large still fit. Details:
- The motor rpm limit becomes a speed step at the setpoint (exit speed is proportional to motor rpm at a fixed η). Sideways position error counts as aim error; error along the shot line is checked by sliding the mouth along it.
- The result is conservative: grid cells are rounded outward, so a margin of 1.0× means every point of the box scores. Margins are capped at 4× ("at least 4×").
- The most forgiving setting is the shot of the same grid with the largest margin for your limits. It is a suggestion; the advised aim does not change.
- Coarse previews are labelled "preview"; the margin map, the export and everything you act on use full accuracy.
- The old hit-rate model (random Gaussian scatter from the three precision presets) is still in the engine and in *Show the math*, marked "for reference". Nothing on screen depends on it.

**Motor and flywheel.**
- Exit speed is η × wheel surface speed: η = 0.45 for a hooded single wheel, 0.90 × the average for two wheels. Calibration replaces these defaults with your measured η.
- Motor top speed is the listed free speed × 0.97 (goBILDA tests the 1:1 motor at 5,800 of 6,000 rpm) × battery voltage ÷ 12 V. Velocity PID can push the motor up to the battery voltage but never beyond it, so PID doesn't raise this ceiling.
- Flywheel inertia is wheels × wheel inertia + an optional goBILDA steel flywheel (published inertia) + hubs, or your custom value.
- Each shot drains 2 × the ball's kinetic energy (linear + spin) from the flywheel. With two wheels the ball gets an impulse from each wheel; the energy each wheel loses follows from those impulses (the faster bottom wheel gives more with backspin), both wheels dip, and the next ball's speed follows the dip of both. The top wheel is assumed to have the same inertia as the bottom one.
- With PID, recovery follows the motor's torque-speed line at full power; with fixed power it relaxes back with the same time constant but no boost, and speed also drifts with a 1.2 V battery swing.
- **Burst.** Each later shot leaves at the speed the flywheel has recovered to. The sim lists the rpm of shots 1–5 against the window and the shortest interval that keeps all of them inside. When the burst is included in the margin, its speed loss is a fixed offset on the low side of the box (not scaled with your tolerances), and the first shot is aimed faster than the window centre so that the last shot is still inside.

Main assumptions: C_D and C_L come from pickleball studies; exit efficiency is adjustable because real hooded shooters measure 0.30–0.45 (calibrate yours); wheel inertias are estimates (±25%); field tolerances are ±1 in; the margin presets (Dialed, Typical, Rough) are only starting guesses, so enter your own measured limits.

## Run it

Use the live page above, or open `dist/preview.html` (or `docs/index.html`) in a browser. No install and no server needed.

```bash
npm run build                             # rebuild dist/ and docs/index.html from src/ and data/
npm run test:all                          # all unit tests: node --test tests/*.test.mjs (about 90 s; add --test-concurrency=4 on a slow machine)
npm test                                  # quick subset: engine, units, rect window, hood, backcompat
npm run crosscheck                        # engine vs. independent Python oracle (3,300 shots)
npm run crosscheck:ext                    # mouth frame, rect window, spin, entry rule and hood vs. oracle_ext.py
npm run crosscheck:motor                  # flywheel / motor model (single and dual wheel) vs. oracle_motor.py
npm run oracle:selftest                   # the oracle's own checks
node tools/perf.mjs                       # timing baseline for evaluate()
```

Requires Node 18+. The cross-checks need Python 3, and numpy for `crosscheck` and `crosscheck:ext` (`crosscheck:motor` uses only the standard library). The browser smoke test `tests/smoke/app.smoke.mjs <built.html>` needs Playwright.

**Cross-check.** `tests/crosscheck/oracle.py` is a separate Python implementation of the same geometry and physics. It uses 0.5 ms steps and checks for collisions everywhere, with no shortcuts. `compare.mjs` fires 3,300 shots across 22 situations: both alliances, both tilt states, both balls, walls, corners, under the pivot and both shooter types. The engine and oracle agree on **99.7%** of shots. Every disagreement is a boundary shot that flips when angle changes by 0.25° or speed by 0.5%. `oracle_motor.py` re-derives the flywheel energy split and recovery from the physics and agrees with the engine to about 1e-12.

## Layout

```
data/motors.json        goBILDA 5203 Yellow Jacket specs (11 ratios)
data/field.json         field, HIVE, CELL and frame geometry
data/shooter.json       wheels, flywheel presets, model constants, precision presets
src/engine.js           physics, hit test, search, motor model (no DOM; works in Node, a worker or the page)
src/engine-*.js         engine extensions: rect window, hood, sweep, entry rule, tolerance margin, burst, export rows
src/dual-split.js       dual-wheel energy split
src/motor-custom.js     custom motor;  src/flywheel-custom.js  custom wheel
src/worker*.js          Web Workers (evaluation, export sweep, margin map)
src/units.js            display units (metric / imperial) format + parse layer
src/app.js              UI: field, side view, 3-D view (three.js r128), readouts
src/ui-*.js             results, window, hood, spin, entry, tolerance, burst, flywheel, margin map, export, calibration, config, derivation
src/calib-*.js          eta calibration: plan, fit, CSV, video angle, checks
src/export-*.js         export table, Java solver, test vectors, LaTeX
src/derive-*.js         Show the derivation (sections and the TeX renderer)
src/footprint.js        robot-footprint check for the margin map
src/config-*.js         config file, share link and saved settings
src/templates/          ShotSolver.java and derivation.tex templates
src/styles.css, src/panel.css, src/ext.css, src/markup.html
tools/build.mjs         builds dist/biobuzz-shot-sim.html (single file), dist/preview.html and docs/index.html (GitHub Pages)
tools/perf.mjs          timing baseline
tests/                  node tests, browser smoke test, Python oracles and cross-checks
docs/                   calibration guide and screenshots
SPEC.md                 full build spec, including decisions made after research
```

## Credits

- **Original author:** [LILRINO71](https://github.com/LILRINO71). The original design, physics and validation are their work ([upstream repo](https://github.com/LILRINO71/biobuzz-shot-sim)).
- **Fork maintainer:** [kaichiyiu](https://github.com/kaichiyiu).
- Development of the 2026-11 features assisted by Claude (Anthropic).
- Field geometry cross-checked against the official BIOBUZZ field CAD (STEP) from *FIRST*.

Released under the MIT License. The original copyright notice is kept in [LICENSE](LICENSE), as the license requires.

## Sources

- *FIRST* Tech Challenge 2026–2027 Competition Manual V1: §9.6 HIVE, §9.8 Scoring Elements, §10.3 setup, R105 sizing. [ftc-resources.firstinspires.org/ftc/game/manual](https://ftc-resources.firstinspires.org/ftc/game/manual)
- BIOBUZZ Event Field Setup Guide (starting tilt, HIVE placement) and the [FTC field coordinate system docs](https://ftc-docs.firstinspires.org/)
- AndyMark [BIOBUZZ Scoring Elements](https://andymark.com/products/biobuzz-scoring-elements) (am-5851 POLLEN, am-5852 NECTAR) and the am-0481 perimeter
- goBILDA [5203 Series Yellow Jacket motors](https://www.gobilda.com/yellow-jacket-planetary-gear-motors) and wheel product pages
- C. Lindsey, *The Physics of Pickleball Aerodynamics* (Tennis Warehouse University), and D. G. Steyn et al., [arXiv:2501.00163](https://arxiv.org/abs/2501.00163), for drag and lift coefficients

Unofficial student project. Not affiliated with or endorsed by *FIRST*, goBILDA or AndyMark. BIOBUZZ is a trademark of *FIRST*.
