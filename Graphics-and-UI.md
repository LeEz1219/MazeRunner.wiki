# Graphics, sprites and UI design

[[MazeRunner V5.4.6|Home]] · [Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/03-Graphics-Design.md) · [[Figma handoff|Redesigning-the-game]] · [[Source architecture|Source-architecture]]

**Character artwork.** [Download the Figma starter pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/MazeRunner-v5.4.6-Figma-starter.zip) · The offline guide is **OPEN-FIRST.html**. The [[complete design brief|Redesigning-the-game]] covers dimensions, color swatches, foot placement, the ten UI layouts and the final ZIP. For one edit, the designer sends a transparent 20 × 20 PNG and a link to its editable frame. The optional .fig path needs all ten named monster frames at once.

![Updated monster roster](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/art/Roster.png)

## 1. Existing graphics implementation

### Actual 3D walls and a fixed orthographic camera

Wall cells generate real three-dimensional triangles with height **0.38 grid units**. Exposed vertical faces and top caps use different gray brightness factors. Detailed maps add 0.035-cell inset bevels with a 0.045-cell shoulder drop. Faces between adjacent solid wall cells are omitted. Base stone color varies deterministically by cell-index hashing, so this cosmetic variation cannot alter maze generation or AI randomness. `build_wall_mesh` first counts the exposed faces so its vertex reservation matches the mesh exactly. V5.4.1 reserved by cell count, which over-allocated by about a third at 501×501.

The view is a fixed **25-degree orthographic tilt**. It exposes height while preserving familiar row/column directional controls. This is not a freely rotating perspective camera. The projection fits the complete map at 1×, preserves scale under aspect changes, and follows/clamps around the knight while zoomed. Zoom ranges from 1× to 64×. The world clears to black; there is no separate textured floor covering every corridor.

For grids above 15,000 total cells, the renderer omits small cap bevels while retaining top faces and exposed vertical walls. All three square presets are below that threshold; the maximum 501×501 case is not. This is a mesh-detail policy based on total area, not camera distance. There are no normal maps, shadow maps, physical lights, or physically based materials. The apparent illumination is authored RGB brightness on each face.

### Pixel actors are billboards, not 3D character models

The knight, exit, and ten monsters use **20×20** material grids. [MonsterArt](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/graphics/MonsterArt.hpp) exposes [compiled defaults](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/graphics/EmbeddedSprites.hpp) or validated replacements. [Sprites.hpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/graphics/Sprites.hpp) keeps spawn order and hover flags stable. Every opaque pixel becomes one quad, or six triangle vertices. Dots emit no geometry. A camera-facing plane keeps the pixel image legible in the tilted world. This construction supports depth occlusion against walls without loading a texture or using alpha blending.

One pixel is 0.044 cells wide, giving a sprite a nominal 0.88-cell width. Sprites are horizontally mirrored after left/right movement. The knight has a brief step bob and a blue octagonal ground ring. Wraith, Bat, and Evil eye receive a small sinusoidal hover. **Eye pixels show monster state: gold while roaming, red while hunting, orange while searching.** These animations are visual offsets based on simulation time; they do not interpolate actor collision positions or introduce animated sprite frames.

After the world pass the renderer projects a searching or hunting actor to screen space and draws an amber bar or red chevron with a dark edge. Its width is 5, 7 or 11 physical pixels according to projected cell size. Patrolling has no overhead mark. A searching investigator briefly draws an amber diamond 0.45 cells toward the inspected corridor arm. East and west scans also turn the sprite. The diamond disappears at the scan deadline. Its direction shows where the investigator looked. The amber route overlay separately indicates a potentially obstructed player route.

| Spawn ID | Appearance | Sprite constant | Cosmetic hover |
|---:|---|---|---|
| 0 | Goblin | `GOBLIN_SPRITE` | No |
| 1 | Demon | `DEMON_SPRITE` | No |
| 2 | Wraith | `WRAITH_SPRITE` | Yes |
| 3 | Skeleton | `SKELETON_SPRITE` | No |
| 4 | Slime | `SLIME_SPRITE` | No |
| 5 | Bat | `BAT_SPRITE` | Yes |
| 6 | Spider | `SPIDER_SPRITE` | No |
| 7 | Stone golem | `GOLEM_SPRITE` | No |
| 8 | Evil eye | `EVIL_EYE_SPRITE` | Yes |
| 9 | Mushroom | `MUSHROOM_SPRITE` | No |

![Arranged rendering fixture displaying all ten monsters, knight, and exit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/monsters.png)

The arranged gallery places every appearance where it can be inspected; it is not a naturally generated gameplay encounter. The render test also removes each monster in turn and checks that its absence changes visible pixels, helping detect hidden or missing variants.

### Palette and batching

The exact shared palette is below. Values are normalized RGB, not hexadecimal byte values. `E` is state-dependent; `.` is transparent. The same symbols are used in world art and setup illustrations.

| Symbol | RGB / behavior | Intended visual role |
|---|---|---|
| `.` | No geometry | Transparent background |
| `K` | 0.045, 0.050, 0.065 | Outline / near black |
| `S` | 0.290, 0.350, 0.430 | Dark steel |
| `L` | 0.860, 0.920, 0.970 | Steel highlights |
| `W` | 0.940, 0.870, 0.670 | Bone / cream |
| `Y` | 1.000, 0.830, 0.430 | Light yellow |
| `A` | 0.820, 0.580, 0.190 | Gold / ochre |
| `B` | 0.190, 0.400, 0.870 | Blue |
| `R` | 0.960, 0.190, 0.210 | Red |
| `r` | 0.550, 0.060, 0.120 | Dark red |
| `T` | 0.450, 0.230, 0.120 | Brown |
| `G` | 0.400, 0.780, 0.270 | Green |
| `g` | 0.170, 0.390, 0.130 | Dark green |
| `P` | 0.710, 0.290, 0.770 | Purple |
| `p` | 0.360, 0.110, 0.430 | Dark purple |
| `C` | 0.320, 0.730, 0.840 | Cyan |
| `D` | 0.140, 0.340, 0.510 | Dark cyan |
| `E` | Roaming: 1.000, 0.830, 0.230; hunting: 1.000, 0.120, 0.080; searching: 1.000, 0.520, 0.100 | Monster eyes |

`Vertex` holds six floats: three position components and three color components. A static VAO/VBO contains maze walls. A second batch is regenerated for the route, exit, monsters, and knight. The UI has its own streaming batch. A normal gameplay frame therefore uses two world triangle draws plus one UI draw; setup needs only its UI batch. Buffer capacity can grow when a long full-map overlay requires more vertices than the initial reservation.

The shared GLSL 3.30 shader multiplies a vertex by `viewProjection` and forwards RGB. The fragment shader writes opaque alpha. Depth testing is enabled for the world and disabled for UI. Blending, multisampling, and dithering are disabled for crisp opaque rendering. The route's “glow” consists of a broad dark strip and narrow bright strip at slightly different heights, not bloom or a lighting effect.

## 2. UI structure and redesign boundaries

The UI is custom immediate geometry over a **1000×760 logical canvas**. `UiTransform` uniformly fits and centers that canvas in the framebuffer. Cursor conversion first accounts for window-to-framebuffer DPI scaling, then reverses the same letterbox transform. This is why widget rectangles must remain shared between drawing and hit testing.

`UiState::widgets` defines control IDs, rectangles, labels, selected flags, and enabled flags. Pointer presses store the hit control; release activates only the same enabled control. Tab/Shift+Tab traverse enabled widgets. Numeric fields hold strings while being edited, validate independently, and support replacement, deletion, and bounded stepping. Invalid input disables Start. Pressing Enter in a numeric field first focuses Start; confirming again starts the game. Control+A marks a numeric value for replacement; the current code does not map macOS Command+A.

**Esc never quits.** It pauses and resumes play, and on the result screen it returns to setup. On the setup screen it leaves a numeric field (focusing Start) and otherwise does nothing; during loading it is ignored. Quitting is explicit, through Q or the QUIT button. V5.4.1 quit immediately on Esc from setup, even while a field was being edited.

The HUD shows difficulty, elapsed time and steps, plus the Director phase, menace (`M0`–`M100`), cumulative radio count and radio footprint in rows × columns. During withdrawal, `BACKSTAGE` takes the place of the normal or relief label. A widened footprint can remain visible during backstage. Nonzero SEARCH and HUNT counts can appear together. The bottom strip pairs the words with their two shapes. Before the first input it shows “MOVE OR PRESS G TO START”. The developer should keep the phase and radio labels legible at the smallest supported viewport.

```mermaid
stateDiagram-v2
    [*] --> Setup
    Setup --> Loading: Valid Start
    Loading --> Playing: Ready and focused
    Loading --> Paused: Ready without focus
    Loading --> Setup: Generation failure
    Playing --> Paused: Pause or focus loss
    Paused --> Playing: Resume
    Playing --> Result: Escape or capture
    Paused --> Setup: Change setup
    Result --> Setup: Change setup
    Result --> Loading: Play again
```

Generation runs on a worker that owns its captured configuration and creates only the CPU-side Maze. The loading screen is presented before that work starts. Once the future is ready, the main thread constructs the OpenGL renderer and installs both objects. Every GL object must be created and destroyed while its context remains current. A future designer change that loads GPU assets on the generation worker would violate the present threading model unless a deliberate shared-context strategy were added.

The embedded bitmap font stores seven five-bit rows per glyph. Most labels uppercase their input. The version passes a case-preserving option and supplies lowercase `a`, `b` and `c` glyphs, for historical suffixes. The current version string is `V5.4.6`. An unsupported character renders as a question mark. Advance is six pixels times scale and text positions are manually chosen. Test new labels at narrow and high-DPI sizes and keep them clear of the HUD controls.

### Preview and approve artwork

The following examples assume a completed [Ubuntu desktop build](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/04-Build-Test-and-Reproduce.md#2-cmake-build-on-all-three-platforms). The developer runs them from the folder containing `CMakeLists.txt`. CMake places the executable under `build/cmake/bin` and direct GCC places it under `build`.

```bash
game=./build/cmake/bin/mazerunnerV5.4.6
"$game" --check-art art/PNG/goblin.png
"$game" --art art/PNG/goblin.png --seed 42
"$game" --check-art design/masters --strict
"$game" --art art/PNG --strict --seed 42
"$game" --builtin --seed 42
```

With `-DMAZERUNNER_FIGMA=ON` also try these local snapshots. The second command should visibly change the goblin in Setup. `--figma` aliases `--art` and `--check-figma` invokes a strict check.

```bash
"$game" --check-figma art/MazeRunner-Monsters.fig
"$game" --art art/Examples/Blue-Goblin.fig --strict --seed 42
```

An explicit path wins over `MAZERUNNER_ART` and automatic discovery of `assets/sprites` in the working directory and near the executable. `--builtin` bypasses discovery. Direct a .fig import to the file itself. Folder scans accept PNG and SVG. Reopen the game after editing. The compiled game never contacts Figma.

| Decision | Preview | Strict review |
|---|---|---|
| Set membership | One or more files. Missing or invalid slots retain defaults. A duplicate tries SVG before PNG. | All ten monsters, knight and exit optional. Unknown art names, duplicates and errors reject the set. The header generator requires all twelve. |
| Pixel policy | PNG or SVG up to 1 MiB each. Uniform integer PNG blocks up to 8× can be reduced. A close RGB color can snap within two levels per channel. | The developer should export 1× at exact palette values. Corrections such as scaling, color rounding, state eyes or conflicting layer IDs fail. |
| Recognition | The loader checks the body, transparent space and monster eyes. Placement and silhouette warnings are visible. | Bottom rows must match the designer table. Mean occupied column must be within 0.5 of 9.5, or 1.0 for the knight. Every monster pair must differ in at least 32 occupied versus empty cells. |
| Result | Gameplay can use good slots even after a rejection. The checker returns failure for reported errors even if fallback succeeds. | Review failures publish no replacement catalog. A clean checker run prints accepted grids and exits successfully. |

SVG supports aligned rectangles, orthogonal polygons and straight M/L/H/V/Z contours, simple transforms, inherited fills, material IDs and rectangular user-space clips. The developer should export PNG for complex paths, CSS, filters or unsupported effects. The optional offline reader accepts a ZIP with a `canvas.fig` Kiwi snapshot. It reconstructs named rectangle frames in memory. Private format changes can require an importer update. [Reader and schema notice](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/art/NOTICE.txt)

### Promote approved exports to the compiled default

The developer should keep one approved drawing per slot in [design/masters](https://github.com/LeEz1219/MazeRunner/tree/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/masters/). If a PNG replaces an SVG there, the developer removes the superseded file. The developer should preserve the reference fixtures under `art` for comparison. The generator uses the compiled strict checker, writes [EmbeddedSprites.hpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/graphics/EmbeddedSprites.hpp) atomically and keeps the release binary self-contained.

```bash
cmake --build build/cmake --target generate-art
cmake --build build/cmake --parallel 2
cmake --build build/cmake --target check-art
ctest --test-dir build/cmake --output-on-failure
```

The developer can review the changed grids and compare screenshots using the same seed. A runtime override leaves the executable and approved masters untouched.

## 7. Validation workflow for visual changes

A controlled comparison starts with a reproducible seed and unchanged dimensions, count, difficulty, compiler, and standard library. The developer can compare headless simulation outputs before and after edits, excluding measured host compute time. An art-only edit should not change the simulation state or consume additional simulation randomness. The portable regression suite checks sprite validity, geometry/camera invariants, all profiles, pack coordination, clue privacy, learned search choices, the release-label glyphs, and UI state. The EGL suite compares the horizontal positions of the scan diamond for left and right gazes and checks that the pixels disappear at expiry. On Linux with EGL, CTest runs the real-GL render and injected-application suites. The tester inspects the resulting PNGs. A gameplay or balance change should also re-run `scripts/run_calibration.py`.

The gallery lets the developer check that all ten appearances are distinct and visible, then inspect a naturally generated crowded map. The developer can review whole-map and zoomed views, amber and cycling routes, player overlap/occlusion, the green exit, the start prompt and hunting/searching counters, invalid setup fields, keyboard focus, pause, and results. The developer should rerun native-window checks on each intended release platform: offscreen rendering cannot establish native DPI behavior, compositor behavior, actual keyboard mappings, or macOS/Windows driver compatibility.

For new assets or shader effects, the developer extends tests around the changed contract rather than weakening old assertions until everything passes. A deliberate palette redesign may require updating pixel-color expectations, but depth ordering, missing actors, map aspect, input hit areas, source gameplay behavior, and GPU cleanup should remain verifiable. The developer should store the chosen screenshots with seed/configuration and capture method so they remain useful references rather than undocumented pictures.

## 8. Figma collaboration roadmap

### 8.1 Shipped in V5.4.6 · approved sources and generation

Twelve [masters](https://github.com/LeEz1219/MazeRunner/tree/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/masters/), a [palette reference](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/palette.json) and [generator](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/import_art.py) make changes reviewable. CI runs `check-art` and checks for an obsolete header. The [designer pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/MazeRunner-v5.4.6-Figma-starter.zip) includes the ten layout guides, editable defaults, captured views and two local Figma examples.

### 8.2 Shipped · layer names and paint

The [SVG parser](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/art/Svg.cpp) reads material IDs and inherited paint. A mismatch gives precedence to the named layer in preview and fails strict checks. The PNG route relies on pixel values. The optional .fig route reads frame geometry and solid paint.

### 8.3 Shipped · rendered review

[Artwork CI](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/.github/workflows/art.yml) builds both configurations. With the direct reader enabled, [the comparison](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/check_art.py) renders the built-ins, approved SVGs, reference .fig, PNG and SVG sets, alternate drawings and edited goblin. A useful future addition would be a downloadable before-and-after contact sheet for each design review.

### 8.4 Shipped · state shapes

The [visibility test](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/visibility.cpp) compares Searching with Hunting in a region around each projected monster. Across 100 seeds per size and resolution, [all 6,000 placements](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/vision.log) produced changed pixels at 1280 × 960 and 1920 × 1080 on the three standard presets. This measures pixel differences. A designer should still check whether a player can identify the meaning of each mark at a glance.
