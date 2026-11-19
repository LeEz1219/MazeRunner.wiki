# Director radio, menace and withdrawal

[[MazeRunner V5.4.3b wiki|Home]]

On the default Medium maze with seed 8, the quiet interval opens at 8.600 s and ends at 10.000 s. The radio footprint stays wide until 11.600 s. These separate transitions show how encounter pacing and confinement relief can overlap.

![Director HUD during withdrawal](https://raw.githubusercontent.com/LeEz1219/MazeRunner/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/screenshots/hud.png)

## Overwatch/director intensity control

The Director manages radio, confinement relief and encounter pacing. Every 200 ms it measures corridor distance to a walkable representative of each hunter's own clue and checks for genuine visual contact. It uses peak pressure, a capped contribution from a second hunter, separation after a close encounter and current confinement. Menace stays between 0 and 100. At 76, the Director releases guards and requests one physical retreat. The chosen agent uses ordinary movement, occupancy, and collision rules. A current sighting takes priority. Backstage can begin while the only eligible hunter still sees the player. Its withdrawal request stays pending until a candidate can disengage. After at least 1,400 ms, pressure at 26 or below permits backstage to end unless a pending withdrawal still has visual contact. A new broadcast then requires an eligible player step and the usual cooldown. Silence supplies no fresh radio clue.

Every 200 ms of active play the director samples the player on the simulation clock. A full profile-sized window containing at most 12 unique cells and spanning at most eight cells per axis counts as confinement. In auto mode, prolonged absence of navigation progress is another trigger. Voluntary manual idling clears the history. An active solver accumulates samples while waiting or backtracking, even when the exit field contains a technically open route.

An escalation widens the last local clue, the last radio rectangle and each informed monster's **own** memory. It clears stale waypoints, releases cutters and leaves a directly visible High target eligible for sight pursuit. It preserves the source evidence revision and the existing scent/search expiry. A director sample by itself never transmits a new position. Future reports use a wider footprint and longer cooldown. Once padding reaches its cap, another hold period can elapse without repeatedly invalidating broad plans.

Recovery requires that confinement end, the minimum hold elapse and the recovery condition remain true for 2,000 ms. The player must either gain at least six terrain steps toward the exit relative to relief entry or move at least six Manhattan cells from the relief anchor. An automatic player must also have a reachable weighted exit route. Returning to normal narrows subsequent reports. Existing broad memories keep their recorded extent until new evidence arrives.

| Time | Event in the default Medium maze, seed 8 |
|---|---|
| 4.000 s | Confinement relief releases one Cutter and widens the radio footprint to 21×25. |
| 8.600 s | Menace reaches 77. Monster 4 receives a withdrawal to row 5, column 9. |
| 10.000 s | The minimum quiet interval ends with menace at zero. |
| 11.600 s | Sustained progress restores normal clue precision. |
| 13.040 s | The solver escapes after 190 moves. The run records nine physical withdrawal steps and two junction scans. |

A wider clue can give the player time to get past a choke. The outcome depends on where monsters are and which walkable targets they choose. [Complete event trace](https://github.com/LeEz1219/MazeRunner/blob/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/results/director-relief.log)
