# Monster senses, suspicion sweeps and pack duties

[[MazeRunner v5.4.6|Home]]

What can an investigator actually know? Three independent labels describe an investigator, namely its sensory state, pack duty and interception role. At a junction it can choose an informative arm and remember the glance without acquiring a hidden player position. Once the pack learns junction ambush, all eligible hearing monsters can nominate a site from their own clue. The allocation example below shows which site wins and which hunter gets the job.

[Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/02-AI-Design-Deepdive.md) · [Target selection](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/ai/MonsterAI.cpp) · [Sight](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/ai/Perception.cpp) · [Pack duties](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/ai/PackCoordinator.cpp) · [Movement](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/ai/MonsterMovement.cpp)

**Visible monster states.** A roaming monster has gold eyes and no overhead mark. A searching one has orange eyes and an amber bar. A hunter has red eyes and a red chevron. The separate directional diamond marks a short scan. Changing a monster drawing does not change its senses or role. [[See the visual guide|Graphics-and-UI]].

## Monster AI: hearing, hunting, searching, and interception

Every monster uses the same behavioral rules. The ten creature appearances are visual variants, not classes with different speed, vision, damage, or intelligence. Spawn IDs give them distinct stable artwork. Spawn selection excludes the entrance/player and exit and keeps monsters on unique open cells. It favors positions sufficiently far from the player using graph distance, but can fall back to nearer candidates when necessary; there is no universal minimum separation guarantee on all allowed sizes. On a very small maze, the requested monster count is also capped by the number of distinct available spawn cells.

Each monster has three independent pieces of state. Its sensory state is `Patrolling`, `Hunting`, or `Searching`. Its role is `Chaser` or `Cutter`. Its pack duty is `Roam`, `Investigate`, `Perimeter`, or `Withdraw`. A listener can still be hunting while it walks away under a withdrawal order. Eye color shows its sensory state.

The Director prefers an eligible hunter for the lead and uses the monster’s own clue to rank candidates. It favors keeping the existing investigator. Other informed monsters cover the outer two usable bands on the side assigned by spawn ID modulo four. Larger packs can share a side. An active Cutter holds its assigned interception target, and a first-hand sighting takes priority. A solo predator remains eligible to investigate.

### Patrol behavior

A patrolling monster ordinarily has no active clue. A member of a pack that learned to double back can revisit its last junction during patrol. It samples 32 random open cells and scores each one. A cell scores higher the longer it has been since any monster entered its 8×8 region, capped at 20 seconds. Travel distance (capped at 20 steps) adds a small amount. The score is penalized for cells this monster visited recently, for cells another monster already claimed, and for each other monster positioned or heading within six cells. Together the monsters therefore cover the map instead of clumping. Patrol is not a stationary guard waiting for an alarm.

Ordinary pursuit follows a reverse BFS distance gradient. Withdrawal uses the committed outward route described on the [[Director page|Director]]. Recent-cell penalties discourage immediate repetition. When blocked, a monster can accept limited non-improving movement to sidestep congestion, and repeated blockage causes a new target choice. Targets are reviewed on a 700-ms schedule, but review can preserve a still-valid waypoint. Each monster keeps a bounded recent-cell history rather than a permanent visited map.

### Local footsteps and map-wide director reports

An actual displacement can create two clues. A blocked keypress, a solver wait and a plain clock tick produce no new location report. Each clue is an inclusive, grid-quantized rectangle tagged with a revision. Fixed sector boundaries give many possible player cells the same reported bounds.

| Channel | Reach | Effect on a monster | Timing |
|---|---|---|---|
| Footstep | Shortest walkable corridor distance within the difficulty budget | The listener hunts its most recent local clue. Each genuine contact refreshes its own scent. | Test hearing on every successful step. Publishing a new local rectangle has its own throttle. |
| Director radio | All monsters on the map | One lead investigates, and remaining informed monsters cover assigned sides. A hunter continues following fresher evidence and can later use an eligible radio fallback. | First eligible step, then movement after the profile cooldown. Confinement relief doubles the cooldown. Backstage suspends broadcasts. |
| Corridor sight | High, clear row or column | All sensory states can acquire at 3–6 cells. An established charge tracks at 1–6. | Two eligible monster actions to acquire. Check again from the last-seen cell after a step. |

Hearing uses `base + floor(per_100 × max(rows, cols) / 100)`. Manhattan distance is a cheap first rejection. A bounded BFS decides which remaining monsters really hear around walls. One acoustic field serves all possible listeners for that displacement. A Medium 63×63 map has a budget of 26 steps.

The local sector side is 9/5/8 cells in Low/Medium/High. The nominal radio side is 19/17/11. Its normal side is limited to `min(profile_radio, max(local_side, floor((2 × max_dimension + 1) / 3)))`. Width and height are separately clipped at map edges. Relief adds padding on both sides. A radio recipient gets these bounds and a revision. The lead uses this as the seed of its sweep. Perimeter agents give positive weight to the nearest usable edge band and its adjacent band on their assigned side.

Each audible step renews the listener's own scent even between clue publications. Normal continuing-motion publication intervals are 200/0/0 ms. During relief they are at least 400 ms. First motion after an idle spell immediately qualifies for a fresh local clue. The radio still observes its own cooldown after an idle spell. [First-step terminal trace](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/director-radio.log)
An ordinary hunter favors nearby, less recently visited candidates inside its clue. A trained lead with two consecutive same-direction sector transitions first tries a junction beyond the leading edge. Its fallback weights forward candidates three times as strongly. Other monsters’ existing targets reduce a candidate’s weight.

### Searching after losing the scent

The investigator seeds a bounded multi-source breadth-first search with every walkable cell in the best-known sector. A more recent firsthand sighting can supply a single exact seed. Uncertainty expands through one corridor edge per 180 simulated ms, up to five layers. Junctions and branch mouths have priority. An individual discounts its last 40 inspections for 1,800 ms. Low and Medium physically inspect traversed cells. A High junction scan can also inspect an unobstructed straight arm in its existing visual range. At an eligible junction, the lead pauses for one monster period and looks down an eligible arm chosen by clue direction, straight reach and learned alcove value. Four recent arm choices are remembered independently of the cells actually inspected. The marker points down that arm until the next movement opportunity.

### Tactics learned within a run

| Pack lesson | Evidence for one observation | Behavior after two or more distinct observations and the next eligible unlock |
|---|---|---|
| Alcove sweep | After local scent loss, the lead moves onto or visually inspects a dead-end tip inside the same heard sector. The search expires without fresh contact or retasking. | The search score rewards a dead-end tip by 16 points instead of 4. |
| Heading interception | An audible hunt ends after two consecutive sector transitions in the same cardinal direction. | A lead hunter looks for a junction past its clue in the heard direction. |
| Junction ambush | The listener returns after at least four seconds within the same hunt. At least three distinct sectors participate, and actual open passages permit a circuit through them in order. | An eligible Cutter can hold a nearby junction inside its clue. |
| Double-back check | A listener hears the heading reverse after at least two consistent transitions. | On search expiry a patroller can leave its last junction for three steps and return. |

The Director deduplicates by the original clue revision per lesson, including searches finishing out of order. It unlocks at most one tactic per 12 seconds, starting 12 seconds after play begins. The strongest pending evidence wins, with ties resolved in table order. A listener keeps at most six sector departures. Scent expiry and widening for relief clear that route immediately. Fresh footsteps, radio retasking, sight or withdrawal discard unfinished alcove evidence. An exact hidden player cell contributes no lesson evidence.

At a hunter's scent deadline, it can adopt a broadcast issued strictly after its last physical contact if that report is still within the profile's search lifetime. That sweep ends at the broadcast time plus search duration. Otherwise the monster sweeps its last local area from scent loss. A new broadcast can renew a remote search. Once its search time expires without fresh evidence the monster returns to roaming. Searching uses the orange-eye state.

Expiry is an exact simulation event (`next_monster_state_change`), not a frame-time check, so results do not depend on rendering cadence. A monster that hears a new step while searching becomes a hunter again immediately.

### Interceptors (Medium and High)

`rebuild_graph` builds an exit-rooted depth-first tree with an iterative Tarjan traversal. For each cell it records whether the cell's parent separates that cell's subtree from the exit. When a parent does, every route from anywhere in the subtree to the exit must pass through it. When a new clue is published, `assign_interceptors` starts from the walkable cell of the clue rectangle nearest the exit; it never uses the player's cell. It then walks up that tree for at most 80 links, collecting chokepoints outside the clue area and at least four steps ahead. For each chokepoint, the nearest eligible hunter is sent if it can arrive before a player moving one cell per 80 ms would. Medium sends at most one interceptor and High at most two. Low sends none.

**How the learned ambush chooses its junction in v5.4.6.** Each current listener with a usable clue can nominate, except one in confirmed sight or on a withdrawal order. A radius-four BFS from that listener visits candidates in corridor-distance order. A candidate must lie in the listener’s own rectangle, have at least three open arms and have zero dead-end depth. Across all nominations the game minimizes the ordered pair (corridor distance, cell ID). An earlier listener with no qualifying junction cannot suppress a later listener’s proposal; if two listeners nominate equally near cells, the smaller cell ID wins regardless of listener order.

The allocator tries the winning junction before ordinary exit chokepoints. It assigns a distinct eligible hunter only if the hunter can meet the timing test. The ambush uses an eight-step lead at the 80 ms Cutter reference pace, so an assigned candidate must satisfy $d\,T_{hunt}\le640$ ms. On Medium, four cells cost $4\times148=592$ ms and five cost 740 ms. The nominating listener and assigned guard can be different monsters. Nominating a junction depends on local evidence; being selected to guard it still depends on speed, travel distance, available slots and current duties. The nomination phase costs $O(\sum_i(P+B_4(i)))$ with reusable fields, where $P$ is the pool scan and $B_4(i)$ is that listener’s radius-four neighborhood. The allocator’s later travel tests may request a separate radius-64 field. [Interceptor allocation](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/ai/Interception.cpp#L24)

A cutter can hold a reachable chokepoint, then release it at its role deadline. The assignment code accounts for guards outside the current group of listeners before choosing additional hunters. It reserves distinct target cells and enforces the profile-wide 0/1/2 cap. A monster mid-charge after a sighting is ineligible. Relief releases existing guards and suppresses new assignments until normal precision resumes.

### Corridor sight (High only)

High samples visual contact when each monster is due to act. An uncharged monster needs two successive checks with the player 3–6 open cells away in the same row or column. The first check spends the motion opportunity facing the player. If the player moves from three cells to two before the second check, the notice resets. The renderer draws the directional diamond only in the Searching state. Low and Medium rely on hearing and radio.

A confirmed charge updates its exact target at 1–6 cells. After losing sight the hunter follows the last observed position. Upon reaching it the monster can continue around the corner only if the player is genuinely visible from the new tile. On High, a charge period is 107 ms, compared with 126 ms for a sound hunt and 120 ms for a held player key after its initial delay. Exact player positions come from firsthand sight.

### Avoiding monster overlap

When several monsters act in a batch, movement priority rotates. Reservations include all starting cells and claimed destinations for that batch, kept in a short list (at most about twenty cells) instead of a grid-sized array. Monsters cannot stack, swap through each other, or immediately follow another monster into a cell it vacated in that same batch. This prevents order-dependent overlap but can create temporary corridor congestion. Target reassessment and sidesteps help resolve congestion over later batches.

### Quantized evidence, directed sweeps and learning

The sweep at time $t$ seeds walkable cells of a rectangle, or the last-seen cell if sufficiently recent. It grows $k=\min(5,\lfloor(t-t_{clue})/180\rfloor)$ graph layers. By the BFS layer invariant this yields exactly the corridor-distance dilation of the seed set through $k$ edges. The representation makes a branch behind a corner plausible while a nearby square behind a sealed wall stays unreachable. The sector can contain several disconnected seed components. For each reachable candidate the score combines $-2$ times bounded travel distance, a 45-point recent-inspection penalty, a 12-point claim penalty, a 7-point junction/mouth bonus and a 4- or 16-point tip bonus. These are ordinal priorities. The game has no observation likelihood from which to infer calibrated posterior probabilities.

At an eligible junction the investigator filters out blocked, recently visited, inspected and recently glanced arms. For each remaining arm let $l$ be its unobstructed straight reach, capped at six. The scan scores $2l+12I_{closer}+8I_{learned\ alcove}$. The middle indicator requires the first neighbor to descend the bounded corridor field toward the focus. Ties follow the actor-and-cell rotation. A four-cell arm descending toward a clue scores 20; a six-cell arm with neither bonus scores 12. The chosen direction is remembered among four looks for 1,800 ms. Physical travel and High’s real visual range maintain the separate inspection memory. The scan marker and horizontal sprite facing expose part of this computation to the player. Low and Medium can glance without remotely clearing an arm.

A heard sequence can support a loop lesson only if it admits an ordered return on actual terrain. The game tries legal boundary cells in the first observed sector, expands within the present sector or forward into the next, and requires re-entry at the *same starting cell*. The sequence uses distinct sectors, so a visited cell has a unique stage; cell-only deduplication is valid. A dead-end out-and-back cannot pass by reusing the same boundary in reverse order. This is a compatibility test on coarse observations. It cannot prove which exact loop the human traversed. Deduplication by clue revision and the pack lesson cooldown keep multiple listeners from counting one event repeatedly. The behavior table under “Tactics learned within a run” specifies each trigger and unlocked counter.
