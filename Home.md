# MazeRunner V5.4.6

The player guides a pixel knight through a maze of raised gray walls while monsters listen for footsteps. The **G** key activates the automatic solver. Its highlighted route reaches the exit, but the knight can pause or backtrack as monsters move.

[[First game|Playing-your-first-maze]] covers controls, map sizes and monster states. [[Building the game|Building-the-game]] covers Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/game.png)

## What changed in V5.4.6

The ten monsters have new drawings. A short amber bar indicates searching, a red chevron indicates hunting and no mark indicates patrol. Both counters can appear on the HUD at once. [Monster state comparison](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/states.png)

**Figma artwork.** The [[illustrated handoff|Redesigning-the-game]] covers the full workflow. The designer can start with one transparent 20 × 20 PNG and an editable frame link. The game also accepts supported SVG exports. An optional build reads ten named, rectangle-based monster frames from a local .fig file. Menu and wall designs still require implementation by a developer.

[Download the Figma starter pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/design/MazeRunner-v5.4.6-Figma-starter.zip) · The offline guide opens through **OPEN-FIRST.html** after extraction.

**C++ architecture.** The [[source architecture guide|Source-architecture]] maps the original 3,929-line file to the modules introduced in V5.4.5 and follows an art change through V5.4.6. The [[Director]] steers distant monsters with intermittent approximate search areas. This release keeps the same simulation and AI rules.

## Explore the wiki

- [[First game|Playing-your-first-maze]]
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

[Source code deep dive](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/01-SourceCode-Deepdive-and-%20Explanation.md) follows 288 indexed functions and special members, including simulation time, ownership of cached fields, forecast isolation, asynchronous generation and render lifetimes.

[AI design deep dive](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/02-AI-Design-Deepdive.md) covers the generator, monster, pack, Director and automatic player. Its proofs cover route diversity, BFS distance fields, weighted guidance, outward retreat and conservative reach. Each bound states its assumptions.

[Graphics design and Figma handoff](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/03-Graphics-Design.md) specifies the 20×20 actor masters, eye material, 5×7 glyph masks, wall recipe and UI coordinate system. It covers preview, strict checks and generating the built-in roster.

[Build, test and reproduce](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/04-Build-Test-and-Reproduce.md) contains the native build commands, screenshot fixtures, calibration protocol and package checks.

## Release evidence

| Check | Result |
|---|---|
| [Comparison with v5.4.4](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/replay-comparison.json) | Zero differences in 3,612 paired replays across the recorded fields |
| [Calibration](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration-runs.csv) | All 4,740 outcome rows match. In the five-monster calibration set, escapes were Low 748/800 (93.50%), Medium 532/800 (66.50%) and High 262/800 (32.75%). |
| [Direct Linux checks](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/validation-summary.json) | 32 passed, including portable regressions, ASan/UBSan with leak detection disabled, offscreen rendering and application tests |
| [Ubuntu CMake results](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/cmake/validation.json) | Both executables built with warnings as errors. 26 tests passed with PNG and SVG and 29 with direct .fig support. |
| [State visibility](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/vision.log) | All 6,000 sampled placements changed pixels between Searching and Hunting. |
| [Comparison with V5.4.5](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/gameplay.log) | Nine verbose simulation runs matched after removing version and host computation time. |

Interactive GLFW startup and native Windows and macOS builds remain unverified.

[Ubuntu artwork validation](https://github.com/LeEz1219/MazeRunner/actions/runs/49684499861) · [Download the v5.4.6 developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/dist/MazeRunner-V5.4.6-Documentation-and-Validation.zip) · [Release commit](https://github.com/LeEz1219/MazeRunner/commit/c26d69e9c053ceff5fc3d155f334ee46727acddc)
