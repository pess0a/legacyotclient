# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

OTClient - Redemption is an open-source alternative client for Tibia/OTServ servers. It is a C++23 application (compiled as a static library `otclient_core` linked into the main executable) with all game UI and logic scripted in **LuaJIT**. The codebase targets Linux, Windows, macOS, Android, and WebAssembly (Emscripten).

## Build Commands

Dependencies are managed via **vcpkg** (manifest mode via `vcpkg.json`). Set `VCPKG_ROOT` before building.

**Linux (recommended):**
```bash
# Configure (using CMake presets)
cmake --preset linux-release        # RelWithDebInfo + ccache
cmake --preset linux-debug          # Debug + no PCH/unity build

# Build
cmake --build build/linux-release --target otclient
cmake --build build/linux-debug --target otclient

# Or using the legacy recompile script (auto-detects build dir):
./recompile.sh
```

**Manual configure (Linux without presets):**
```bash
cmake -G Ninja -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build --target otclient
```

**Windows:**
```bash
cmake --preset windows-release      # Static, RelWithDebInfo, Ninja
cmake --preset windows-debug        # Dynamic, Debug + DEBUG_LOG
cmake --build build/windows-release --target otclient
```

Key CMake options:
| Option | Default | Purpose |
|---|---|---|
| `ENABLE_DISCORD_RPC` | OFF | Discord Rich Presence |
| `ASAN_ENABLED` | OFF | AddressSanitizer |
| `DEBUG_LOG` | OFF | Verbose debug logging |
| `SPEED_UP_BUILD_UNITY` | ON | Unity build for faster compilation |
| `TOGGLE_PRE_COMPILED_HEADER` | ON | PCH (`framework/pch.h`) |
| `TOGGLE_FRAMEWORK_GRAPHICS` | ON | OpenGL rendering subsystem |
| `TOGGLE_FRAMEWORK_SOUND` | ON | OpenAL audio subsystem |
| `TOGGLE_FRAMEWORK_PROTOBUF` | ON | Protobuf (Tibia 12.85+/13+) |

The binary is placed at the repository root (or `build/bin/` with `TOGGLE_BIN_FOLDER=ON`).

## Running Tests

Tests use **Google Test** and are built alongside the main target (enabled by default via `OTCLIENT_BUILD_TESTS`):

```bash
# Build and run all C++ unit tests
cmake --build build/linux-debug
ctest --test-dir build/linux-debug

# Run a specific test binary directly
./build/linux-debug/tests/stdext/otclient_string_encoding_tests
```

Lua syntax checking (CI only, requires `lua5.1`):
```bash
find data/ modules/ -name '*.lua' -exec luac -p {} \;
luacheck --no-global --no-unused ./data/
```

## Architecture Overview

### Two-Layer Design

The project has a strict **framework vs. client** split inside `src/`:

- **`src/framework/`** — Platform-agnostic engine (graphics, sound, networking, Lua engine, UI widget system, file I/O via PhysFS, OTML parser). This layer knows nothing about Tibia.
- **`src/client/`** — Tibia-specific game logic: map rendering, creature/item management, protocol parsing, sprite loading, game state (`g_game`).

Both are compiled into the static library `otclient_core`; the thin `main.cpp` just calls into it.

### Threading Model

- **Main thread**: Window events, rendering, texture loading, sound, particles
- **Thread 2**: Network I/O, event dispatcher (`g_dispatcher`), map data collection for drawing
- **Thread 3**: UI data collection for drawing

### Module System (Lua)

All UI and game scripting lives in **`modules/`**. Each module is a directory containing:
- `*.otmod` — Module descriptor (name, load order priority, dependencies, `@onLoad`/`@onUnload` hooks)
- `*.lua` — Lua scripts
- `*.otui` — Widget layout files (OTML-derived CSS-like syntax)

Load order defined in `init.lua`:
1. Priority 0–99: `corelib`, `gamelib`, `modulelib`, `startup`
2. Pre-load: `game_shaders`
3. Priority 100–499: `client` module and its sub-modules
4. Priority 500–999: game modules (everything in `game_*`)
5. Priority 1000–9999: mods from `mods/`

The **Controller pattern** (`Controller:new()`) is the preferred way to write game modules — it automatically manages event binding/unbinding on load/unload without manual cleanup.

### Key Global C++ Objects (exposed to Lua)

| Global | Purpose |
|---|---|
| `g_game` | Main game state, protocol version, feature flags |
| `g_map` | World map tiles and creatures |
| `g_modules` | Module manager (load, unload, auto-reload) |
| `g_resources` | Virtual filesystem (PhysFS) |
| `g_ui` | Root UI manager |
| `g_configs` | INI/OTML config persistence |
| `g_sounds` | Audio manager |
| `g_dispatcher` | Cross-thread event queue |

### OTML / OTUI Format

`*.otml` files use an indentation-based key-value format. `*.otui` files extend it for UI:

- `WidgetName < ParentType` — style inheritance
- `&varName: value` — dual-purpose: OTML variable definition (reference with `$varName`) **and** Lua field on the widget object
- Root-level `&` variables are global; nested ones are local to that widget hierarchy
- Naming convention: `UPPER_SNAKE_CASE` for OTML variables, `camelCase` for Lua fields

See `docs/otml-variables.md` for full variable scoping rules.

### Protocol Support

Feature flags in `game_features/features.lua` drive protocol compatibility across client versions 7.6 through 15.11. Enable features by calling `g_game.enableFeature(GameXxx)` inside the `onClientVersionChange` handler. The `data/setup.otml` file contains additional runtime tuning (viewport, tile limits, walk formula, frame timings).

### Compile-time Feature Toggles

`src/framework/config.h` contains:
- `ENABLE_ENCRYPTION` / `ENABLE_ENCRYPTION_BUILDER` — client file encryption (off by default, marked unsafe)
- `ENABLE_DISCORD_RPC` — also controllable via CMake `-DENABLE_DISCORD_RPC=ON`

### Static Analysis / Linting

CI uses reviewdog (`.reviewdog.yml`) with:
- `cppcheck` on `src/`
- `luacheck` and `luac -p` on `data/` and `modules/`
- `xmllint` on `data/*.xml`

### String Encoding

All string encoding (UTF-8 ↔ Latin-1 ↔ UTF-16) uses the `utf8cpp` library. Invalid input returns an empty string — never a partially-converted result. See `docs/string-encoding-policy.md`.
