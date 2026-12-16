# MazeRunner V5.4.6

Guide the pixel knight through a maze of raised gray walls while roaming monsters listen for your footsteps. Press **G** to watch the automatic player plan an escape. Its highlighted route reaches the exit, but it can pause or backtrack as monsters move.

**New to the game?** Start with [[Playing your first maze|Playing-your-first-maze]]. If you downloaded the source, [[Building the game|Building-the-game]] has copyable commands for Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/screenshots/game.png)

## What changed in V5.4.6

The ten monsters have new drawings. To tell what one is doing, look above it. An amber bar means searching, a red chevron means hunting and an unmarked monster is patrolling. Both counts can appear together. [See the state comparison](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/screenshots/states.png)

**Designing in Figma?** Start with [[the illustrated handoff|Redesigning-the-game]]. [Download the Figma starter pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/design/MazeRunner-v5.4.6-Figma-starter.zip) and open **OPEN-FIRST.html**. You can send one transparent 20 × 20 PNG for a first review. The desktop game also accepts supported SVG exports. An optional build can read ten named, rectangle-based monster frames from one local .fig file. Menus and walls still need an implementation step.

**Working on the C++ game?** The [[source architecture guide|Source-architecture]] maps the original 3,929-line file to the modules introduced in V5.4.5 and follows an art change through V5.4.6. The [[Director]] steers distant monsters with intermittent approximate search areas. This release keeps the same simulation and AI rules.

## Explore the wiki

- [[Playing your first maze|Playing-your-first-maze]]
- [[Maze generation and simulation time|Maze-generation-and-time]]
- [[Monster senses, suspicion sweeps and pack duties|Monster-AI]]
- [[Director radio, menace and withdrawal|Director]]
- [[Auto-solver, backtracking and the route overlay|Auto-solver]]
- [[Difficulty and measured escape rates|Difficulty-and-balance]]
- [[Graphics, sprites and UI design|Graphics-and-UI]]
- [[Figma redesign brief and deliverables|Redesigning-the-game]]
- [[Source architecture and extension points|Source-architecture]]
- [[Build on Ubuntu, Apple Silicon or Windows CMD|Building-the-game]]
- [[Headless simulation, tests and reproduction|Headless-and-validation]]
- [[Screenshot gallery and troubleshooting|Screenshots-and-troubleshooting]]

## Developer guides

[Source code deep dive](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/01-SourceCode-Deepdive-and-%20Explanation.md) follows 288 indexed functions and special members, including simulation time, ownership of cached fields, forecast isolation, asynchronous generation and render lifetimes.

[AI design deep dive](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/02-AI-Design-Deepdive.md) covers the generator, monster, pack, Director and automatic player. Its proofs cover route diversity, BFS distance fields, weighted guidance, outward retreat and conservative reach. Each bound states its assumptions.

[Graphics design and Figma handoff](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/03-Graphics-Design.md) specifies the 20×20 actor masters, eye material, 5×7 glyph masks, wall recipe and UI coordinate system. It covers preview, strict checks and generating the built-in roster.

[Build, test and reproduce](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/04-Build-Test-and-Reproduce.md) contains the native build commands, screenshot fixtures, calibration protocol and package checks.

## Release evidence

| Check | Result |
|---|---|
| [Comparison with v5.4.4](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/results/replay-comparison.json) | Zero differences in 3,612 paired replays across the recorded fields |
| [Calibration](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/results/calibration-runs.csv) | All 4,740 outcome rows match. In the five-monster calibration set, escapes were Low 748/800 (93.50%), Medium 532/800 (66.50%) and High 262/800 (32.75%). |
| [Direct Linux checks](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/results/validation-summary.json) | 32 passed, including portable regressions, ASan/UBSan with leak detection disabled, offscreen rendering and application tests |
| [Ubuntu CMake results](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/results/cmake/validation.json) | Both executables built with warnings as errors. 26 tests passed with PNG and SVG and 29 with direct .fig support. |
| [State visibility](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/validation/vision.log) | All 6,000 sampled placements changed pixels between Searching and Hunting. |
| [Comparison with V5.4.5](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/validation/gameplay.log) | Nine verbose simulation runs matched after removing version and host computation time. |

Interactive GLFW startup and native Windows and macOS builds remain unverified.

[Ubuntu artwork validation](https://github.com/LeEz1219/MazeRunner/actions/runs/49684499861) · [Download the v5.4.6 developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/dist/MazeRunner-V5.4.6-Documentation-and-Validation.zip) · [Release commit](https://github.com/LeEz1219/MazeRunner/commit/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8)
