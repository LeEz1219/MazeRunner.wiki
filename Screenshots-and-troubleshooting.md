# Screenshot gallery and troubleshooting

[[MazeRunner V5.4.6|Home]] · [Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/04-Build-Test-and-Reproduce.md) · [[Build the game|Building-the-game]] · [[Figma handoff|Redesigning-the-game]]

The designer can use the [monster gallery](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/monsters.png) to compare silhouettes and the [state example](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/states.png) to check the bar, chevron and short-lived scan diamond. There are nineteen captures. The instructions below cover reproducing them and testing a native desktop window.

## 10. Screenshots and their reproduction

The repository contains **19 PNG captures** produced by `tests/render_tests.cpp` through actual GL draw/readback. The harness initially emits uncompressed P6 PPM files. The Python runner converts them losslessly to PNG using its standard-library encoder. No image-generation model or external art editor produced these evidence images.

| PNG under `artifacts/screenshots/` | What it shows and how it was prepared |
|---|---|
| [setup.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup.png) | Default setup: Medium, width 31, height 21, five monsters, 1280×960 |
| [preset-33.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/preset-33.png) | Small selected; exact 33×33 values and one matching preset highlight |
| [preset-63.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/preset-63.png) | Standard selected; exact 63×63 values |
| [preset-101.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/preset-101.png) | Large selected; exact 101×101 values |
| [setup-small.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup-small.png) | Default form at **800×600 framebuffer**; “small” in this filename means window size, not the Small maze preset |
| [setup-wide.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup-wide.png) | Default form at 1600×600, checking uniform fit/letterboxing |
| [setup-portrait.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup-portrait.png) | Default form at 600×1000 offscreen, checking tall-aspect robustness |
| [setup-invalid.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/setup-invalid.png) | Width `999`, focused field, visible validation and disabled Start |
| [loading.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/loading.png) | Noninteractive maze-generation screen |
| [hud.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/hud.png) | Seed 8 at 12.400 s in the default Medium setup during physical withdrawal. |
| [pause.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/pause.png) | Pause menu drawn over the same measured 12,400-ms backstage state. |
| [result.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/result.png) | Genuine escape after regenerating the same Maze object with zero monsters. The static mesh is rebuilt for that terrain. |
| [states.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/states.png) | Monster state fixture with amber search bars and red hunting chevrons. |
| [showcase.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/showcase.png) | Hand-arranged 13×19 geometry/actor fixture, three hunting appearances, 1200×900 |
| [wide.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/wide.png) | Same showcase at 1600×600 |
| [portrait.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/portrait.png) | Same showcase at 600×1000 |
| [zoom.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/zoom.png) | Same showcase after two positive zoom steps (1.25² = 1.5625×) |
| [monsters.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/monsters.png) | Arranged 9×15 gallery with all ten hunting appearances, knight, and exit, 1500×1000 |
| [game.png](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/game.png) | Naturally generated **21 rows × 31 columns**, Medium, six monsters, seed 42, at 1,000 ms, without UI overlay; the overlay is drawn from the solver’s current cell |

The largest 501×501 map is also drawn and checked for GL errors, but no giant-map screenshot is saved by that test. The game/result screenshots are from real simulation states; the showcase/gallery intentionally position entities for inspection. `app_tests.cpp` separately injects a Caught outcome to verify result-screen routing, so that test is not evidence of a naturally occurring capture trajectory.

To regenerate all captures on the supported Linux harness:

```bash
python3 scripts/run_validation.py --graphics
```

For the HUD fixture, the tester launches with `--seed 8`, keeps the default Medium setup, presses G and watches the period from 12.200 to 13.600 seconds. The capture is at 12.400 simulated seconds.

Pixel-identical output can vary across GL drivers and rasterization environments. The tests check geometry, invariants, visibility, and color ranges rather than claiming universal screenshot hashes across platforms. The package hashes identify the supplied PNG bytes only.

![V5.4.6 result from a real zero-monster escape](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/screenshots/result.png)
### Refresh evidence after a source change

For a behavior-preserving change, the developer refreshes the source guide and registers new files in CMake and the [kit file list](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/devkit-files.txt). The developer can run these checks from a complete Linux checkout with the desktop build dependencies. The audit checks the current source digest against direct validation, replay and calibration records. It also checks the registered CTest suites and rejects mismatches against the pinned v5.4.4 reference.

```bash
python3 scripts/run_validation.py --all
python3 scripts/run_cmake_validation.py --generator Ninja --jobs 2 --figma
python3 scripts/run_calibration.py
python3 scripts/compare_replays.py --jobs 5 --output artifacts/results/replay-comparison.json
python3 scripts/audit_documentation.py
python3 tests/test_release_tools.py
```

Future intentional behavior changes need their own reviewed comparison criteria. The developer should keep the historical reference and its checksums available so developers can inspect the first divergence.

### Rebuild the release ZIP

Reproducing the published bytes requires a pristine checkout or extracted release. The archive script verifies the manifest first, sorts its entries, fixes ZIP timestamps and uses standard-library DEFLATE. Reproducing the exact compressed bytes also requires compatible zlib output. After a change or evidence rerun, the developer audits the new tree before packaging. New runtime measurements have their own hashes. The audit reports unlisted local files and excludes them from the kit. The developer controls membership by editing [scripts/devkit-files.txt](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/devkit-files.txt) before running the audit.

```bash
python3 scripts/verify_package.py
python3 scripts/package_devkit.py
```

The archive is written to `dist/MazeRunner-V5.4.6-Documentation-and-Validation.zip`. Its top-level folder is `MazeRunner-V5.4.6/`. Verification works from a fresh extraction with Python 3.9 or newer, without Git, network access or compiled binaries. The developer can compare the archive digest printed by the packager against the distributor's published SHA-256.
## 11. Native desktop acceptance checklist

After a native graphical build, the tester records the OS, architecture, compiler, GLFW and GLEW versions, graphics device, driver, source hash and seed selection. The following checks cover window behavior on each target platform.

1. **Startup.** A launch without arguments opens Setup without terminal prompts. The window and Setup show V5.4.6. The defaults are Medium, 31 × 21 and five monsters. Normal logs appear in the terminal when play starts.
2. **Presets.** The tester selects Small (33 × 33), Standard (63 × 63) and Large (101 × 101) in turn. Only the matching size is highlighted. Changing one dimension to a different valid odd value clears the highlight.
3. **Validation.** A dimension of `20` normalizes to `21` after focus changes and play starts. Empty fields, width `999` and count `11` produce a visible error and disable Start. Zero and ten monsters are both valid.
4. **Controls.** The tester checks the mouse, Tab, Shift+Tab, Enter and numeric editing. A press inside a button followed by release outside cancels activation. Click targets stay aligned after resizing and at high DPI. Esc while editing returns focus to Start. A second Esc on Setup has no effect.
5. **Loading and graphics.** A large maze with ten monsters displays Loading before play. The tester checks the black corridors, gray walls, knight, ring, exit and ten distinct monsters at close zoom. All monsters remain still for ten seconds without input while the HUD displays “MOVE OR PRESS G TO START”.
6. The player holds a direction key in a corridor. The knight steps immediately and continues until key release or a wall. Switching windows while holding the key must cancel movement after focus returns and play resumes. The HUD can show both SEARCH and HUNT counts. At close zoom, the tester checks gold, orange and red eyes, the amber search bar and the red hunting chevron.
7. **Automatic play.** The tester enables auto-solve with G and the HUD button. The route connects the current player location to the exit, updates as play progresses and turns amber when crossing a monster. Across suitable seeds, the logs show “Heard by”, “INTERCEPTING”, “SEARCHING”, bounded waiting, evasion, recovery and boldness. High can also produce “SPOTTED the player”.
8. **Pause and focus.** Both Esc and Pause freeze time and positions. The modal blocks movement. After several seconds the player can resume. Switching applications and returning requires explicit resume.
9. **Display.** The tester checks wheel and +/- zoom, Home to fit, wide and tall windows, aspect ratio, HUD separation and pointer alignment. Minimizing and restoring should cause no crash or GL error. A 501 × 501 maze should remain responsive without saturating a CPU core when vsync is disabled.
10. With zero monsters the tester can verify the escape screen, elapsed time and step count. Play Again reuses a fixed `--seed`. Other replays select fresh seeds. Change Setup returns the player to configuration.
11. **Shutdown.** The tester verifies an orderly exit through the UI, Q and the native window close control, and records any startup, shader, DLL or driver errors with the platform details.

## 12. Troubleshooting by symptom

“Direct .fig import is disabled” indicates that the selected executable lacks the optional reader. The developer checks the binary path and rebuilds with `MAZERUNNER_FIGMA=ON`. An unknown `--art` option indicates a build without the export reader. The `--help` output lists available options. If a drawing appears unchanged, the developer can inspect `--check-art` output for fallback, unsupported layers or duplicate filenames. Missing PNG or Expat libraries require the corresponding development packages and a new CMake configuration. The project root contains both `CMakeLists.txt` and `src`.

| Symptom | Likely cause and concrete check |
|---|---|
| Source file not found | The developer should confirm the working directory is the extracted package root and the file is under `src/`; check for an accidental `.cpp.txt` extension |
| `GL/glew.h` or `GLFW/glfw3.h` missing | The developer should install the development packages for the same compiler/architecture; do not use the test adapters for the real game |
| `std::clamp`, `string_view`, or other C++17 names missing | The developer should confirm `-std=c++17` is present and the compiler is sufficiently recent |
| Undefined GLFW/GLEW/GL symbols | The developer should check library spellings, source-before-library order, and matching static/DLL selection; use the platform-specific command rather than copying Linux flags to Windows/macOS |
| Windows executable cannot find a DLL | The developer should restore UCRT64 `bin` at the front of PATH or copy the matching non-system runtime DLLs next to the executable |
| Windows format/architecture mismatch | The developer should check x86-64 compiler, DLLs, and import libraries all come from UCRT64; do not mix 32-bit or MSVC artifacts |
| macOS incompatible architecture | The developer should check `uname -m`, `file` on the executable/libraries, and `brew --prefix`; avoid mixing Rosetta Intel and arm64 dependency trees |
| macOS library not loaded | The developer can inspect `otool -L`; ensure the linked Homebrew libraries exist on that machine rather than assuming a copied executable includes them |
| GLFW initialization/window creation failure | The developer should check the native desktop session and graphics driver; a display-less shell needs headless simulation or the separate EGL test harness |
| GLEW or OpenGL 3.3 capability failure | The developer can inspect the exact error and actual context/driver support; the source only tolerates its narrow documented no-GLX-on-Wayland loader case |
| EGL test initialization failure | The developer should check Linux Mesa surfaceless EGL availability and `libEGL.so.1`/`libGL.so.1`; native graphical GLFW can work even when this particular harness cannot |
| A test's expected outcome differs on another toolchain | The developer should preserve source/configuration, compare semantic invariants, and account for standard-library random-distribution differences; do not compare `compute_ms` |
| Large-map sprites look tiny | The player can zoom in because the 1× view fits the entire map, and a 101×101 grid gives each actor fewer screen pixels than a small map |
| `RUNNING` despite exit code zero | The simulation reached its duration ceiling. The outcome field determines whether the player escaped |
| Monsters do not move at the start | Intended since V5.4.2: they wait for the first move or auto-solve toggle; the HUD shows the start prompt |
| Esc does not quit | The player exits with Q outside text fields or the QUIT button |
| `Maze terrain changed without rebuild_graph()` | A debug build (no `NDEBUG`) detected code editing `grid` without calling `rebuild_graph()`. Terrain edits require a rebuild |
| Release build feels slower than expected on huge maps | The developer should confirm `-DNDEBUG` (or CMake `Release`) is used; without it the debug terrain hash runs every frame |
| No logs | The developer should remove `--quiet`; a GUI-only Windows subsystem build or output redirection also changes where logs are visible |
| Checksum verification fails after testing | The runner regenerates logs and screenshots. The developer can compare against a fresh checkout, or run `scripts/audit_documentation.py` to re-record an intended change |

## 13. Official dependency references

The commands in this guide target the modular source tree. The dependency references below were checked on **2026-11-17**. For reproducibility, the developer records the installed versions alongside each build.

| Reference | What it supports |
|---|---|
| [GLFW application build guide](https://www.glfw.org/docs/latest/build_guide.html) | Loader-header order, Unix metadata linking, macOS framework linkage, Windows `GLFW_DLL` |
| [GLFW compatibility notes](https://www.glfw.org/docs/latest/compat.html) | macOS core/forward-compatible contexts and platform OpenGL constraints |
| [Ubuntu GLFW development package](https://packages.ubuntu.com/noble/libglfw3-dev) | Ubuntu package identity for GLFW headers/development linkage |
| [Ubuntu GLEW development package](https://packages.ubuntu.com/noble/libglew-dev) | Ubuntu package identity for GLEW development files |
| [Apple Command Line Tools installation](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools) | `xcode-select --install` and the command-line toolchain alternative to full Xcode |
| [Homebrew installer](https://brew.sh/) and [installation documentation](https://docs.brew.sh/Installation) | Official installation options and Apple Silicon `/opt/homebrew` prefix |
| [Homebrew GLFW](https://formulae.brew.sh/formula/glfw), [GLEW](https://formulae.brew.sh/formula/glew), [pkgconf](https://formulae.brew.sh/formula/pkgconf) | Formula names and metadata-tool availability |
| [MSYS2 getting started](https://www.msys2.org/) | Native Windows toolchain installation entry point |
| [MSYS2 updates](https://www.msys2.org/docs/updating/) | Full upgrades and rerunning updates after core-process restart |
| [MSYS2 environments](https://www.msys2.org/docs/environments/) | UCRT64 prefix/toolchain/runtime distinction |
| [UCRT64 GLFW package](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-glfw) | Matching package, DLL and import-library files |
| [UCRT64 GLEW package](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-glew) | Matching package, DLL and import-library files |
| [CMake command-line manual](https://cmake.org/cmake/help/latest/manual/cmake.1.html) and [CTest manual](https://cmake.org/cmake/help/latest/manual/ctest.1.html) | Configure/build commands and test execution |
| [CMake FindGLEW](https://cmake.org/cmake/help/latest/module/FindGLEW.html) and [FindOpenGL](https://cmake.org/cmake/help/latest/module/FindOpenGL.html) | Imported graphics dependency targets |
| [Homebrew CMake](https://formulae.brew.sh/formula/cmake) and [Ninja](https://formulae.brew.sh/formula/ninja) | Native macOS build-tool packages |
| [MSYS2 UCRT64 CMake](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-cmake) and [Ninja](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-ninja) | Matching Windows build-tool packages |
