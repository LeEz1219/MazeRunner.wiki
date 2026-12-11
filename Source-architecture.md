# Source architecture and extension points

[[MazeRunner v5.4.5|Home]] · [Complete function index](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/01-SourceCode-Deepdive-and-%20Explanation.md) · [Browse all modules](https://github.com/LeEz1219/MazeRunner/tree/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/)

The game uses nine source directories. Start at [main.cpp](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/main.cpp) for executable selection, [Simulation.cpp](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/cli/Simulation.cpp) for a headless run or [Desktop.cpp](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/app/Desktop.cpp) for native startup. The same [difficulty profiles](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/core/Difficulty.hpp) configure both paths.

## Reading the modular source

The desktop, command line and test fixtures each own a [`Maze`](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/simulation/Maze.hpp) session. A session owns its [terrain](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/maze/MazeGraph.hpp), Director memory, monster memories, route workspace and one seeded generator. `Maze` methods span several files so that a change to scheduling, radio policy or rendering has a predictable home. Keep cross-system mutations in the simulation. Small decision objects borrow state for one call and can never outlive the session through a stored self-reference.

| If you are changing | Start here | Preserve |
|---|---|---|
| Generation or graph storage | [Generator](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/maze/MazeGenerator.cpp) and [graph](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/maze/MazeGraph.cpp) | Rebuild through `Maze::rebuild_graph()` after fixture edits. Calling the inner graph rebuild alone leaves session scratch stale. |
| Player controls or ties | [Player](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/simulation/PlayerController.cpp) and [scheduler](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/simulation/Maze.cpp) | One clock, monsters first on ties, immediate capture checks |
| Search and pursuit | [MonsterAI](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/MonsterAI.hpp), [Perception](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/Perception.cpp), [movement](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/MonsterMovement.cpp) | Search targets use private clues. Sight requires line of sight and the existing notice rule. |
| Global pressure | [Pacing](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/EncounterPacing.cpp), [reports](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/DirectorRadio.cpp), [pack](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/PackCoordinator.cpp) | Reports describe fixed sectors. Confinement widens them and Backstage suspends them. |
| Automatic play | [Planner](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/RoutePlanner.cpp), [forecast](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/ThreatForecast.cpp), [recovery](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/Recovery.cpp) | Predict on pack copies. Never draw from the live RNG in a forecast. |
| Appearance or UI | [Sprites](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/graphics/Sprites.hpp), [world](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/graphics/Renderer.cpp), [HUD](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ui/UiRenderer.cpp), [controls](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ui/UiState.cpp) | Renderer state stays on the context thread. Menu geometry and hit testing use the same logical coordinates. |

### Boundaries and incremental builds

`mazerunner_core` has no dependency on the presentation library, GLFW, GLEW or shaders. `mazerunner_cli` and `mazerunner_presentation` both consume it. The former provides argument parsing and simulation reporting. The latter owns CPU geometry, glyphs and menu state. `mazerunner_graphics` adds the desktop GL backend. The EGL tests compile the same renderer sources against test declarations and link the system GL implementation. This separation matters because GLEW may expand a GL function to a function pointer while the offscreen harness calls a symbol directly.

A player step publishes evidence through `Maze::publish_movement_hint`. A remote receiver gets a `LocationHint`. When it next needs a goal, `MonsterAI` borrows the map, pack, learned flags, search buffers, clock and RNG. The type has no player cell or session pointer. The graph reference is mutable for cached BFS queries. Terrain changes remain the generator's responsibility. The selected target goes to `MonsterMovement` with the batch reservations. The forecast invokes the movement rules on copied monsters, preserving the live pack and RNG. Adding an observation should begin with a test that distinguishes what two monsters could actually know.

Header edits can rebuild many consumers. Keep algorithm bodies in the owning implementation unless they need constant evaluation or are tiny hot accessors. The sprite registry uses inline C++17 constants with stable program-wide identity and references to complete drawings. An art edit recompiles its consumers without recompiling the simulation. When adding a source, register it in [CMake](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/CMakeLists.txt), the [direct build](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/scripts/build_direct.py) where needed, and the [release list](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/scripts/devkit-files.txt). Update the function links in the source guide and run the [verification procedure](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/04-Build-Test-and-Reproduce.md).

## Choosing a regression test

From the repository root after a [[CMake build|Building-the-game]], use a focused check while iterating.

| Change | Command |
|---|---|
| Radio sector privacy, cooldown or duty selection | `ctest --test-dir build/cmake -R "regression-(radio\|director\|v543a\|stalker)" --output-on-failure` |
| Planner, overlay or difficulty | `ctest --test-dir build/cmake -R "regression-(difficulty\|feedback\|v542)" --output-on-failure` |
| UI state, sprites or rendering | `ctest --test-dir build/cmake -R "regression-(visual\|ui)\|(render\|app)-egl" --output-on-failure` |

The two EGL cases require a compatible Linux build. Run the full suite before release. For a change expected to preserve behavior, also run the [[paired replay procedure|Headless-and-validation]].

## Performance considerations

Write $N=RC$ for rectangular storage, $V$ for the number of walkable cells, $E$ for undirected walkable adjacencies and $M$ for the number of monsters. The graph is undirected, unweighted for physical travel, and has maximum degree four, so $E\le 2V$. A graph theorem may cost $O(V+E)$ on an adjacency list while its implementation still initializes $N$ array entries. The following bounds distinguish those costs. [Carving and diversity](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/maze/MazeGenerator.cpp#L8) · [Bounded fields](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/maze/MazeGraph.cpp#L206) · [Director](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/EncounterPacing.cpp#L9) · [Scan](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/ai/Inspection.cpp#L26) · [Tactical player](https://github.com/LeEz1219/MazeRunner/blob/12f459fbf84a66f20c0f169e0b44db1ac39d10ea/src/solver/RoutePlanner.cpp#L47) A tactical claim about escape needs both this static model and an explicit model of actors and time.

### Runtime and memory ledger

Let $B_r$ be the number of cells in a radius-$r$ graph ball, $U$ the sweep union, $A$ the area of its seed rectangle, $P$ the size of the local buffer pool, $J$ the number of candidate circuit start cells, and $K$ the length of a reservation list. Costs below are per operation. Repeated calls on the same target can be cache hits.

| Operation | Work | Principal storage and qualification |
|---|---|---|
| Build adjacency, prune branches, certify routes | $O(N+E)$ per graph or certificate pass | $O(N+E)$ arrays and explicit stacks |
| Full reverse field | $O(N+E)$ cold, scan of at most 24 entries on hit | $O(N)$ per retained field, including externally held references |
| Bounded field | $O(P+B_r)$ with reusable storage on this degree-four graph | $O(N)$ per buffer, $O(N)$ extra initialization on allocation or epoch wrap |
| Hearing on one footstep | $O(M)$ broad checks plus at most one shared acoustic field for audibility | Local evidence processing, duties and lesson verification are additional work |
| Suspicion selection | $O(A+\lvert U\rvert(1+M+I))$ plus one local field | $I\le40$ retained inspections, $O(N)$ reusable stamps, $O(\lvert U\rvert)$ active list |
| Junction scan | Four arms, at most six straight steps each, plus one optional bounded focus field | Four remembered looks per actor and bounded visit/inspection history |
| Sector circuit | Expected $O(A+J(V+E))$ with hash-set membership and bounded sector history | One start search at a time with $O(V)$ frontier and visited set |
| Retreat plan | Full clue field if cold, then $O(K+B_{10}(1+K))$ | $K$ includes reservations, teammates and their short legs; linear membership, reusable $O(N)$ parent array |
| Weighted guidance rebuild | $O(N+25V+E+M\log(M+2))$ | One byte of entry cost per cell, 26 cyclic buckets, $O(N+E)$ worst-case arrays and pending relaxations |
| Beam after forecast | $O(H\,5B(M+L+\log(B+1)))$ for one pass | $B=64$, $H\le18$, $L$ bounded history/heat work; $O(HB)$ retained nodes and $O(N)$ reusable indices |
| Recovery search | Initialize $N$ entries, expand at most 4,096 cells through depth 32, plus scans of monsters and short histories per expansion | A later guidance build can still traverse the whole component |

Exact host time depends on allocator, cache reuse, topology, compiler and how many agents replan. In particular, the ten-step retreat cap does not bound the cost of a cold full-distance field. The balance table reports complete game outcomes and timeouts; it measures the combined policies rather than proving a human escape rate.
