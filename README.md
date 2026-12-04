# MI-BRAIN

## Building and Running MI-Brain on Linux and macOS for Developpement

Medical imaging application based on ``MITK 2026.06``, focused on diffusion MRI 
and tractography visualisation and interaction.

Based on code originally developed at [Imeka Solutions Inc](https://imeka.ca/).

---

### 1. Prerequisites

Both platforms:

- **CMake** ≥ 3.18
- **Ninja**
- **Git**
- **Qt 6** (installed with the [Qt online installer](https://www.qt.io/development/download-qt-installer-oss), requires sudo)
- A C++17 compiler

See this [MITK page](https://docs.mitk.org/2026.06/BuildInstructionsPage.html)
for the details.
MI-Brain has the exact same requirements as ``MITK 2026.06``.

---

### 2. Get the sources

Put the three repositories next to each other, for example in `~/my_mibrain_env`:

```sh
mkdir -p ~/ && cd ~/my_mibrain_env
git clone https://github.com/MITK/MITK # MITK (v2026.06)
git clone https://github.com/imeka/mi-brain
git clone https://github.com/tee-ar-ex/trx-cpp # trx-cpp
```

**Make sure MITK is at `v2026.06`**

---

### 3. Configure

Use a build directory **outside** the MITK source tree:

```sh
mkdir -p ~/my_mibrain_env/MITK-superbuild && cd ~/my_mibrain_env/MITK-superbuild
```

#### **macOS**

```sh
cmake -G Ninja ../MITK \
  -D CMAKE_BUILD_TYPE=Release \
  -D MITK_BUILD_CONFIGURATION=WorkbenchReleaseNoPython \
  -D BUILD_TESTING:BOOL=OFF \
  -D MITK_EXTENSION_DIRS=/path/to/my_mibrain_env/mi-brain \
  -D MIBRAIN_TRX_CPP_DIR=/path/to/my_mibrain_env/trx-cpp \
  -D Qt6_DIR=/path/to/Qt/6.11.3/macos/lib/cmake/Qt6 \
  -D CMAKE_OSX_ARCHITECTURES=arm64 \
  -D CMAKE_OSX_DEPLOYMENT_TARGET=26.0
```

Use `x86_64` for `CMAKE_OSX_ARCHITECTURES` on Intel Macs. Lower `CMAKE_OSX_DEPLOYMENT_TARGET` if the app must run on older macOS versions.

#### **Linux**

```sh
cmake -G Ninja ../MITK \
  -D CMAKE_BUILD_TYPE=Release \
  -D MITK_BUILD_CONFIGURATION=WorkbenchReleaseNoPython \
  -D BUILD_TESTING:BOOL=OFF \
  -D MITK_EXTENSION_DIRS=/path/to/my_mibrain_env/mi-brain \
  -D MIBRAIN_TRX_CPP_DIR=/path/to/my_mibrain_env/trx-cpp \
  -D Qt6_DIR=/path/to/Qt/6.11.3/gcc_64/lib/cmake/Qt6
```

Notes:

- `MIBRAIN_TRX_CPP_DIR` is **required**. Configuration fails if it
  doesn't point to a trx-cpp checkout. trx-cpp is compiled statically into
  the `FiberBundle` module and uses ITK's Eigen.
- `MITK_BUILD_APP_MIBrain` is `ON` by default once the extension is found.
  `MITK_BUILD_APP_Workbench` stays on too, so you also get `MitkWorkbench`.

---

### 4. Build

From the superbuild directory:

```sh
cd ~/my_mibrain_env/MITK-superbuild
ninja
```

The first build downloads and compiles all dependencies. 
After that, **when you change only MI-Brain or MITK code, rebuild from the inner MITK build directory, which is much faster**:

```sh
cd ~/my_mibrain_env/MITK-superbuild/MITK-build
ninja
```

---

### 5. Run from the build tree

#### **macOS**

```sh
open ~/my_mibrain_env/MITK-superbuild/MITK-build/bin/MI-Brain.app
```

#### **Linux**

```sh
~/my_mibrain_env/MITK-superbuild/MITK-build/bin/MI-Brain
```

Use a package (below) if you need a standalone copy.

---

## Package (standalone, redistributable)

```sh
cd ~/my_mibrain_env/MITK-superbuild/MITK-build
ninja package
```

- **macOS:** produces `MITK-v2026.06-macos-<version>-<arch>.dmg`
  containing `MI-Brain.app` and `MitkWorkbench.app`. Open the `.dmg`, drag
  `MI-Brain.app` to Applications and start it from there. This step is
  slow: `macdeployqt` runs `otool` on every bundled library (several hundred
  per app), so expect a long wait that looks like nothing is happening especially on mac.
- **Linux:** produces a `.tar.gz` in `MITK-build`. Extract it and start
  `MI-Brain.sh` from the extracted folder. The script sets up the library
  path for you.

  ---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `trx-cpp not found. Set MIBRAIN_TRX_CPP_DIR …` | Set it in the initial cache file (step 3), or run `cmake . -D MIBRAIN_TRX_CPP_DIR=/path/to/trx-cpp` inside `MITK-build`. Passing it to the outer superbuild has no effect. |
| `Manually-specified variables were not used by the project: MIBRAIN_TRX_CPP_DIR` | Expected when passed to the outer superbuild. See the row above. |
| `Cannot specify link libraries for target "FiberBundle" which is not built by this project` | OpenMP is missing, so MITK skipped `FiberBundle`. Use `WorkbenchReleaseNoPython` on macOS, set `MITK_USE_OpenMP=ON`, and `export OpenMP_ROOT=/opt/homebrew/opt/libomp` before running `cmake`. |
| `org_mitk_gui_qt_pythonenvironments is missing requirements` | Leftover from a Python configuration. Run `cmake . -D MITK_BUILD_org.mitk.gui.qt.pythonenvironments=OFF` in `MITK-build`. |
| Hundreds of `non-portable path to file … specified path differs in case` errors (macOS) | CMake was run once from `/users/...` and once from `/Users/...`. In both `CMakeCache.txt` files, replace `/users/<you>` with `/Users/<you>`, then rerun `cmake .` in the superbuild folder and in `MITK-build`. |
| Packaging log shows `ERROR: Cannot resolve rpath "@rpath/QtSerialPort…"`, `libmimerapi.dylib`, or `… .provisioning: is not an object file` | Harmless messages from `macdeployqt`. The `codesign verification error` lines are fixed too: MITK re-signs both apps at the end of packaging. |
| CMake can't find Qt | Pass `-D Qt6_DIR=<Qt install>/lib/cmake/Qt6`. |
| macOS package has both `MI-Brain.app` and `MitkMI-Brain.app`; the installed MI-Brain won't start | Apply the MITK patch from step 2, then run `ninja package` again. |
| `ninja package` seems stuck on macOS | Usually `macdeployqt` is still working. Check with `ps aux \| grep otool`: new `otool` processes mean it is making progress. |
| App starts with no MI-Brain views | Check that `bin/MI-Brain.provisioning` exists and that you launched the app from `bin/`. |