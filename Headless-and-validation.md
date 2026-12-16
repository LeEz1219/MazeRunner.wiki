# Headless simulation, tests and reproduction

[[MazeRunner V5.4.6|Home]] · [Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/04-Build-Test-and-Reproduce.md) · [[Build the game|Building-the-game]] · [[Screenshot gallery|Screenshots-and-troubleshooting]]

The artwork checks require a build with PNG/SVG and the optional Figma reader enabled. The simulation-only target does not need a graphics context. The archived Ubuntu build ran both configurations. [Open the validated matrix](https://github.com/LeEz1219/MazeRunner/actions/runs/49684499861).

## 6. Build and use headless simulation

A headless executable runs the same maze, monster, director, and auto-player logic without a window. It needs no GLFW/GLEW headers or graphics linkage because the command links only the CLI and simulation and defines `MAZERUNNER_HEADLESS` for dispatch. The developer can use it for reproducible experiments, automated tests, or machines without a display. `--simulate` enables auto-solving at time zero, which also releases the monsters, so play starts immediately.

### Ubuntu/Linux

From the package root after creating `build`:

```bash
g++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp -o build/maze-headless -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic -DMAZERUNNER_HEADLESS -pthread
./build/maze-headless --simulate 33 33 5 42 60000 --difficulty medium --quiet
```

### Apple Silicon macOS

```bash
clang++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp -o build/maze-headless -std=c++17 -O2 -DNDEBUG -arch arm64 -Wall -Wextra -Wpedantic -DMAZERUNNER_HEADLESS -pthread
./build/maze-headless --simulate 33 33 5 42 60000 --difficulty medium --quiet
```

### Windows CMD, with the UCRT64 PATH already selected

```bat
(echo src/main.cpp& for %D in (core maze simulation ai solver cli) do @for %F in (src\%D\*.cpp) do @echo src/%D/%~nxF) > build\headless.rsp
g++ -Isrc @build\headless.rsp -o build\maze-headless.exe -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic -DMAZERUNNER_HEADLESS -pthread
build\maze-headless.exe --simulate 33 33 5 42 60000 --difficulty medium --quiet
```

### Argument meanings and result interpretation

The positional form is:

```text
--simulate ROWS COLS MONSTERS SEED [LIMIT_MS] [--difficulty low|medium|high] [--verbose] [--quiet]
```

The first two values are **rows then columns**, whereas the setup summary displays **width × height**. In a square example they happen to match. `MONSTERS` is 0–10. `SEED` is an unsigned 32-bit integer from 0 to 4,294,967,295. The optional duration is a simulated-time ceiling in milliseconds, defaulting to 120,000 and bounded by the parser at 3,600,000. `--simulate` must be the first argument. Dimensions are validated and normalized by the Maze constructor; use 5–501 in supported runs.

The final line identifies version, difficulty, seed, dimensions, monster count, outcome, simulation time, automatic steps, withdrawal episodes, physical withdrawal steps, junction scans and host compute time. `ESCAPED` means escape, `CAUGHT` means collision, and `RUNNING` means the simulation limit was reached before either terminal outcome. All three are valid runs and return process exit code zero. Input/build/runtime failures return a nonzero status, generally one from the program's top-level exception handler. A benchmark must parse the outcome rather than counting exit code zero as a win.

The default log includes “Local footstep area”, “Heard by”, “Director: REPORT”, “Lead investigators”, “BACKSTAGE” and “WITHDRAWING”, and precision transitions with the current radio area, retasked monsters and released interceptors. Direct High sightings and hunt/search state transitions also appear when they occur. The `--verbose` flag adds individual monster moves.

`simulation_ms` is game time; `compute_ms` measures host processing time for the simulation advance, excluding generation. It varies with load, compiler, and machine. Exclude `compute_ms` when comparing deterministic output. The seed controls pseudorandom choices, not difficulty or a guaranteed maze shape across different C++ library implementations. `std::mt19937` is specified, but higher-level distributions/shuffle can differ between standard libraries. The developer should expect repeatability within the same source/settings/toolchain; validate invariants instead of requiring byte-identical cross-platform trajectories.

## 7. Automated test reproduction on Linux

### Step 1 — verify the committed package

Before running anything that overwrites committed results:

```bash
python3 scripts/verify_package.py
```

This verifies the manifest's payload hashes, the source identity, the exact four-document set, a source-matching link, explanation and rationale per function, local links, and the nineteen screenshots. It is an integrity/documentation check, not an additional gameplay simulation. It prints a success report or exits nonzero with a concrete mismatch. A modified source or regenerated log will intentionally differ from the committed manifest; after an intended change, `python3 scripts/audit_documentation.py` regenerates the coverage/audit records, `manifest.json`, and `SHA256SUMS`.

A separate checkout preserves the published evidence. A rerun replaces matching files under `artifacts/results` and `artifacts/screenshots`. This changes the recorded checksums while leaving production source intact.

### Step 2 — install test prerequisites

For Ubuntu with GCC already installed:

```bash
sudo apt install python3 cmake ninja-build libegl1 libgl1 libegl-mesa0 libgl1-mesa-dri libpng-dev libexpat1-dev
```

The portable regression target needs only Python and a C++17 compiler. The direct runner also builds an import-enabled CLI and needs libpng and Expat development packages. The graphics harness additionally uses Linux EGL/GL shared objects and Mesa's surfaceless path. It declares its small EGL/GL interface through the included test adapters, so it does not need the native GLFW development package to run offscreen. This deliberately tests another boundary from a real desktop-window build.

### Step 3 — run the full packaged validation

```bash
python3 scripts/run_validation.py --all
```

The script locates the package root from its own path, creates output directories, invokes the compiler directly, and stops on a failed command/assertion. It records the precise compiler/test commands, return codes, and elapsed host durations in `artifacts/results/validation-summary.json`. It uses Python's standard library only. The recorded run finished all checks successfully.

For a machine without the Linux offscreen graphics path, run only the portable portion:

```bash
python3 scripts/run_validation.py --core
```

To run only rendering/application checks after changing graphics:

```bash
python3 scripts/run_validation.py --graphics
```

For the CMake/CTest record and the escape-rate benchmark:

```bash
python3 scripts/run_cmake_validation.py
python3 scripts/run_calibration.py
```

The calibration runner builds a fresh optimized headless binary. Its defaults run 2,400 balance games, 540 ten-monster preset games, 400 default-setup games and 1,400 fresh-seed holdouts. `--seeds`, `--preset-seeds`, and `--holdout-seeds` control the row counts for a local experiment. `--jobs` limits simultaneous processes. The raw CSV is ordered by cohort, map, difficulty and seed even with multiple workers. Time ceilings and partial runs appear explicitly in the data. [Raw CSV](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration-runs.csv) · [Aggregate JSON](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration.json)

An explicit compiler can be selected with `--compiler g++`. If the local compiler/runtime cannot support the sanitizer configuration, `--skip-sanitizers` records that check as skipped. A skipped sanitizer is not equivalent to the bundled successful sanitizer result. The runner and its environment-report wording are intended for Linux; use the manual portable commands in the next section on macOS/Windows.

The graphics harness requests a real offscreen desktop-OpenGL core context via Mesa's surfaceless EGL platform and uses actual driver calls for shaders, buffers, draws, and readback. It is not a mock that accepts all drawing commands. Conversely, its GL/GLFW support headers are **test-only** adapters. The developer must never add `-Itests/support/...` to the normal graphical game build: doing so would replace real dependency headers and skip the actual dependency integration.

### Check the importer separately

After the full CMake build, the checker exercises PNG and SVG failures, exact placement, scale, layer priority and stale generated code. The second command compares all 19 captures per art source on Linux using Mesa. It also tests unsupported .fig input. The final test is longer and uses 100 seeds per preset and resolution.

```bash
python3 scripts/verify_art.py --game build/cmake/bin/maze-headless
LIBGL_ALWAYS_SOFTWARE=1 python3 scripts/check_art.py build/cmake/bin/maze-headless \
  --renderer build/cmake/bin/maze-render-tests
LIBGL_ALWAYS_SOFTWARE=1 ./build/cmake/bin/maze-visibility 100
```

For an independent comparison pass the previous executable and the new one to `python3 scripts/compare_gameplay.py` in that order. It compares nine verbose simulations, ignoring the version label and host computation time.

### What the runner executes

| Stage | Coverage and output |
|---|---|
| Headless compilation/help | C++17, `-O2`, `-Wall -Wextra -Wpedantic -Werror -pthread`; real CLI help |
| Full portable regressions | Nine separately selectable suites, including sector privacy and frame partition checks |
| Director traces | First report on 63×63 and a complete Medium relief/recovery cycle on the default rectangle |
| Sanitized regressions | Same suite with `-O1 -g -fsanitize=address,undefined` |
| Preset/profile smoke matrix | Sizes 33/63/101 × Low/Medium/High; ten monsters, seed 42, 1,000 ms; each case run twice |
| Graphical syntax | Desktop entry, callbacks and GL renderer syntax using declaration-only test headers; no native GLFW/GLEW link claim |
| Real-GL renderer | Shader compile/link, wall/actor visibility and palette, aspect, zoom, minimized targets, all ten variants, 501×501 mesh, screenshots |
| Application integration | Production `GameApplication`/callbacks with injected window data and real GL; loading, settings transfer, focus/pause, replay, results, failures, cleanup |

The sanitizer run sets `ASAN_OPTIONS=detect_leaks=0` and `UBSAN_OPTIONS=halt_on_error=1`. Address and undefined-behavior checks passed; **leak detection was disabled**, so this is not a leak-audit result. The sanitizer pass covers the portable suite, not the EGL/driver process or a native window session.

### Test-source map

| Test file | What to inspect or extend |
|---|---|
| [regressions.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/regressions.cpp) | Select a single suite or run all nine. Check approximate radio sectors up to 501×501. |
| [art_import.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/art_import.cpp) | Check catalog immutability, fallback, geometry and palette behavior |
| [visibility.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/visibility.cpp) | Count state changes in projected monster regions at two resolutions |
| [feedback_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/feedback_tests.cpp) | Start grace, hearing range, roam/hunt/search transitions, approximate hints, waits and invalid movement, full overlays, route diversity (with an independent A* oracle), core regressions, terminal logs |
| [director_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/director_tests.cpp) | Bounded waits, committed retreats, alternate-branch backtracking, hint privacy/expansion, relief recovery, no relief for an idle player, event partitioning |
| [difficulty_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/difficulty_tests.cpp) | Parsing/profile values, frozen-until-start monsters, exact movement/scent/report timings, all director profiles, exhaustive small-graph diversity checks, per-profile invariants |
| [v542_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/v542_tests.cpp) | Retained start grace, searching, interceptors, corridor sight, timing-aware blocking, generation fallback, terrain guard and searching-eye tests |
| [v543a_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/v543a_tests.cpp) | Radio delivery beyond hearing, quantized privacy and cooldowns, scent expiry and fallback, relief cycles, guard release/cap, weighted path detour and hearing through corridors |
| [visual_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/visual_tests.cpp) | Wall/sprite geometry, camera projection, silhouette uniqueness, inclusion of gameplay/profile regressions |
| [stalker_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/stalker_tests.cpp) | Checks paired retreat paths and forecast isolation, directional scan decisions, the pending-notice 447 ms bound, open and cut-open sector circuits, interrupted hunts, hidden-cell equivalence, failed local alcove inspections, pack jobs and replay timing. |
| [ui_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/ui_tests.cpp) | Release-label glyphs, 33/63/101 presets, dimensions/count validation, pointer and keyboard focus, DPI transform, transitions; top-level portable runner |
| [render_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/render_tests.cpp) | Real offscreen draw/readback, screenshot fixtures, actual shaders, sprite visibility, scan-marker direction and expiry, large-map mesh |
| [app_tests.cpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/app_tests.cpp) | Injected production callbacks, async loading, pauses, Esc never quitting, hold-to-move timing and release, replay seeding, real-GL UI/world composition, error recovery |
| [egl_test_context.h](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/egl_test_context.h) | Offscreen application-test context creation and destruction |

The regression runner links individual test translation units. Shared fixtures are declared in [Tests.hpp](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/Tests.hpp). Run all suites with `build/regressions` or pass one name such as `radio`, `director`, `visual` or `stalker`. Desktop startup and the production entry point are separate compilation units so tests need no source inclusion macros.

### Reproduce the cross-version comparison

The developer runs the following in a full Linux checkout with Python 3.9+ and GCC. The command pins the reference commit and checks its SHA-256 before compiling.

```bash
python3 scripts/compare_replays.py --jobs 5 --output artifacts/results/replay-comparison.json
```

For a ZIP or shallow checkout supply `--reference path/to/mazerunnerV5.4.4.cpp` from [the reference revision](https://github.com/LeEz1219/MazeRunner/blob/913fce2024cc9df77da5c0508649aa8a723d3cbf/src/mazerunnerV5.4.4.cpp). The developer can use `--seeds 2` for a quick local experiment and omit `--output` to keep release evidence intact. The full comparison uses seeds 1–100 for every size (33, 63, 101), difficulty and monster count (0, 1, 5, 10), up to 60 simulated seconds. Twelve extra cases exercise 5×5, 21×31, even 32×62 inputs and 501×501 on each difficulty. The maximum-size cases run for five seconds.

The [probe](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/replay_probe.cpp) records initial terrain and spawns, samples state every 40 simulated ms and hashes the full verbose event stream. Each case compares outcome, elapsed game time, successful moves, actor intentions and timing, overlays, Director pressure and learning, plus event fingerprints. The script exits nonzero on any mismatch and includes up to ten examples. These are sampled observations and hashes, not a proof over every possible input. The same compiler and standard library must build both sides. Timings include process startup and tracing, and concurrent durations overlap. The developer can use them to flag possible regressions for investigation.

### Reproduce a withdrawal and a junction scan

The tester selects the default five-monster Medium setup with seed 8 and presses G. At 12.400 simulated seconds the HUD reads `BACKSTAGE M57 | RADIO 2 | 21X25`. The retreating actor has taken its first step. Backstage ends at 13.600 s. For a complete replay ending in escape use seed 26 below.

For an isolated check, `test_suspicion_scan` in the portable suite arranges a lead at a known junction, verifies one pause, then advances one monster period and checks a physical step. `test_scan_marker` in the EGL suite compares the left and right diamond on a rendered monster and checks its disappearance at expiry. The developer can run `ctest --test-dir build/cmake -R '^(regression-stalker|render-egl)$' --output-on-failure` on an EGL-enabled build. [Portable fixtures](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/stalker_tests.cpp) · [Rendering fixture](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/tests/render_tests.cpp)

## 8. Manual portable tests on macOS and Windows

These commands compile the same core suite without the Linux-specific EGL harness. They are provided for local execution; there are no bundled macOS/Windows result logs claiming they passed.

### macOS with Apple Silicon

```bash
cmake -S . -B build/portable -DCMAKE_OSX_ARCHITECTURES=arm64 -DMAZERUNNER_BUILD_GRAPHICS=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build/portable --parallel
ctest --test-dir build/portable --output-on-failure
```

For a sanitizer run configure a separate Debug directory with `-DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"`, build and repeat CTest.

### Windows CMD with the UCRT64 tools selected

```bat
cmake -S . -B build/portable -G Ninja -DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe -DMAZERUNNER_BUILD_GRAPHICS=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build/portable --parallel
ctest --test-dir build/portable --output-on-failure
```

## 9. Recorded V5.4.6 results

| Evidence | Recorded result |
|---|---|
| [Direct runner](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/validation-summary.json) | All 32 recorded commands passed, including two director scenarios. Logs contain exact arguments, return codes and timings. |
| [Portable regressions](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/gameplay-and-ui.log) | All nine suites passed with 5,995,228 assertions. Counts are per suite. |
| [ASan/UBSan](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/sanitizers.log) | Same portable suite passed with address and undefined-behavior instrumentation. Leak detection was disabled. |
| [Application](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/app.log) | Real GL drawing, injected GLFW events, stale key cancellation, time partitioning, async generation and error recovery passed. “Injected generation failure” is the intentional recovery fixture. |
| [Rendering](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/render.log) | OpenGL 4.5 core, Mesa llvmpipe. Real shader compilation, geometry, depth, aspect ratio, all ten appearances, zoom and maximum-size mesh passed. |
| [Ubuntu CTest](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/cmake/validation.json) | Graphical and headless Release builds with warnings as errors. Ubuntu 24.04 passed all 26 export-only tests and all 29 tests with the .fig reader. The archived logs are from the full build. [Run and artifact identifiers](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/ubuntu-ci.json) |
| [Import verification](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/final-rebuild.log) | 48 CLI checks, twelve approved sprites, 4,800 matched material cells, three valid and eight invalid input fixtures. |
| [Rendered comparisons](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/render-match.log) | 19 captures per source. Recoloring the goblin changed Setup and the gallery. |
| [State visibility](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/vision.log) | All 6,000 sampled placements changed pixels between searching and hunting. This measures pixel changes rather than player recognition. |
| [V5.4.5 comparison](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/validation/gameplay.log) | Nine verbose 30-second simulations agreed after excluding the label and host compute time. |
| [Seed-by-seed games](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration-runs.csv) | 4,740 rows with map, seed, profile, result, simulated time and move count. |
| [Paired replays](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/replay-comparison.json) | 3,612 identical pairs, 7,224 executions on the same toolchain. |
| [Documentation coverage](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/documentation-coverage.json) | All 288 indexed functions and special members linked to their definitions with purpose and rationale. |

### Reproduce the two director examples

From the root, the developer first runs the headless direct build or `python3 scripts/run_validation.py --core`. The runner places the CLI at `build/maze-headless`. With CMake use `build/cmake/bin/maze-headless` for the build directory in section 2.

```bash
./build/maze-headless --simulate 63 63 5 42 50 --difficulty medium
./build/maze-headless --simulate 21 31 5 26 32000 --difficulty medium
```

At 40 ms all five remote monsters receive the first radio sector and one takes the lead. The second run shows confinement, a physical withdrawal and a return to normal precision before escape.

| Time | Default Medium setup, seed 26 |
|---|---|
| 4.000 s | Confinement triggers relief and widens the radio footprint to 21×25. |
| 21.800 s | Menace reaches 78. Monster 3 receives a withdrawal toward row 12, column 3. |
| 23.200 s | Backstage ends at menace zero. |
| 29.400 s | Sustained escape from confinement restores normal clue precision. |
| 30.800 s | The solver escapes after 330 moves. The pack recorded nine withdrawal steps and four junction scans. |

[First report](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/director-radio.log) · [Encounter trace](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/director-relief.log)

### Exact preset smoke outcomes

Every entry uses ten monsters and seed 42. Two invocations produced identical state and step counts through 1,000 simulated milliseconds after excluding host compute time. These short runs check reproducibility. The longer benchmark below measures escape frequency.

| Map | Difficulty | Outcome at 1,000 ms | Successful moves | Repeat identical |
|---|---|---|---:|---|
| 33×33 | Low | RUNNING | 23 | Yes |
| 33×33 | Medium | RUNNING | 25 | Yes |
| 33×33 | High | RUNNING | 22 | Yes |
| 63×63 | Low | RUNNING | 25 | Yes |
| 63×63 | Medium | RUNNING | 25 | Yes |
| 63×63 | High | RUNNING | 25 | Yes |
| 101×101 | Low | RUNNING | 25 | Yes |
| 101×101 | Medium | RUNNING | 25 | Yes |
| 101×101 | High | RUNNING | 25 | Yes |

### Escape rate and seed protocol

The two five-monster square calibration maps produced Low 748/800 (93.50%), Medium 532/800 (66.50%), High 262/800 (32.75%). The rectangular Medium setup escaped in 264/400 runs on seeds 401–800 and 144/200 on seeds 1201–1400. The ten-monster presets use a 120-second ceiling. [Per-map results](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/02-AI-Design-Deepdive.md) · [Benchmark runner](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/run_calibration.py)
