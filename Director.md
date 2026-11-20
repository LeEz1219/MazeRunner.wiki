# Director radio, menace and withdrawal

[[MazeRunner v5.4.4 wiki|Home]]

In v5.4.4 a second hunter can withdraw if the lead remains on retreat and pressure persists. Each retreat leg increases corridor separation from that actor’s evidence. Follow the sample-by-sample menace rule below to see why an order can be delayed by sight or result in a hold. The seed-26 timeline gives an encounter you can replay.

[Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/a9802d27079a2ca8de4de189a3d8e33fedb02417/02-AI-Design-Deepdive.md) · [Versioned source](https://github.com/LeEz1219/MazeRunner/blob/a9802d27079a2ca8de4de189a3d8e33fedb02417/src/mazerunnerV5.4.4.cpp)

## Overwatch/director intensity control

Best progress is the percentage of the entrance-to-exit corridor distance already gained at the closest point reached so far. The normal radio interval interpolates over the first half of that distance. Medium goes from 5,000 to 1,800 ms and High from 7,000 to 1,000 ms. Low uses 3,000 ms throughout. Backtracking retains the best progress. Relief doubles the current interval and Backstage suppresses broadcasts. Local footsteps still renew scent independently.

The Director manages radio, confinement relief and encounter pacing. Every 200 ms it measures corridor distance to a walkable representative of each hunter's own clue and checks for genuine visual contact. It uses peak pressure, a capped contribution from another hunter, separation after a close encounter and an extra contribution when relief padding is active. Menace stays between 0 and 100. At 76 the Director releases guards and requests a primary physical retreat. While the first retreater remains active, a second nonvisual hunter can qualify after two consecutive pressure samples of at least 8. The pair reserve distinct legs and each step has to increase corridor distance from the actor’s own evidence. A trapped actor holds position. The chosen agent uses ordinary movement, occupancy, and collision rules. A current sighting takes priority. Backstage can begin while the only eligible hunter still sees the player. Its withdrawal request stays pending until a candidate can disengage. After at least 1,400 ms, pressure at 26 or below permits backstage to end unless a pending withdrawal still has visual contact. A new broadcast then requires an eligible player step and the usual cooldown. Silence supplies no fresh radio clue.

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

A wider clue can give the player time to get past a choke. The outcome depends on where monsters are and which walkable targets they choose. [Complete event trace](https://github.com/LeEz1219/MazeRunner/blob/a9802d27079a2ca8de4de189a3d8e33fedb02417/artifacts/results/director-relief.log)

### Menace, retreat geometry and reservations

Per 200 ms sample, a confirmed current sighting contributes 16. Otherwise an eligible non-withdrawing hunter contributes 12, 8, 3 or 0 by distance to its own clue anchor ($d\le2$, $d\le6$, $d\le10$, farther). Let $p$ be the maximum individual contribution, $n$ the number at or above 8, and $s$ indicate any crossing from at least 12 to below 12. The tick adds $p+2[n>1]+7s+2[\mathrm{padding}\land p>0]$, subtracts 5 normally or 19 while Backstage, and clamps to $[0,100]$. Multiple separations in the same tick share one bonus. This defines the meaning of menace precisely enough to reproduce a log. It measures pressure from evidence and contact, not the distance to a hidden player.

Entry at 76 opens an episode, releases Cutters and gives priority to the investigator for the first nonvisual retreat. While that retreat remains active, one additional eligible hunter can disengage after two consecutive nonvisual pressure samples of at least 8. A quiet episode cannot start new support work. Exit needs 1,400 ms of hold and menace at most 26, with pending live contact handled explicitly. The player can remain close, and new sight can interrupt an order. Hysteresis prevents a single near-threshold sample from flipping the mode back.

**Outward-step invariant.** Fix a retreat anchor $a$ and let $D_a$ be its full BFS field. The planner admits $u\to v$ only when $D_a(v)=D_a(u)+1$, omitting the exit, teammates, reserved moves and other retreat routes when constructing the leg. Induction gives $D_a(v_k)=D_a(v_0)+k$ after $k$ steps, so the leg is simple and never turns toward that evidence. At most ten edges are retained. Length is ranked first. Later legs break ties with $k+D_{exit}(v_k)-D_{exit}(v_0)$ and a two-point dead-end penalty; the opening primary leg uses just the penalty for ties. The distance difference is bounded by $k$, so the detour term ranges from 0 on an exit geodesic to $2k$ going straight away. A new clue or blocked next step can force replanning. No legal outward edge means holding still. The proof is relative to a fixed clue, not to an independently moving player.

Movement batches start with every occupied cell reserved. Each accepted new cell is added before processing the next actor. Induction shows no two actors end in the same cell, and the original reservation also forbids a head-on swap. The rotating order distributes first choice over time but cannot guarantee progress at every bottleneck. A retreat planner receives either the live pack or the forecast copy and reserves its teammates’ future legs in that same world. The tests verify two concurrent retreats and that a speculative rollout consumes neither live route. [Regression fixtures](https://github.com/LeEz1219/MazeRunner/blob/a9802d27079a2ca8de4de189a3d8e33fedb02417/tests/stalker_tests.cpp)
