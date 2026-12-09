# Aether Castle Skyport

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![raylib](https://img.shields.io/badge/raylib%20%28pyray%29-6.0.1-black)
![NumPy](https://img.shields.io/badge/NumPy-2.3.5-013243?logo=numpy&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

An interactive 3D diorama of a floating castle island: a skyship circles the island on a spline route, a giant banner flaps in the wind, and a flock of wyverns scatters when the ship flies through it. Three separate simulations run in one game loop and react to each other in real time.

Built with **Python, raylib (`pyray`) and NumPy** as the final project for the *Computer Animation* course (5th semester). All animation and simulation math is written in Python and NumPy, without a physics engine. raylib is only used for the window, input, camera and drawing.

![The diorama: the skyship on its spline route, the banner on the north tower and the wyvern flock](docs/images/hero.png)

## Highlights

- **Spline-driven skyship.** A closed 3D Catmull-Rom route through 11 waypoints, re-parameterised by arc length so the ship moves at an even speed. A parabolic ease profile makes it accelerate out of the dock and slow down to a stop when it returns.
- **Cloth banner.** A 14 × 20 particle banner simulated with Verlet integration and distance constraints. Wind is applied per triangle, and the ship adds its own gust when it passes.
- **Boids flock.** 50 wyverns follow cohesion, separation and alignment in 3D. They steer around the castle towers and flee from the moving ship.
- **Two-way coupling.** The ship pushes the flock away, and wyverns in front of the ship slow it down. Each interaction can be switched off live (`F1`–`F3`) to compare its effect.
- **Measured, not guessed.** Every module shows its own metrics on screen, a CSV recorder logs runs, and a headless check (`python main.py --cek`) tests the integration without opening a window.

## My Role

I'm [Faris](https://github.com/farismlna). In this three-person team I built:

- **Module A, the skyship** ([`mod_a_skyship.py`](mod_a_skyship.py)): the closed Catmull-Rom route, the arc-length table, the ease profile, the facing direction from the curve tangent, the flock-driven slowdown, the standalone test harness, and drawing the ship from a GLB model with a primitive fallback.
- **The shared game loop** ([`main.py`](main.py)): one clamped `dt` for every module, the update order between modules, the `F1`–`F3` interaction switches, the global wind, the combined HUD, the help screen, the CSV recorder and the headless integration check.
- **The README and the code attribution table.**

The banner, the flock and the static world were built by my teammate Nando (see [Team](#team)).

## How the Skyship Moves

The ship is **kinematic**: no forces are simulated. Each frame its position is read straight off the curve, and the only thing that changes over time is how far along the route it is.

```text
dt ──> tau (lap time, 0..1) ──ease──> s (distance, 0..1) ──arc-length table──> t (curve parameter, 0..11)
                                                                                  │
                                                       position = CatmullRom(t) ──┤
                                                       facing   = tangent(t)   ───┘
```

| Step | What it does |
| :--- | :--- |
| **Closed Catmull-Rom** | The route passes through all 11 waypoints. Neighbour indices wrap around (mod 11), so 11 points give 11 segments and the loop closes smoothly without ghost points. |
| **Arc-length table** | A uniform step in `t` does not give a uniform speed, because the segments have different lengths. At start-up the curve is sampled at 60 points per segment (661 samples, 300.41 m in total) into a `(t, s)` table. Each frame `t` is looked up from the wanted distance `s` with linear interpolation. |
| **Parabolic ease** | One lap is 50 s: constant acceleration for the first 30 %, constant speed in the middle, constant deceleration for the last 30 %. The ship is at the dock with zero speed at both ends of the lap, so it stops there without any special-case code. |
| **Facing** | `forward` is the normalised curve tangent, not the velocity, so the ship still knows which way to face while it is stopped at the dock. `right` and `up` follow from cross products. |
| **Flock slowdown** | The number of wyverns in a cone ahead of the ship sets a target speed scale (down to 0.5). A 1 s low-pass filter eases the scale toward the target, and the scale changes how fast `tau` advances, so the ease profile stays intact. |
| **GLB skin** | The ship model is drawn with a 4 × 4 matrix built from the ship's `right`, `up` and `forward` axes and its position. The model only changes how the ship looks. If the file is missing, the ship is drawn from raylib primitives on exactly the same path. |

The chart below is one lap simulated headless at `dt = 1/60` s. With the arc-length table the cruise speed stays between 8.53 and 8.64 m/s. With a uniform `t` (press `T`) it swings between 6.91 and 13.08 m/s over the same route. Without the ease (press `E`) the speed is flat at about 6 m/s, the lap average.

![Skyship speed over one lap: arc-length versus uniform t, with and without ease](docs/images/skyship-speed.svg)

## Module Interactions

Modules never import each other. Only `main.py` imports them and passes one module's output to the next as plain function arguments (exported state is copied, so a module cannot change another module's state).

| Key | Direction | Data | Effect |
| :---: | :---: | :--- | :--- |
| `F2` | A → D | Ship position | The flock steers away from the ship within its flee radius |
| `F3` | D → A | Wyverns in a cone ahead of the ship | The ship's speed scale eases down, never below 0.5 |
| `F1` | A → C | Ship position and velocity | An extra gust around the banner when the ship passes |

A switched-off interaction is sent as `None` (or `0` wyverns for D → A), so the modules don't know the switches exist.

**Update order per frame.** `main.py` clamps `dt = min(frame_time, 1/30)` so that a stalled frame cannot blow up the Verlet cloth, then runs:

1. `flock.hitung_di_depan(ship)`: count wyverns ahead, using the flock from the previous frame (D → A).
2. `ship.update(dt, n_ahead)`.
3. `flock.update(dt, ship)`: uses the ship's new position (A → D).
4. `banner.update(dt, global_wind, ship)`: uses the ship's new position (A → C).

Reading the flock from the previous frame is what breaks the A ↔ D loop.

### A/B measurements

Each interaction was switched off in turn and measured headless for 120 s of simulation (`dt = 1/60` s, same start state for every column, commit `6836ff9`). Distances are from the ship's centre to the nearest wyvern.

| Measure | All on | All off | F1 off | F2 off | F3 off |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Nearest wyvern to ship | 16.35 m | 1.04 m | 16.35 m | 0.51 m | 8.13 m |
| Frames with a wyvern < 4.5 m from the ship | 0 | 166 | 0 | 253 | 0 |
| Minimum ship speed scale (D → A) | 0.51 | 1.00 | 0.51 | 0.50 | 1.00 |
| Maximum ship gust at the banner (A → C) | 8.07 m/s | 0 | 0 | 7.98 m/s | 8.03 m/s |
| Maximum banner tip speed | 3.95 m/s | 2.96 m/s | 2.96 m/s | 3.74 m/s | 4.17 m/s |
| Minimum flock polarisation (s 10–120) | 0.19 | 0.84 | 0.19 | 0.84 | 0.36 |
| Cloth / flock resets | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

Without `F2` the flock no longer avoids the ship, so wyverns spend 253 frames inside its 4.5 m radius. Without `F3` the ship never slows down (scale stays 1.00). `F1` only affects the banner: the ship gust drops to 0 and the tip speed falls from 3.95 to 2.96 m/s.

### Performance

At commit `43f1d66`, two 120 s runs of the full app on an HP Victus 15 (Core i5-12450H, RTX 3050 Laptop GPU) at 1280 × 720 averaged **59.79 FPS** and **59.48 FPS**, with zero cloth or flock resets. These runs were made before the ship was drawn from the GLB model and have not been repeated since.

## Running Locally

Requires Python 3.13.

```bash
git clone https://github.com/farismlna/aether-castle-skyport.git
cd aether-castle-skyport
```

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
python main.py                        # the full diorama in a 1280 x 720 window
python main.py --cek                  # 30 s headless integration check, all interactions on
python main.py --cek F1 W             # F1 off and strong wind: ship gust at the banner must be 0
```

Each module also runs on its own with a test harness:

```bash
python mod_a_skyship.py               # hold N for a fake flock ahead of the ship (tests D -> A)
python mod_c_cloth.py                 # banner with a fake ship
python mod_d_boids.py                 # left-click to start a fake ship pass
python world_scene.py                 # the static world
python world_scene.py --primitives    # the primitive fallback world
```

Press `L` in `main.py` to start or stop recording metrics to `logs/run_<date>_<time>.csv`.

![In-app view with the per-module HUD panels](docs/images/in-app-hud.png)

The on-screen labels are in Indonesian, the course language.

## Controls

Press `H` in the app for the same list.

| Key | Action | Scope |
| :--- | :--- | :--- |
| `H` | Help | Global |
| `P` / `R` | Pause / reset | Global |
| `←` `→` | Orbit the camera | Global |
| `W` | Strong wind on/off | Global |
| `L` | Start / stop CSV recording | Global |
| `F1` / `F2` / `F3` | A → C / A → D / D → A interaction on/off | Global |
| `T` | Arc-length ↔ uniform `t` | Skyship |
| `E` | Ease on/off | Skyship |
| `[` `]` | Slower / faster lap | Skyship |
| `M` | Verlet ↔ mass-spring | Banner |
| `B` | Bending springs on/off | Banner |
| `+` `-` | Verlet iterations | Banner |
| `1` `2` `3` | Cohesion / separation / alignment on/off | Flock |

## Project Structure

```text
aether-castle-skyport/
├── main.py              # shared game loop: one dt, global wind, keys, HUD, CSV (L), F1-F3
├── mod_a_skyship.py     # Module A: skyship on a closed Catmull-Rom route
├── mod_c_cloth.py       # Module C: Verlet cloth banner
├── mod_d_boids.py       # Module D: wyvern flock (boids)
├── world_scene.py       # static world, landmarks and orbit camera
├── assets/              # GLB models of the world and the skyship
├── docs/images/         # README images
├── reference/dosen/     # the lecturer's lab code the modules build on, unchanged
└── requirements.txt
```

Code comments and identifiers are in Indonesian. Labels in the code mark where each block came from (see [Code Attribution](#code-attribution)).

## Team

| Member | GitHub | Built |
| :--- | :--- | :--- |
| Faris | [@farismlna](https://github.com/farismlna) | Module A (skyship), the `main.py` game loop, interaction switches, HUD and CSV recorder, README and attribution |
| Nando | [@Nand-o](https://github.com/Nand-o) | Module C (banner), Module D (flock), the static world, `main.py` fixes (world landmarks for the flock, frame pacing, HUD text), the report, slides and demo video |
| Abdul | [@abdlhkm404](https://github.com/abdlhkm404) | Team member. Module D was reassigned to Nando. |

The team repository, with the full commit history and pull requests, is [Nand-o/aether-castle-skyport](https://github.com/Nand-o/aether-castle-skyport).

## Code Attribution

Each block in the code carries a label that shows where it came from:

| Label | Meaning |
| :--- | :--- |
| `[DOSEN]` | From the lecturer's lab code, unchanged or barely changed |
| `[KAMI]` | Written by the team |
| `[AI]` | Written or revised with an AI assistant |

"Adapted" means a team member rewrote or retyped the code after understanding it, rather than writing it from scratch. Copies of the lecturer's lab code are in [`reference/dosen/`](reference/dosen/).

| Part | Source | What we did |
| :--- | :--- | :--- |
| `mod_a_skyship.py`: `MCR`, `catmull_rom`, `ease_sinus`, `ease_parabola` | `catmull_rom_p7.py` `[DOSEN]` | Unchanged. The one-segment formula also works on 3D points. |
| `mod_a_skyship.py`: `bangun_tabel`, `t_dari_s`, `v3` | `catmull_rom_p7.py` `[DOSEN]` | Faris: `t` runs 0…n for a closed route, and `V()` returns an `rl.Vector3`. |
| `mod_a_skyship.py`: `WAYPOINTS`, `_segmen`, `titik_jalur`, `tangen_jalur`, `balik_ease` | AI prototype (Claude) `[AI]` | Faris (adapted): the 11-point route, the closed 3D path, facing from the curve derivative, and the inverse ease through the table. |
| `mod_a_skyship.py`: `Skyship` class | Lab game-loop pattern + AI prototype (Claude) `[DOSEN]` + `[AI]` | Faris (adapted): the dock ease, D → A with a 1 s low-pass, `T`/`E` toggles without jumps, `[` `]`, metrics, export and ship drawing. |
| `mod_a_skyship.py`: `muat_model_kapal`, `matriks_kapal`, the GLB path in `render_3d` | AI assistance `[AI]` | Faris (adapted): the GLB only changes the ship's look, the model matrix comes from Module A's ship axes, and primitives are the fallback. |
| `mod_a_skyship.py`: `main()` harness | `main()` in `catmull_rom_p7.py` `[DOSEN]` → `[AI]` | Faris (adapted): a 3D harness with one `dt`, orbit camera, HUD, `H` help and the fake flock on `N`. |
| `main.py`: `angin_global` | `wind_at()` in `cloth_p16.py` `[DOSEN]` → `[AI]` | Faris: kept the sin(1.3 t) pulse, turned the wind toward −X, and `W` switches 6 ↔ 9 m/s. |
| `main.py`: `langkah`, `potong_dt`, `impor_opsional`, `cek_tanpa_jendela` | Lab loop pattern + AI prototype (Claude) `[DOSEN]` + `[AI]` | Faris (adapted): the A → D → C order, `F1`–`F3`, `dt` clamped to 1/30 s, and optional Module D and world. |
| `main.py`: `KameraCadangan`, HUD, help, `PencatatCSV` | Lab orbit camera + AI prototype (Claude) `[DOSEN]` + `[AI]` | Faris (adapted): HUD panels per module, the `H` screen, and a 9-column CSV. |
| `main.py`: `buat_modul`, its use in `cek_tanpa_jendela` and `main`, `FPS_TARGET` and frame pacing | Codex `[AI]` | Owned by Nando. Landmarks are passed in at start, reset and in the headless check. A Python timer paces frames at 60 FPS. |
| `main.py`: spring-mode text and extra A and C lines in `isi_hud`, `tambahan_hud_d`, simulation clock in `teks_status` | Claude `[AI]` | Applied by Nando. Extra on-screen values for each module and the simulation clock. |
| `mod_d_boids.py`: `aturan` key in `get_metrics` | Claude `[AI]` | Applied by Nando after Faris's review: `Flock` reports the state of keys 1–3 itself. |
| `mod_c_cloth.py` | `cloth_p16.py`, AI help in labelled blocks | Nando: 14 × 20 banner, ship gust, Verlet substeps and iterations, two-sided rendering. |
| `mod_c_cloth.py`: `wind_ship` | Team prototype formula `[KAMI]`, typed with AI help (Claude) `[AI]` | Nando: the A → C interaction, an extra gust per triangle near the banner. |
| `mod_d_boids.py`: `limit`, `steer_to`, `neighbors`, `rules_numpy`, `polarization`, `nearest_dist` | `boids_p18.py` `[DOSEN]` | The original functions, applied to (N, 3) arrays. |
| `mod_d_boids.py`: parameters, `wall_force`, `flee`, `step`, `spawn`, `Flock` | `boids_p18.py` `[DOSEN]`, adapted by Codex `[AI]` | Owned by Nando. 3D flight bounds, semi-implicit Euler with a speed clamp, tower and ship avoidance, the F3 cone count, export and metrics. |
| `mod_d_boids.py`: `v3`, `titik_wyvern`, `draw_boid`, camera, fixtures, `kapal_tiruan`, HUD, help, `main` | P18 harness pattern, P16 orbit, Codex implementation `[AI]` | Owned by Nando. A standalone test with tower proxies and a fake ship. |
| `world_scene.py` | Team brief, camera example from `cloth_p16.py`, AI help in labelled blocks | Nando chose the world design and the GLB for the static scene. The code provides landmarks, the orbit camera, the GLB path and the primitive fallback. |
| `world_scene.py`: `MENARA`, `SPIRE_PROXY`, keep and pole proxy constants | World landmarks, revised by Codex `[AI]` | Owned by Nando. Collision proxies sized to each building's footprint. |
| `assets/skyport_world.glb` | Blender export with AI assistance, from the team brief and visual references | Geometry and textures of the static world. |
| `assets/hero_skyship.glb` | Blender export with AI assistance, from the team brief and visual references | Geometry and textures of the ship. Pivot at the ship's centre, bow toward −Z, 7 m wingspan. |

The lecturer allowed GLB assets for the static scenery. Grading focused on the animation and simulation algorithms, which are all in the Python modules.

## References

- Parent, R. (2012). *Computer Animation: Algorithms and Techniques* (3rd ed.). Morgan Kaufmann.
- Reynolds, C. W. (1987). Flocks, herds and schools: A distributed behavioral model. *SIGGRAPH '87*.
- Provot, X. (1995). Deformation constraints in a mass-spring model to describe rigid cloth behavior. *Graphics Interface '95*.
- Jakobsen, T. (2001). Advanced character physics. *GDC*.
- Computer Animation lab code by Med Irzal: `catmull_rom_p7.py`, `spring_mass_p15.py`, `cloth_p16.py`, `particles_p17.py` and `boids_p18.py`, in [`reference/dosen/`](reference/dosen/).
