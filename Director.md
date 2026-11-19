# Director radio, menace and withdrawal

[[MazeRunner V5.4.3c wiki|Home]]

The radio ramp, confinement relief and Backstage run on different conditions. Seed 26 shows the complete escape sequence below. For the HUD example, seed 8 at 12.400 seconds shows the first physical withdrawal step.

![Director HUD during withdrawal](https://raw.githubusercontent.com/LeEz1219/MazeRunner/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/screenshots/hud.png)

## Overwatch/director intensity control

Best progress is the percentage of the entrance-to-exit corridor distance already gained at the closest point reached so far. The normal radio interval interpolates over the first half of that distance. Medium goes from 5,000 to 1,800 ms and High from 7,000 to 1,000 ms. Low uses 3,000 ms throughout. Backtracking retains the best progress. Relief doubles the current interval and Backstage suppresses broadcasts. Local footsteps still renew scent independently.

The Director manages radio, confinement relief and encounter pacing. Every 200 ms it measures corridor distance to a walkable representative of each hunter's own clue and checks for genuine visual contact. It uses peak pressure, a capped contribution from a second hunter, separation after a close encounter and current confinement. Menace stays between 0 and 100. At 76, the Director releases guards and requests one physical retreat. The chosen agent uses ordinary movement, occupancy, and collision rules. A current sighting takes priority. Backstage can begin while the only eligible hunter still sees the player. Its withdrawal request stays pending until a candidate can disengage. After at least 1,400 ms, pressure at 26 or below permits backstage to end unless a pending withdrawal still has visual contact. A new broadcast then requires an eligible player step and the usual cooldown. Silence supplies no fresh radio clue.

Every 200 ms of active play the director samples the player on the simulation clock. A full profile-sized window containing at most 12 unique cells and spanning at most eight cells per axis counts as confinement. In auto mode, prolonged absence of navigation progress is another trigger. Voluntary manual idling clears the history. An active solver accumulates samples while waiting or backtracking, even when the exit field contains a technically open route.

An escalation clears the audible heading, sector route and unresolved local-search evidence. It widens the last local clue, the last radio rectangle and each informed monster's **own** memory. It clears stale waypoints, releases cutters and leaves a directly visible High target eligible for sight pursuit. It preserves the source evidence revision and the existing scent/search expiry. A director sample by itself never transmits a new position. Future reports use a wider footprint and longer cooldown. Once padding reaches its cap, another hold period can elapse without repeatedly invalidating broad plans.

Recovery requires that confinement end, the minimum hold elapse and the recovery condition remain true for 2,000 ms. The player must either gain at least six terrain steps toward the exit relative to relief entry or move at least six Manhattan cells from the relief anchor. An automatic player must also have a reachable weighted exit route. Returning to normal narrows subsequent reports. Existing broad memories keep their recorded extent until new evidence arrives.

| Time | Default Medium setup, seed 26 |
|---|---|
| 4.000 s | Confinement triggers relief and widens the radio footprint to 21×25. |
| 21.800 s | Menace reaches 78. Monster 3 receives a withdrawal toward row 12, column 3. |
| 23.200 s | Backstage ends at menace zero. |
| 29.400 s | Sustained escape from confinement restores normal clue precision. |
| 30.800 s | The solver escapes after 330 moves. The pack recorded nine withdrawal steps and four junction scans. |

A wider clue can give the player time to get past a choke. The outcome depends on where monsters are and which walkable targets they choose. [Complete event trace](https://github.com/LeEz1219/MazeRunner/blob/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/results/director-relief.log)
