# DFE_05 – AGV transport solution (basic module)

Digital Factory project work 2026, Politecnico di Milano. Variant DFE_05.

Robot 1 loads the 10 parts from conveyor B1 into a tray on an AGV. The AGV drives the tray to the box, where Robot 2 places the parts into the box in a 2 × 5 grid. The AGV then drives back to its start. The cycle runs on its own: no manual intervention, and B1, the box and the grid are not moved.

## Run it

Open this link in a browser and press **Play** (▶):

https://digital-factory.io/vebjs/?inputscene=https://bakirm23.github.io/DFE_05_AGV/DFE_05&repoMod3d=https://bakirm23.github.io/DFE_05_AGV/models/

The whole cycle takes about 220 s at speed x1. If an old version appears, reload with the browser cache disabled.

## Replicate it from the spreadsheet

1. Open `DFE_05.xlsm` and enable macros.
2. Press **Export Scene JSON** to create `DFE_05.json`, and **Export Animation JSON** to create `DFE_05_anim.json`.
3. Put these two files, `DFE_05_env.json` and the `models/` folder on a web host such as GitHub Pages.
4. Open VEB.js with `?inputscene=<host>/DFE_05&repoMod3d=<host>/models/`.

## Files

| File | Content |
|---|---|
| `DFE_05.xlsm` | Spreadsheet model: assets, placements, physics properties and StateCharts |
| `DFE_05.json` | Scene, exported from the spreadsheet |
| `DFE_05_anim.json` | Animation: `start` event to robot 1 at 1 s, end marker at 300 s |
| `DFE_05_env.json` | Environment (gravity, lights) |
| `DFE_05_final_state.json` | Scene saved from VEB.js at the end of the run (final part positions) |
| `models/` | 3D models (.glb) |

## Control logic (StateCharts)

| StateChart | Role |
|---|---|
| `PP_SC` (robot 1) | Picks each part on B1 and places it in tray pocket 1–10. After each pick it sends `B1adv` to the conveyor. After part 10 it sends `trayFull` to the AGV. |
| `B1_SC` (conveyor) | `idle` ↔ `advance`. Starts on `B1adv` and stops on `partAtSensor`, or on `B1stop` after 3.5 s as a safety timeout. |
| `B1_Sensor_SC` (light barrier) | `Idle` → `Detecting` when a part breaks the beam. It then sends `partAtSensor` to B1. |
| `AGV_SC` | Clamps the tray, drives L1 → turn → L2 → turn → L3 to the box, sends `agvAtBox` to robot 2, waits for `trayEmpty`, then drives the same route back and releases the clamp. |
| `PP2_SC` (robot 2) | Waits for `agvAtBox`, moves the 10 parts from the tray into the box, then sends `trayEmpty` to the AGV. |

## Results (recorded run)

| Event | Time |
|---|---|
| AGV leaves the loading station | 81.3 s |
| AGV parks at the box | 102.3 s |
| Last part placed in the box | 192.2 s |
| AGV back at the loading station | 217.4 s |

All 10 parts were delivered. Their mean placement error against the target grid positions was 0.7 mm, with a maximum of 3.2 mm (from `DFE_05_final_state.json`).

## Credits and licences

- **AGV model:** "Industrial - 3D AGV & Trolley - Omrom" by Cels (@nguyenngockhanh.nnk) on Sketchfab, licensed under CC BY 4.0: https://sketchfab.com/3d-models/industrial-3d-agv-trolley-omrom-9f5e1d24a7654c3d85394a5b5a9594e4. Modified: the transported load was removed in Blender (`AGV_HD1500.glb`). The model was then rescaled and reoriented, and a tray clamp (two jaw fingers) and a status light were added (`AGV.glb`).
- **Course models and template files:** Digital Factory course, Politecnico di Milano (M. Urgo), CC BY-NC 4.0. These are ConveyorNew, Part, Box_large, Grid, Sensor, Sensor2, Pick_and_Place_Robot(_LongZ), SignalPole, Stopper and SafetyVolume.
- **Modified course models:**
  - `Pick_and_Place_Robot_Rail.glb`: rail extended by 400 mm
  - `Pick_and_Place_Robot_LongZRail.glb`: rail extended by 720 mm
  - `Tray.glb`: new 10-pocket tray, made for this project
- **Simulation:** VEB.js, https://digital-factory.io/vebjs/
