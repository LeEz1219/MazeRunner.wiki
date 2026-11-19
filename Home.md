# MazeRunner V5.4.3c

Guide the pixel knight through a maze of raised gray walls while roaming monsters listen for your footsteps. Press **G** to watch the automatic player plan an escape. Its highlighted route reaches the exit, but it can pause or backtrack as monsters move.

**New to the game?** Start with [[Playing your first maze|Playing-your-first-maze]]. If you downloaded the source, [[Building the game|Building-the-game]] has copyable commands for Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/screenshots/game.png)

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

## What changed in V5.4.3c?

On Medium and High the first radio report still follows the first eligible movement. Early broadcasts are spaced farther apart, then accelerate up to the halfway point of the best route progress reached. On High, first-hand sight can turn a sound hunt into a faster charge. The monster checks again from the last-seen corner. [[Director|Director]] · [[High sight and charge|Monster-AI]]

The pack shares lessons across its members. Dead-end checks require a failed local inspection. A junction ambush needs a continuous heard return compatible with a real circuit. The auto-solver now budgets for a hunter’s fastest legal gait when deciding if a corridor is safe. [[Pack lessons|Monster-AI]] · [[Automatic player|Auto-solver]]

## Release evidence

The 4,740 seeded runs include 800 calibration games per difficulty. Low escaped 740 times (92.50%), Medium 529 (66.13%) and High 271 (33.88%). The independent square-map holdout counts were 376, 261 and 143 escapes in 400 games per difficulty. [[All map sizes and intervals|Difficulty-and-balance]]

The direct Linux runner passed all 32 checks, including sanitizers and both EGL suites. Ubuntu built the desktop and headless executables and passed all 13 CTest cases. The reference HUD shows seed 8 at 12.400 seconds during a physical retreat. [[Reproduction and fixtures|Headless-and-validation]]

[Developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cd9ca537a0c08c793293b7ac67ea43e4c788a636/dist/MazeRunner-V5.4.3c-Documentation-and-Validation.zip) · [Function guide](https://github.com/LeEz1219/MazeRunner/blob/cd9ca537a0c08c793293b7ac67ea43e4c788a636/01-Source-Line-by-Line.md) · [Ubuntu CTest record](https://github.com/LeEz1219/MazeRunner/blob/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/results/cmake/validation.json)
