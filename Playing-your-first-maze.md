# Playing your first maze

[[MazeRunner v5.4.5|Home]]

Choose Medium, keep the default width of 31 and height of 21, and select **Enter the Maze**. The knight begins by the left entrance. Reach the green exit on the right without stepping onto a monster. The board stays still until your first successful move or until you enable auto-solve. To learn the controls at your own pace, set the monster count to zero.

![Default setup](https://raw.githubusercontent.com/LeEz1219/MazeRunner/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/screenshots/setup.png)

| Input | Action |
|---|---|
| WASD or arrows | Step one cell. Hold for another step after 220 ms, then every 120 ms while movement succeeds. |
| G or the HUD toggle | Enable the automatic player or take back manual control. |
| Escape | Pause or resume during a run. On setup, leave an active numeric field. |
| Wheel or +/− | Zoom. Home fits the entire maze again. |
| Tab, Shift+Tab, Enter | Navigate the setup controls and activate the selection. |
| Q or Quit | Exit the application. |

**Read the HUD.** A red count shows hunting monsters. An orange search count appears when none is hunting. The Director readout shows menace (M0–M100), cumulative radio broadcasts and the radio footprint in rows × columns. BACKSTAGE means the pack is withholding radio while a lead, and sometimes a supporting hunter, disengages. You can still be heard or caught. A small amber diamond beside a searching monster points into the corridor it is checking. A normal colored route avoids presently occupied cells. An amber route crosses a monster or uses basic terrain guidance because the weighted route is blocked. Monsters can move before you reach a highlighted cell.

**Reading a pursuit.** On High, first contact requires two monster actions with the knight visible three to six cells down an open corridor. A confirmed charge can follow at one to six cells and check again from a corner. A patrolling or hunting monster pauses on first notice. The amber directional diamond identifies the arm a searching investigator chose. An arm can be worth a glance because it leads toward a clue, opens into a long corridor, or contains a learned alcove. On Low and Medium a look alone cannot detect the knight down that arm. A held move repeats every 120 ms, while a High charge takes 107 ms per cell.

**Choose a map.** Small is 33×33, Standard is 63×63 and Large is 101×101. The default rectangular setup is separate from those presets. You can edit either dimension from 5 to 501 and request zero to ten monsters. Even dimensions round upward to odd values. Losing window focus pauses the game. Resume explicitly when you return.

![Game viewport](https://raw.githubusercontent.com/LeEz1219/MazeRunner/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/screenshots/game.png)
