# MazeRunner V5.4.3b

Guide the pixel knight through a maze of raised gray walls while roaming monsters listen for your footsteps. Press **G** to watch the automatic player plan an escape. Its highlighted route reaches the exit, but it can pause or backtrack as monsters move.

**New to the game?** Start with [[Playing your first maze|Playing-your-first-maze]]. If you downloaded the source, [[Building the game|Building-the-game]] has copyable commands for Ubuntu, Apple Silicon and Windows CMD.

![MazeRunner gameplay](https://raw.githubusercontent.com/LeEz1219/MazeRunner/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/screenshots/game.png)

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

## What changed in V5.4.3b?

When a clue comes in, one investigator leads the search. Other monsters cover the perimeter or intercept at a chokepoint. When the trail goes cold, the lead can pause at a junction and check an unexplored arm. Repeated local observations can teach an individual monster to check alcoves, anticipate a heading, ambush a loop junction or double back.

The Director builds menace as pressure rises. At 76 it opens a quiet interval, releases guards and requests a physical withdrawal. Footsteps and collisions stay live. To watch an example, run the default five-monster Medium setup with seed 8 and press G. Look for BACKSTAGE at 8.600 s. [[Encounter timeline|Director]]

## Release evidence

Across the five-monster 21×21 and 31×31 calibration maps, 739/800 Low, 526/800 Medium, and 290/800 High games escaped (92.38%, 65.75%, and 36.25%). On 400 fresh games per difficulty, the counts were 373, 251, and 158. The full benchmark covers 4,740 games, including the rectangular default and ten-monster presets. [[All map sizes and confidence intervals|Difficulty-and-balance]]

Ubuntu built the graphical game and simulator and passed all 13 CTest cases. The direct Linux runner passed all 32 checks, including offscreen rendering, input callbacks and sanitizers. The 18 reference images include the setup version label and the HUD during withdrawal. The platform guide includes native macOS and Windows build instructions. Native runs on those platforms are still unverified.

[Download the developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/41f39467470cc5e8c2154cd0357d46c27a919c0e/dist/MazeRunner-V5.4.3b-Documentation-and-Validation.zip) · [Annotated source](https://github.com/LeEz1219/MazeRunner/blob/41f39467470cc5e8c2154cd0357d46c27a919c0e/01-Source-Line-by-Line.md) · [Ubuntu CTest record](https://github.com/LeEz1219/MazeRunner/blob/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/results/cmake/validation.json)
