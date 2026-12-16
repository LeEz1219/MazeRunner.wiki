# First game

[[MazeRunner V5.4.6|Home]]

The player selects Medium, keeps the default width of 31 and height of 21, and selects **Enter the Maze**. The knight starts by the left entrance. The goal is the green exit on the right. Contact with a monster ends the run. The board stays still until the first successful move or activation of auto-solve. A zero-monster game provides a quiet introduction to the controls.

![Default setup](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup.png)

| Input | Effect |
|---|---|
| WASD or arrows | Moves the knight one cell. A held key repeats after 220 ms, then every 120 ms while movement succeeds. |
| G or the HUD toggle | Switches between automatic and manual control. |
| Escape | Pauses or resumes play. In Setup, Esc leaves the active numeric field. |
| Wheel or +/− | Changes the zoom level. Home fits the entire maze in the viewport. |
| Tab, Shift+Tab, Enter | Moves focus forward or backward and activates the selected control. |
| Q or Quit | Exits the application. |

**HUD and monster states.** An amber bar marks a searching monster. A red upward chevron marks a hunter. Patrol has neither. The SEARCH and HUNT counters can appear together. [See the three states](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/states.png). The Director readout shows menace (M0–M100), cumulative radio broadcasts and the radio footprint in rows × columns. BACKSTAGE means the pack is withholding radio while a lead, and sometimes a supporting hunter, disengages. Monsters can still hear or catch the player. A small amber diamond beside a searching monster points into the corridor it is checking. A normal colored route avoids presently occupied cells. An amber route crosses a monster or uses basic terrain guidance because the weighted route is blocked. Monsters can move before the player reaches a highlighted cell.

**Reading a pursuit.** On High, first contact requires two monster actions with the knight visible three to six cells down an open corridor. A confirmed charge can follow at one to six cells and check again from a corner. A patrolling or hunting monster pauses on first notice. The amber directional diamond identifies the arm a searching investigator chose. An arm can be worth a glance because it leads toward a clue, opens into a long corridor, or contains a learned alcove. On Low and Medium a look alone cannot detect the knight down that arm. A held move repeats every 120 ms, while a High charge takes 107 ms per cell.

**Map selection.** Small is 33×33, Standard is 63×63 and Large is 101×101. The default rectangle is separate from those presets. The player can set either dimension from 5 to 501 and choose zero to ten monsters. Even dimensions round up to odd values. Losing window focus pauses the game. The player resumes explicitly after returning.

![Game viewport](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/game.png)
