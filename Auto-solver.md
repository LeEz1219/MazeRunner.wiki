# Auto-solver, backtracking and the route overlay

[[MazeRunner v5.4.5|Home]]

The automatic player sees the board and monster positions and forecasts a short prefix of their actions. The v5.4.5 rollout includes both retreaters’ private route copies and junction scans. The 447 ms High example explains how a gait change can invalidate an apparently safe move.

[Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/02-AI-Design-Deepdive.md) · [Planner](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/RoutePlanner.cpp) · [Weighted guidance](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/RouteGuidance.cpp) · [Forecast](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/ThreatForecast.cpp) · [Recovery](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/Recovery.cpp)

## Automatic player AI

The automatic player has two related but distinct responsibilities: choose its next action under moving threats, and maintain a visible route from its current cell to the exit. Only the first action of each tactical plan is committed. Planning repeats from the resulting real state, allowing waiting, forward movement, alternate branches, and backtracking.

### Timing-aware guidance and the full path overlay

The exit field classifies monster cells before calculating the route. This lets the player take a detour around a distant patrol when the extra distance is worth paying.

- **Near** (14 corridor steps or fewer from the player) or **parked** (no movement for 1.5 s): a wall.
- **Distant and moving**: passable, but entering its cell costs 24 extra steps, so routes prefer a detour of up to 24 steps.

Guidance is a weighted shortest-path field from the exit, computed with Dial's bucket queue. Edge costs are 1 or 25, so 26 circular buckets suffice. The cache key includes the classification, so guidance is rebuilt when a monster crosses the near threshold even if no monster moved. If near or parked monsters cut every route, the solver is "blocked" and uses the terrain-only field for direction.

For a step from v into u, the candidate cost is `1 + entry_penalty(u) + distance[u]`. Relaxation stores the successor u that achieved this value. Simply choosing the neighbor with the lowest remaining distance can hide the cost of entering that neighbor and draw a route through a monster. The overlay follows the stored chain all the way to the exit. An occupied route or the fallback for a disconnected weighted field is amber. With zero monsters a downhill terrain step is sufficient. Tactical decisions may wait, retreat or take another branch.

![Medium HUD during an investigator withdrawal](https://raw.githubusercontent.com/LeEz1219/MazeRunner/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/screenshots/hud.png)

The HUD capture uses seed 8 at 12.400 seconds, while the lead is taking its first physical withdrawal step. The full escape trace on the [[Director page|Director]] uses seed 26. [HUD capture](https://raw.githubusercontent.com/LeEz1219/MazeRunner/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/screenshots/hud.png) · [Encounter trace](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/artifacts/results/director-relief.log)

### Tactical forecast and beam search

The planner normally looks ahead 12 actions (480 ms). It extends to **18 actions** when the nearest monster is 10–36 corridor steps away, close enough to shape the route but beyond the default window's view. It retains at most 64 candidates at each depth and considers five actions per expansion: stay or move to one of four neighbors. The forecast copies current monster positions, targets, states, deadlines, and reservation behavior, and projects scheduled movement within the horizon. It also applies the game's sight rule: an unalerted or charging monster that can see the player's current cell is predicted to charge it. It also projects junction pauses and eligible direct sightings using copies of the actors. These speculative inspections leave the real monsters’ memories untouched. Future random target choices and new clues are outside the forecast. Predictions are therefore useful estimates rather than perfect future knowledge.

For a positive corridor distance d, the physical arrival bound is the remaining time to the first move plus (d − 1) times the fastest permitted step. The periods are 210/148/107 ms on Low/Medium/High. A High sound-hunter that has already noticed a stationary player four tiles away reaches them in 447 ms. Its action-by-action forecast still uses the gait actually predicted at each deadline. Dead-end gates and risk scoring use the physical bound.

The score combines movement/action cost with danger, recent repetitions, decaying visit heat, and the chosen guidance. A wait adds 0.35; reversing toward the prior node adds 0.8; danger is weighted by 2.0 in accumulated cost. Threatened deep dead ends and low-degree endpoints receive extra penalties. Deduplication retains the better candidate for a cell at a given depth. An available goal candidate is preserved before beam truncation. If no goal is reached within the horizon, the search retains a feasible deepest frontier. With no monsters, the code bypasses tactical search and follows the exact terrain shortest-path gradient.

The state space is approximated: per-cell/per-depth merging and a finite beam do not preserve every distinct history. The result is not a globally optimal time-expanded path and does not prove survival.

### Bounded waiting, loop detection, and committed recovery

When near or parked monsters block every exit route, the player can stand still to let hunters lose the scent. Two conditions apply. The next action must be conservatively safe. **No monster may be able to reach the player's cell within one action plus one monster step.** The second condition was added after traces showed the solver idling beside a monster and being caught. The waiting budget is twice the profile's scent lifetime. Its start time is kept across decisions, and a clear route must persist for one scent interval before a blocked episode resets.

**Loop detection.** Each committed detour is recorded. Boldness counts the detours started in the last 20 seconds beyond the first, capped at 4. Each boldness level shortens the waiting budget by half a scent period, never below one scent period, and raises how strongly detour selection favors cells closer to the exit. Boldness changes are logged. A more aggressive "ignore danger and press on" mode was implemented and measured, then removed: it turned timeouts into captures rather than escapes.

After the waiting budget, or after 2,400 ms without recognized navigation progress, recovery can select a temporary detour goal. Search explores at most 4,096 cells and depth 32, considers sufficiently distant candidates, and checks time clearance relative to estimated travel. It rewards room to maneuver, junctions, and movement away from repeated cells, while penalizing dead ends, exit-distance increase (weighted by boldness), returning to the entrance, and recently tried recovery areas. Backtracking is explicitly permitted. A chosen goal is committed for up to 4,000 ms, with progress checks and occupancy-aware guidance. Reaching it can include a pause for scent plus one monster period. A stable newly opened exit route cancels recovery early when the downhill next step is safe.

If conservative planning fails, the planner tries a relaxed interpretation of uncertain threats. If that also fails, emergency selection scores unoccupied candidates by estimated time before contact, exit distance and local degree. The benchmark records escapes, captures and unfinished games separately.

### Tactical forecast and limits of optimality

For the source cell the physical arrival bound is zero. Otherwise let $d$ be its capped corridor distance, $\delta$ the remaining delay to the next move and $\tau$ the fastest legal step period. A monster needs its first action and at least $d-1$ further moves. Therefore $T_{earliest}\ge\delta+(d-1)\tau$. Using $d=r+1$ outside the local ball preserves the lower bound. With $d=4$, $\delta=126$ and High’s $\tau=107$ the result is 447 ms. A reach bound that expires early is conservative for the solver. An exact arrival also depends on occupancy, notice, duties and new observations.

The beam considers wait plus four cardinal edges in 40 ms layers. Width is 64 and depth is 12 or 18. First it rejects conservative conflicts, then it may try relaxed scoring. A goal candidate survives truncation, but two paths reaching the same cell at the same depth may incur different future reversal costs because they have different parents. Merging them loses optimal substructure for that reduced state. Width truncation can also discard the only eventual escape. With no monsters, the solver follows the exact terrain gradient and this objection disappears. With moving monsters, use replay tests and cohort outcomes to evaluate behavior.
