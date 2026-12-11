# MazeRunner V5.4.5

Guide the pixel knight through a maze of raised gray walls while roaming monsters listen for your footsteps. Press **G** to watch the automatic player plan an escape. Its highlighted route reaches the exit, but it can pause or backtrack as monsters move.

**New to the game?** Start with [[Playing your first maze|Playing-your-first-maze]]. If you downloaded the source, [[Building the game|Building-the-game]] has copyable commands for Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/screenshots/game.png)

## What changed in v5.4.5

The game now builds from 34 C++ implementation files and 23 headers. The desktop game and headless simulator share the same simulation. Start with [[the source map|Source-architecture]] to find the owner of a game rule or a drawing operation.

The [[Director]] knows where the player is. Its intermittent radio reports give remote monsters a search area. The [[monster target selector|Monster-AI]] works from clues, memory and pack decisions. On High, firsthand sight still requires an open corridor and a second look. The [[automatic player|Auto-solver]] now reuses candidate storage and computes entry costs once per route rebuild.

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

[Source code deep dive](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/01-SourceCode-Deepdive-and-%20Explanation.md) follows 198 indexed functions and special members, including simulation time, ownership of cached fields, forecast isolation, asynchronous generation and render lifetimes.

[AI design deep dive](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/02-AI-Design-Deepdive.md) covers the generator, monster, pack, Director and automatic player. Its proofs cover route diversity, BFS distance fields, weighted guidance, outward retreat and conservative reach. Each bound states its assumptions.

[Graphics design and Figma handoff](https://github.com/LeEz1219/MazeRunner/blob/ec0e51b2e16884c36595acb2dbc3029bcfa08d9d/03-Graphics-Design.md) specifies the 20×20 actor masters, eye material, 5×7 glyph masks, wall recipe and UI coordinate system. It includes a checked converter from a transparent PNG to source rows.

[Build, test and reproduce](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/04-Build-Test-and-Reproduce.md) contains the native build commands, screenshot fixtures, calibration protocol and package checks.

**Designers** can follow the [[complete Figma brief|Redesigning-the-game]] for the ten screen previews, twelve character and exit drawings, and four review boards. [Download the Figma starter pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/ec0e51b2e16884c36595acb2dbc3029bcfa08d9d/design/MazeRunner-v5.4.5-Figma-starter.zip).

## Release evidence

| Check | Result |
|---|---|
| [Comparison with v5.4.4](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/results/replay-comparison.json) | Zero differences in 3,612 paired replays across the recorded fields |
| [Calibration](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/results/calibration-runs.csv) | All 4,740 outcome rows match. In the five-monster calibration set, escapes were Low 748/800 (93.50%), Medium 532/800 (66.50%) and High 262/800 (32.75%). |
| [Direct Linux checks](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/results/validation-summary.json) | 32 passed, including portable regressions, ASan/UBSan with leak detection disabled, offscreen rendering and application tests |
| [Ubuntu CMake results](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/results/cmake/validation.json) | Both executables built with warnings as errors. All 21 CTest cases passed. |

Interactive GLFW startup and native Windows and macOS builds remain unverified.

[Ubuntu validation on main](https://github.com/LeEz1219/MazeRunner/actions/runs/48882382365) · [Download the v5.4.5 developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/ec0e51b2e16884c36595acb2dbc3029bcfa08d9d/dist/MazeRunner-V5.4.5-Documentation-and-Validation.zip) · [Release commit](https://github.com/LeEz1219/MazeRunner/commit/12f459fbf84a66f20c0f169e0b44db1ac39d10ea)
