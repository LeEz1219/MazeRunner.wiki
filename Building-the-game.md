# Build on Ubuntu, Apple Silicon or Windows CMD

[[MazeRunner V5.4.6|Home]] · [Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/04-Build-Test-and-Reproduce.md) · [Download the V5.4.6 developer kit](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/dist/MazeRunner-V5.4.6-Documentation-and-Validation.zip) · [[Source map|Source-architecture]]

[Download the Figma starter pack](https://raw.githubusercontent.com/LeEz1219/MazeRunner/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/design/MazeRunner-v5.4.6-Figma-starter.zip) · [[Figma handoff|Redesigning-the-game]]

**Ubuntu quick start.** In a clone, use `cd "$(git rev-parse --show-toplevel)"` from inside the checkout. In the developer ZIP, enter the extracted `MazeRunner-V5.4.6` folder. In both cases run `ls CMakeLists.txt src/main.cpp scripts/import_art.py`. All three paths must exist. You can name the directory anything. There is no separate `V5.4.5` or `src` directory to enter before compiling. Use section 2 for CMake or section 3 for direct GCC.

## 1. Package contents and starting directory

Extract the developer ZIP and enter `MazeRunner-V5.4.6`, or enter `MazeRunner` in a repository checkout. This is the **package root**. It contains the four numbered guides alongside `CMakeLists.txt`, `src`, `tests`, `scripts` and `artifacts`.

| Path | Purpose |
|---|---|
| [01-SourceCode-Deepdive-and- Explanation.md](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/01-SourceCode-Deepdive-and-%20Explanation.md) | Intermediate/graduate C++ guide to ownership, scheduling, invariants and all 288 indexed functions and special members |
| [02-AI-Design-Deepdive.md](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/02-AI-Design-Deepdive.md) | Monster senses, pack learning, Director pacing, solver forecasts, graph proofs, runtime and measured balance |
| [03-Graphics-Design.md](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/03-Graphics-Design.md) | Procedural walls, sprites, projection, UI, bitmap type and a Figma-to-C++ asset handoff |
| [src/](https://github.com/LeEz1219/MazeRunner/tree/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/src/) | Shared simulation, command line, UI model, rendering and desktop integration |
| [CMakeLists.txt](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/CMakeLists.txt) | C++17 graphical/headless targets; portable and EGL CTest registration |
| [tests/](https://github.com/LeEz1219/MazeRunner/tree/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/tests/) | Independent regression sources, paired replay probe, rendering and application checks |
| `tests/support/` | Narrow test-only GL/GLFW declarations/adapters |
| [scripts/build_direct.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/build_direct.py) | Compile each module and link a selected Linux validation target independently of CMake |
| [scripts/run_validation.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/run_validation.py) | Linux build/test runner and screenshot conversion |
| [scripts/compare_replays.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/compare_replays.py) | Match deterministic fingerprints against the frozen baseline |
| [scripts/run_cmake_validation.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/run_cmake_validation.py) | Real CMake configure/build/CTest run with recorded logs |
| [scripts/run_calibration.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/run_calibration.py) | Square calibration, presets, default setup, and fresh square and rectangular holdouts, with one row per game |
| [scripts/import_art.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/import_art.py) | Generate or verify the twelve embedded defaults with the compiled checker |
| [scripts/verify_art.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/verify_art.py) and [scripts/check_art.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/check_art.py) | Exercise import policy, offline Figma examples and rendering equivalence |
| [scripts/compare_gameplay.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/compare_gameplay.py) | Compare nine verbose simulations with V5.4.5 |
| [.github/workflows/art.yml](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/.github/workflows/art.yml) | Ubuntu builds with direct Figma support enabled and disabled |
| [scripts/package_devkit.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/package_devkit.py) | Verify and package a deterministic ZIP from the release manifest |
| [.github/workflows/validate.yml](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/.github/workflows/validate.yml) | Repeat Ubuntu graphical and headless CMake validation on relevant repo pushes |
| [scripts/audit_documentation.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/audit_documentation.py) | Regenerates the documentation coverage/audit records and package checksums |
| [scripts/verify_package.py](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/scripts/verify_package.py) | SHA-256 integrity and function-guide coverage verification |
| [manifest.json](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/manifest.json) and [SHA256SUMS](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/SHA256SUMS) | Package provenance and payload checksums |
| `artifacts/results/` | Raw logs, exact commands, environment, smoke results, CMake record, calibration results, and documentation audit |
| [art](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/art/README.md) and [design](https://github.com/LeEz1219/MazeRunner/tree/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/design/) | Reference PNG, SVG and .fig examples, generator masters, palette and the V5.4.6 Figma starter pack |
| [validation](https://github.com/LeEz1219/MazeRunner/tree/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/validation/) | Import checks, rendering comparisons, visibility results and the V5.4.5 CLI comparison |
| `artifacts/screenshots/*.png` | Nineteen fresh rendering captures |

Compiled executables, temporary PPM images, dependency packages, and private authoring files are deliberately absent from the repository. Reproduction creates its own `build/` directory and can regenerate PPM/PNG captures. The default artwork and glyphs are embedded. Optional local overrides are read once at launch. GLFW/GLEW and the platform's OpenGL implementation remain external runtime dependencies for the graphical binary.

The release contains **41 C++ implementation files and 29 headers** in `src/`. The manifest identifies this entire tree with SHA-256. The verifier hashes each relative POSIX path in sorted order, a zero byte, then the raw 32-byte digest of that file. The [checksum ledger](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/SHA256SUMS) also lists each file separately.

If your editor adds a byte-order mark or converts LF newlines to CRLF, the checksum changes even when C++ behavior does not. Keep the packaged source unchanged when reproducing the recorded artifact identity. A terminal's width or soft wrapping does not change physical source line numbers.

### What each build needs

| Build | Required components | Opens a window? |
|---|---|---|
| Graphical game | C++17 compiler, threading support, GLFW, GLEW, desktop OpenGL 3.3 core or later. Default CMake builds also use libpng and Expat. | Yes |
| Headless simulation | C++17 compiler and standard-library/threading support | No |
| Portable gameplay/UI-state tests | Same C++17 toolchain; included test sources | No |
| Included offscreen render/application harness | Linux, EGL surfaceless Mesa support, desktop GL libraries | Offscreen only |

The headless target links the same simulation as the desktop and omits the presentation libraries. The graphical game starts in the in-game setup screen, so a player need not answer terminal prompts. Starting from a terminal is still useful because state logs remain enabled by default.

Add `-DNDEBUG` to release builds, as the commands below do. Without it, the game also hashes the terrain on every `advance_to` call (once per frame) to catch edits made without `rebuild_graph()`. That debug guard is cheap on small maps but measurable on 501×501.

## 2. CMake build on all three platforms

The repository includes [CMakeLists.txt](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/CMakeLists.txt). Use **CMake 3.20 or newer** and a C++17 compiler. CMake generates the build system, `cmake --build` compiles its targets, and CTest runs the registered checks. These commands are an alternative to the direct compiler instructions below, not an additional required compilation pass.

The supplied configuration builds `mazerunner` (graphical game), `maze-headless` (simulator), and `maze-regressions` (the portable gameplay/UI suite). On Linux, when `libEGL` and `libGL` are found, it also builds `maze-render-tests` and `maze-app-tests`, the real-OpenGL offscreen suites. Executables go under the selected build directory's `bin/`. The graphical executable is named `mazerunnerV5.4.6` (from the full release label), with `.exe` appended on Windows. The other executable names match their target names. CMake uses project version 5.4.6 for `MAZERUNNER_RELEASE`. This label supplies `MAZERUNNER_VERSION` in the game, window title, logs and CLI help. The Windows game deliberately retains its console so state logs remain visible.

### Ubuntu: configure, build, test, run

This first build enables PNG and SVG support. Direct reading of a supported `.fig` is an optional feature with additional dependencies. Use the second block for that feature.

From the extracted package root:

```bash
sudo apt update
sudo apt install cmake ninja-build build-essential libglfw3-dev libglew-dev libgl1-mesa-dev libegl-dev pkg-config libgl1-mesa-dri libpng-dev libexpat1-dev python3
cmake --version
cmake -S . -B build/cmake -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/cmake --parallel
ctest --test-dir build/cmake --output-on-failure
./build/cmake/bin/mazerunnerV5.4.6 --seed 42
```

### Ubuntu with offline Figma import

These commands build the full game from a clean project root. The two checks run without a window. The final command starts the game with the blue goblin. Close it before trying another artwork source.

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build python3 pkg-config \
  libglfw3-dev libglew-dev libgl1-mesa-dev libegl-dev libgl1-mesa-dri \
  libpng-dev libexpat1-dev libarchive-dev libzstd-dev zlib1g-dev
cmake -S . -B build/cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DMAZERUNNER_ART=ON -DMAZERUNNER_FIGMA=ON -DBUILD_TESTING=ON
cmake --build build/cmake --parallel 2
cmake --build build/cmake --target check-art
ctest --test-dir build/cmake --output-on-failure
game=./build/cmake/bin/mazerunnerV5.4.6
"$game" --check-art design/masters --strict
"$game" --check-figma art/MazeRunner-Monsters.fig
"$game" --art art/Examples/Blue-Goblin.fig --strict --seed 42
```

Check `"$game" --help` for the direct import line. On the same seed, compare `"$game" --builtin --seed 42` with `"$game" --art art/PNG --strict --seed 42`. For a single replacement use `"$game" --art art/PNG/goblin.png` without strict mode. The [integration guide](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/03-Graphics-Design.md#preview-and-approve-artwork) explains file discovery, validation, the two compatibility aliases and how to ship a new default. The optional reader targets ten named frames made from rectangles. It cannot open arbitrary Figma documents or cloud links.

For the default PNG and SVG build after using this directory, pass `-DMAZERUNNER_FIGMA=OFF` explicitly or configure an empty build directory. CMake remembers the earlier selection. For a built-in-only game use `-DMAZERUNNER_ART=OFF -DMAZERUNNER_FIGMA=OFF`. On macOS and Windows the CMake recipes below use the default PNG and SVG route. Their direct compiler recipes use only the compiled roster. The optional reader also requires libarchive, zstd and zlib development files on those platforms.


If CMake is older than 3.20, update it before configuring. The supplied file locates OpenGL and GLEW through imported targets. It first looks for GLFW's CMake package; if that is unavailable, it tries `pkg-config` metadata for GLFW 3.3 or later. Failure to find development dependencies is a configuration error, not a reason to use the test-only GL headers for the desktop build.

### Apple Silicon macOS: native arm64 build

Install Apple's command-line tools and native Homebrew as described in the macOS section below, then run in Terminal from the package root:

```bash
brew install cmake ninja glfw glew pkgconf libpng expat
cmake -S . -B build/cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build/cmake --parallel
ctest --test-dir build/cmake --output-on-failure
./build/cmake/bin/mazerunnerV5.4.6 --seed 42
```

The prefix helps CMake locate the native Homebrew dependencies, and `arm64` avoids silently producing an Intel build. `OpenGL::GL` supplies the platform-specific framework linkage; do not add Linux's `-lGL` manually. This still produces a command-line executable using installed libraries, not a bundled or signed `.app`.

### Windows CMD: UCRT64 with Ninja

Install/update MSYS2 and its GCC/GLFW/GLEW packages using the Windows section below. Then, in CMD, install CMake and Ninja from that same UCRT64 environment:

```bat
set "MSYSTEM=UCRT64"
"C:\msys64\usr\bin\bash.exe" -lc "pacman -S --needed mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-libpng mingw-w64-ucrt-x86_64-expat"
set "PATH=C:\msys64\ucrt64\bin;%PATH%"
cd /d "%USERPROFILE%\Downloads\MazeRunner"
cmake -S . -B build/cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64
cmake --build build/cmake --parallel
ctest --test-dir build/cmake --output-on-failure
build\cmake\bin\mazerunnerV5.4.6.exe --seed 42
```

These are CMD commands, including the explicit Bash invocation for package management. Selecting `Ninja` and the UCRT64 compiler avoids accidentally combining Visual Studio/MSVC with MinGW libraries. Keep the UCRT64 `bin` directory on PATH while running so the matching GLFW, GLEW, and GCC runtime DLLs can be found. CMake does not automatically copy those DLLs into the output directory; the existing Windows DLL instructions still apply.

### Options and test scope

| CMake cache option | Default | Effect |
|---|---|---|
| `MAZERUNNER_BUILD_GRAPHICS` | `ON` | Build the GLFW/GLEW/OpenGL desktop game; disable to remove those dependency searches |
| `MAZERUNNER_BUILD_HEADLESS` | `ON` | Build the simulation executable with `MAZERUNNER_HEADLESS` |
| `BUILD_TESTING` | `ON` | Register the portable regression suite, CLI help, and nine preset/profile smoke cases when their targets/sources are present |
| `MAZERUNNER_EGL_TESTS` | `ON` | On Linux, also build and register the real-OpenGL render and application suites when `libEGL`/`libGL` are found; skipped with a status message otherwise |
| `MAZERUNNER_WARNINGS_AS_ERRORS` | `OFF` | Add `/WX` or `-Werror` for stricter compiler checking |
| `MAZERUNNER_ART` | Follows graphics on first configure | PNG and SVG import with libpng and Expat |
| `MAZERUNNER_FIGMA` | OFF | Adds archive, Kiwi and frame code. Also enables `MAZERUNNER_ART`. |
| `CMAKE_BUILD_TYPE` | `Release` for single-configuration generators | Choose optimization/debug settings; it does not change game difficulty |

For a dependency-free headless build on Linux or macOS with Ninja installed:

```bash
cmake -S . -B build/headless -G Ninja -DCMAKE_BUILD_TYPE=Release -DMAZERUNNER_BUILD_GRAPHICS=OFF
cmake --build build/headless --parallel
ctest --test-dir build/headless --output-on-failure
./build/headless/bin/maze-headless --simulate 33 33 5 42 60000 --difficulty medium --quiet
```

On Windows CMD, retain the explicit UCRT64 compiler choice:

```bat
cmake -S . -B build/headless -G Ninja -DCMAKE_BUILD_TYPE=Release -DMAZERUNNER_BUILD_GRAPHICS=OFF -DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe
cmake --build build/headless --parallel
ctest --test-dir build/headless --output-on-failure
build\headless\bin\maze-headless.exe --simulate 33 33 5 42 60000 --difficulty medium --quiet
```

With Python, both executables and Linux EGL, the default build registers **26 CTest cases**. They include nine regression suites, nine smoke runs, CLI help, two GL suites, visibility and four artwork checks. Enabling direct Figma import adds two CLI cases and an EGL fixture for **29**. Without EGL the corresponding counts are 23 and 25. A headless-only build with no artwork and no EGL has 19. Use `ctest --test-dir build/cmake -N` to inspect your own configuration.

Use a complete checkout or extracted kit. The old `MAZERUNNER_SOURCE` single-file override was retired with the versioned source filename. Use a fresh build directory when migrating. The stable filenames remain the same on subsequent version bumps.

The [artwork workflow](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/.github/workflows/art.yml) builds with and without `--figma`. Ubuntu CI invokes `python3 scripts/run_cmake_validation.py --generator Ninja --jobs 2`. [Hosted validation](https://github.com/LeEz1219/MazeRunner/actions/runs/49684499861) · [CMake results](https://github.com/LeEz1219/MazeRunner/blob/c7fb3d9414fee2111b13a907b5e7dd5b28628bc8/artifacts/results/cmake/validation.json)

## 3. Ubuntu Linux: direct compiler build

These instructions use Ubuntu's native packages and Bash. A current desktop installation with working graphics drivers is assumed. The Ubuntu package index lists the GLFW and GLEW development packages used here; GLFW's official build guide explains `pkg-config`-based linking. See the primary references at the end.

### Step 1 — install the compiler and graphics development packages

Open Terminal and run:

```bash
sudo apt update
sudo apt install build-essential libglfw3-dev libglew-dev libgl1-mesa-dev pkg-config libpng-dev libexpat1-dev libarchive-dev libzstd-dev zlib1g-dev python3
```

`build-essential` provides the GNU C++ toolchain. The `-dev` packages supply headers and linker metadata; merely having a runtime library is insufficient to compile. If Ubuntu reports that a package from Universe is unavailable, enable that repository and retry the installation:

```bash
sudo add-apt-repository universe
sudo apt update
sudo apt install libglfw3-dev libglew-dev
```

On a minimal image where `add-apt-repository` is missing, install `software-properties-common` first. A normal desktop installation commonly already has the repository enabled.

### Step 2 — enter the extracted package and verify dependencies

Stay at the package root from section 1. Use quotes around any path containing spaces.

```bash
ls CMakeLists.txt src/main.cpp
mkdir -p build
g++ --version
pkg-config --modversion glfw3 glew
sha256sum --check SHA256SUMS
```

Check that each listed file passes. `pkg-config` should print versions for both libraries. If it cannot find `glfw3` or `glew`, resolve that installation issue before compiling.

### Step 3 — compile the desktop game

For full local import support use this command. Both feature definitions and both source directories matter. The output path is `build/mazerunnerV5.4.6` for direct GCC. CMake uses `build/cmake/bin/mazerunnerV5.4.6`.

```bash
mkdir -p build
g++ -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic -pthread \
  -DMAZERUNNER_ART -DMAZERUNNER_FIGMA -DGLEW_NO_GLU -DGLFW_INCLUDE_NONE -Isrc \
  src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp \
  src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp src/ui/*.cpp \
  src/graphics/*.cpp src/app/*.cpp src/art/*.cpp src/fig/*.cpp \
  -o build/mazerunnerV5.4.6 \
  -lglfw -lGLEW -lGL -lpng -lexpat -larchive -lzstd -lz
./build/mazerunnerV5.4.6 --check-figma art/MazeRunner-Monsters.fig
./build/mazerunnerV5.4.6 --art art/Examples/Blue-Goblin.fig --strict
```

For a parallel build with the same feature set use `python3 scripts/build_direct.py desktop --figma --jobs 2`. Omit `--figma` for PNG and SVG only.

#### Built-in-only alternatives

Use either command below only if you want to omit all runtime file readers. These commands overwrite the same output path.

```bash
g++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp src/ui/*.cpp src/graphics/*.cpp src/app/*.cpp -o build/mazerunnerV5.4.6 -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic $(pkg-config --cflags glfw3 glew) $(pkg-config --libs glfw3 glew) -lGL -pthread
```

The shell expands the two `pkg-config` expressions into this installation's include/link flags. Source/object inputs precede libraries so the linker can resolve references correctly. `-pthread` supports the asynchronous generation worker, the frame limiter, and the standard threading runtime. `-O2 -DNDEBUG` is a release-style configuration; it is not a difficulty setting. No `-march=native` is used, avoiding an unnecessary CPU-specific instruction requirement.

If package metadata is unavailable but the normal Ubuntu development packages are installed, the equivalent explicit-library command is:

```bash
g++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp src/ui/*.cpp src/graphics/*.cpp src/app/*.cpp -o build/mazerunnerV5.4.6 -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic -lglfw -lGLEW -lGL -pthread
```

Use either command, not both as successive mandatory steps. Successful compilation normally returns to the prompt without output. The result is a Linux executable, not a Windows `.exe` or macOS application.

### Step 4 — launch and inspect

```bash
./build/mazerunnerV5.4.6
```

Select difficulty, a preset or custom dimensions, and monster count. Start opens a loading screen, then the maze. Monsters stay still until your first move or until you press G; the HUD says "MOVE OR PRESS G TO START" until then. Hold a movement key to keep walking. Esc pauses and resumes but never quits; use Q or the QUIT button. For a repeatable initial maze and fixed-seed replays:

```bash
./build/mazerunnerV5.4.6 --seed 42 --difficulty medium
```

`42` is simply an example seed, not a special balance parameter or a required value. The difficulty option preselects the card; the user can still change it in setup. To preserve detailed diagnostics while playing:

```bash
./build/mazerunnerV5.4.6 --seed 42 --verbose 2>&1 | tee desktop-session.log
```

`--quiet` suppresses normal state logs, while `--verbose` adds individual monster-step reports. Omit `--quiet` if you want to inspect pursuit and player state. To inspect shared-library resolution:

```bash
ldd build/mazerunnerV5.4.6
```

Investigate any `not found` entry before debugging gameplay. Launching over SSH without a usable display is different from building successfully; use headless mode for simulation-only work in that environment.

## 4. macOS on M-series Apple Silicon

This path builds a native **arm64** executable with Apple's Clang and Homebrew dependencies. It does not produce an Intel binary, a universal binary, or a self-contained `.app` bundle. The source already requests a forward-compatible OpenGL core context under `__APPLE__`; that is not an edit you need to make.

GLFW documents Apple's core-profile context requirements and OpenGL limitations. OpenGL is deprecated on macOS, so treat the local graphical launch and driver check as part of verification rather than inferring it from a successful Linux test. The current source targets OpenGL 3.3/GLSL 3.30 and does not require a newer GL feature level.

### Step 1 — use a native Apple Silicon Terminal and install compiler tools

In Terminal:

```bash
uname -m
xcode-select --install
```

`uname -m` should report `arm64` for this workflow. If it reports `x86_64` on an M-series Mac, the terminal may be running under Rosetta; use a native terminal before installing a second, incompatible dependency set. Complete Apple's installer dialog if offered. If a suitable Xcode/toolchain is already installed, the command may report that tools are already available.

Verify the active compiler and developer directory:

```bash
xcrun clang++ --version
xcode-select -p
```

Apple's Command Line Tools package is sufficient for this command-line build; full Xcode is not required solely to compile this file.

### Step 2 — install Homebrew and the graphics libraries

If Homebrew is absent, use the current installer from [brew.sh](https://brew.sh/) or its official `.pkg` option. The published shell installer is:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow its displayed installation steps. The standard Apple Silicon prefix is `/opt/homebrew`. For the current terminal session:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
brew install glfw glew pkgconf
brew --prefix
pkg-config --modversion glfw3 glew
```

Follow Homebrew's printed shell-profile instructions if you want its tools available in future terminals. `pkgconf` supplies the `pkg-config` command. Keep the compiler target, GLFW, and GLEW architectures consistent; do not combine an Intel `/usr/local` library set with an arm64 compilation.

### Step 3 — compile for arm64

```bash
ls CMakeLists.txt src/main.cpp
mkdir -p build
shasum -a 256 --check SHA256SUMS
clang++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp src/ui/*.cpp src/graphics/*.cpp src/app/*.cpp -o build/mazerunnerV5.4.6 -std=c++17 -O2 -DNDEBUG -arch arm64 -Wall -Wextra -Wpedantic $(pkg-config --cflags glfw3 glew) $(pkg-config --libs glfw3 glew) -framework OpenGL -pthread
```

The OpenGL framework is the macOS counterpart of Linux's `-lGL`. The package metadata provides the library search paths and GLFW/GLEW linkage. If you need an explicit-path fallback for a standard Homebrew installation, use:

```bash
clang++ -Isrc src/main.cpp src/core/*.cpp src/maze/*.cpp src/simulation/*.cpp src/ai/*.cpp src/solver/*.cpp src/cli/*.cpp src/ui/*.cpp src/graphics/*.cpp src/app/*.cpp -o build/mazerunnerV5.4.6 -std=c++17 -O2 -DNDEBUG -arch arm64 -I"$(brew --prefix)/include" -L"$(brew --prefix)/lib" -lglfw -lGLEW -framework Cocoa -framework OpenGL -framework IOKit -framework QuartzCore -pthread
```

This is an alternative to the metadata command. It is not necessary to edit system include paths or copy headers into the project.

### Step 4 — verify and run

```bash
file build/mazerunnerV5.4.6
otool -L build/mazerunnerV5.4.6
./build/mazerunnerV5.4.6 --seed 42 --difficulty medium
```

`file` should identify an arm64 Mach-O executable. `otool -L` shows the dynamic libraries/frameworks it expects. Run the manual checklist later in this document, including Retina pointer alignment and focus-loss pause. The game uses Control+A for numeric-field replacement; Command+A is not mapped by this source. Clicking a field already prepares it for replacement on the next digit.

A locally built executable may depend on libraries under the builder's Homebrew prefix. Sending only that executable does not automatically supply those libraries to another Mac. App bundling, dependency relocation, signing, and notarization are separate distribution work, beyond this source-compilation guide. The simplest designer workflow here is to build on the target Mac with its own native dependencies.

## 5. Windows: compile and run from CMD

These instructions target **64-bit Intel/AMD Windows** using the MSYS2 **UCRT64 MinGW-w64** toolchain. The compiler produces a native Windows executable. This is not WSL, Cygwin, or an MSVC build. All commands presented below are entered in **Command Prompt (`cmd.exe`)**, not PowerShell. Package-management commands explicitly invoke MSYS2's Bash; the actual compiler/run commands remain ordinary CMD commands.

### Step 1 — install and update MSYS2

Download the x86-64 installer from [msys2.org](https://www.msys2.org/) and use the standard `C:\msys64` installation directory for these examples. If you choose another directory, replace it consistently in all commands. Open CMD and run:

```bat
set "MSYSTEM=UCRT64"
"C:\msys64\usr\bin\bash.exe" -lc "pacman -Syu"
```

Accept the package manager's prompts as appropriate. If a core update closes the MSYS2 process or asks you to restart, invoke the same update command again from a fresh CMD session, setting `MSYSTEM` again. Complete the full update before installing dependencies; MSYS2 is a rolling environment and does not support partial package upgrades.

Install the matching UCRT64 compiler and both graphics libraries:

```bat
"C:\msys64\usr\bin\bash.exe" -lc "pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-glfw mingw-w64-ucrt-x86_64-glew"
```

Use the same `ucrt64` prefix for every dependency. Mixing `mingw64`, `ucrt64`, MSVC `.lib` files, or 32-bit objects can cause incompatible-runtime or link failures.

### Step 2 — select the compiler in CMD and enter the project

```bat
set "PATH=C:\msys64\ucrt64\bin;%PATH%"
where g++
g++ --version
cd /d "%USERPROFILE%\Downloads\MazeRunner"
if not exist build mkdir build
python scripts\verify_package.py
```

The first `where g++` result should be `C:\msys64\ucrt64\bin\g++.exe`. The PATH change applies to the current CMD session; repeat it when opening a new one. `cd /d` changes drive as well as directory.

Confirm that the installed headers/import libraries exist:

```bat
dir C:\msys64\ucrt64\include\GLFW\glfw3.h
dir C:\msys64\ucrt64\include\GL\glew.h
dir C:\msys64\ucrt64\lib\libglfw3.dll.a
dir C:\msys64\ucrt64\lib\libglew32.dll.a
```

### Step 3 — compile the graphical `.exe`

Create a compiler response file from the production sources. The response file uses forward slashes so GCC reads each path literally. In a CMD batch file double the percent signs in the loop variables. At an interactive CMD prompt use the commands as written.

```bat
(echo src/main.cpp& for %D in (core maze simulation ai solver cli ui graphics app) do @for %F in (src\%D\*.cpp) do @echo src/%D/%~nxF) > build\desktop.rsp
g++ -Isrc @build\desktop.rsp -o "build\mazerunnerV5.4.6.exe" -std=c++17 -O2 -DNDEBUG -Wall -Wextra -Wpedantic -DNOMINMAX -DGLFW_DLL -I"C:\msys64\ucrt64\include" "C:\msys64\ucrt64\lib\libglfw3.dll.a" "C:\msys64\ucrt64\lib\libglew32.dll.a" -lopengl32 -pthread
```

The explicit `.dll.a` files are import libraries for the DLL versions; they avoid ambiguity with similarly named static archives. `GLFW_DLL` declares GLFW's DLL linkage. Do not add `GLEW_STATIC` to this DLL build. `NOMINMAX` prevents Windows header macros from colliding with C++ `std::min`/`std::max`. `opengl32` supplies the system GL linkage, while GLEW loads the additional context functions used by the game.

Do not add `-mwindows` to this primary command: retaining a console preserves the terminal logs used to inspect the player, monsters, and director. If distributing a later GUI-only build, provide another explicit logging destination before hiding that console.

The response file lists every desktop implementation once. Recreate it after adding, moving or removing source files.

### Step 4 — run with the correct DLL search path

From the same CMD session:

```bat
build\mazerunnerV5.4.6.exe --seed 42 --difficulty medium
```

The PATH set above makes `glfw3.dll`, `glew32.dll`, and the compiler runtime DLLs available. For a diagnostic log file:

```bat
build\mazerunnerV5.4.6.exe --seed 42 --verbose > desktop-session.log 2>&1
```

This redirects output to the file, so it will not also scroll in the CMD window. Inspect it afterward with `type desktop-session.log` or a text editor.

For a locally self-contained test folder, copy the dependency DLLs next to the `.exe` from the **same UCRT64 installation**. Common runtime dependencies include the following, but inspect your actual build rather than assuming this list is exhaustive:

```bat
copy "C:\msys64\ucrt64\bin\glfw3.dll" "build\"
copy "C:\msys64\ucrt64\bin\glew32.dll" "build\"
copy "C:\msys64\ucrt64\bin\libstdc++-6.dll" "build\"
copy "C:\msys64\ucrt64\bin\libgcc_s_seh-1.dll" "build\"
copy "C:\msys64\ucrt64\bin\libwinpthread-1.dll" "build\"
```

Use the installed toolchain to inspect imports:

```bat
objdump -p build\mazerunnerV5.4.6.exe | findstr /C:"DLL Name"
objdump -p C:\msys64\ucrt64\bin\glfw3.dll | findstr /C:"DLL Name"
objdump -p C:\msys64\ucrt64\bin\glew32.dll | findstr /C:"DLL Name"
```

Inspect any additional non-system DLLs transitively as needed. Windows system DLLs such as `opengl32.dll` come from Windows/graphics drivers; do not substitute downloaded copies from unrelated sources. A successful link does not prove the installed graphics driver supports OpenGL 3.3. Test startup on the actual target machine, particularly under remote desktop or virtual-machine graphics.

Continue to [[Headless simulation and testing|Headless-and-validation]] or [[Troubleshooting|Screenshots-and-troubleshooting]].
