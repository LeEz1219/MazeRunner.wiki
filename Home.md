# MazeRunner V5.4.4

Guide the pixel knight through a maze of raised gray walls while roaming monsters listen for your footsteps. Press **G** to watch the automatic player plan an escape. Its highlighted route reaches the exit, but it can pause or backtrack as monsters move.

**New to the game?** Start with [[Playing your first maze|Playing-your-first-maze]]. If you downloaded the source, [[Building the game|Building-the-game]] has copyable commands for Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cebf913539c3eb8adb8e82cff8dded69433e5723/artifacts/screenshots/game.png)

## Explore the wiki

- [[Playing your first maze|Playing-your-first-maze]]
- [[Maze generation and simulation time|Maze-generation-and-time]]
- [[Monster senses, suspicion sweeps and pack duties|Monster-AI]]
- [[Director radio, menace and withdrawal|Director]]
- [[Auto-solver, backtracking and the route overlay|Auto-solver]]
- [[Difficulty and measured escape rates|Difficulty-and-balance]]
- [[Graphics, sprites and UI design|Graphics-and-UI]]
- [[Redesigning the artwork and interface|Redesigning-the-game]]
- [[Build on Ubuntu, Apple Silicon or Windows CMD|Building-the-game]]
- [[Headless simulation, tests and reproduction|Headless-and-validation]]
- [[Screenshot gallery and troubleshooting|Screenshots-and-troubleshooting]]

## What changed in v5.4.4

During Backstage the first hunter commits to outward corridor steps. A second hunter can withdraw on sustained pressure, and teammates reserve separate legs. The pack also checks every eligible listener’s local junction before assigning a learned ambush. If a legal outward edge disappears, a monster can hold its position. On a search, the lead deliberately ranks the arms at a junction. The automatic player simulates those choices with copies of both retreat paths. [[Director and withdrawal|Director]] · [[Monster search|Monster-AI]] · [[Automatic player|Auto-solver]]

## Developer guides

[Source code deep dive](https://github.com/LeEz1219/MazeRunner/blob/cebf913539c3eb8adb8e82cff8dded69433e5723/01-SourceCode-Deepdive-and-%20Explanation.md) follows 194 function definitions, including simulation time, ownership of cached fields, forecast isolation, asynchronous generation and render lifetimes.

[AI design deep dive](https://github.com/LeEz1219/MazeRunner/blob/cebf913539c3eb8adb8e82cff8dded69433e5723/02-AI-Design-Deepdive.md) covers the generator, monster, pack, Director and automatic player. Its proofs cover route diversity, BFS distance fields, weighted guidance, outward retreat and conservative reach. Each bound states its assumptions.

[Graphics design and Figma handoff](https://github.com/LeEz1219/MazeRunner/blob/cebf913539c3eb8adb8e82cff8dded69433e5723/03-Graphics-Design.md) specifies the 20×20 actor masters, eye material, 5×7 glyph masks, wall recipe and UI coordinate system. It includes a checked converter from a transparent PNG to source rows.

[Build, test and reproduce](https://github.com/LeEz1219/MazeRunner/blob/cebf913539c3eb8adb8e82cff8dded69433e5723/04-Build-Test-and-Reproduce.md) contains the native build commands, screenshot fixtures, calibration protocol and package checks.

## Release evidence

The direct Linux runner passed 32 checks. Ubuntu built the graphical and headless executables and passed 13 CTest cases. The calibration subset recorded Low 748/800 (93.50%), Medium 532/800 (66.50%) and High 262/800 (32.75%). The full 4,740-game dataset includes the other map sizes and independent seeds. [[Results by cohort|Difficulty-and-balance]] · [Ubuntu validation](https://github.com/LeEz1219/MazeRunner/actions/runs/44822469091) · [Download the v5.4.4 developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cebf913539c3eb8adb8e82cff8dded69433e5723/dist/MazeRunner-V5.4.4-Documentation-and-Validation.zip)

Start with the [[visual design philosophy and junior Figma exercise|Redesigning-the-game]], then try a one-pixel change to the goblin ear. [Editable starter ZIP](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cebf913539c3eb8adb8e82cff8dded69433e5723/design/MazeRunner-v5.4.4-Figma-starter.zip)
