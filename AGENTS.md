# AGENTS.md — Amethyst-iOS (Minecraft 26.x / SDL3 bring-up)

This file is written for the next coding agent. Read it before changing anything.
The user's original rules are in `D:\DeepSeek\开发要求.txt`: use **Git Bash** for commands,
research GitHub before implementing, keep projects under `D:\DeepSeek`, and **only push to
GitHub when the user explicitly asks** (except the build pipeline described below, which the
user has authorized for producing test builds).

## 1. What this repo is

- Upstream: `AngelAuraMC/Amethyst-iOS` (Minecraft Java launcher for iOS/iPadOS, Objective-C + Java).
- Working fork: `yangguangkailangdananha/Amethyst-iOS`, branch **`feature/mc26-native`**.
- Public build runner: `yangguangkailangdananha/amethyst-ios-builder` (Actions are free there;
  the source repo is public too). Workflows live only in the builder repo.
- Goal: run modern Minecraft (26.x, which uses **LWJGL 3.4.3 + SDL3** instead of GLFW) on iOS,
  with offline accounts, in-app mods and an in-app updater.

## 2. Current state (2026-11-30)

Minecraft **26.3** reaches the main menu on an iPad Air 5 (iPadOS 16.1.1, TrollStore):

- Java 25 runtime bundled (`java-25-openjdk`), JRE 8/17/21 also present.
- LWJGL 3.4.3 classes and native core (`liblwjgl343.dylib`) load alongside the legacy
  3.3.3 core, with a `liblwjgl.dylib` copy so LWJGL's hash/version check pairs correctly.
- Custom **Amethyst SDL3 video driver** (`Natives/mc26/sdl-driver`) is registered and selected;
  it forwards window/GL/Vulkan/input to `Natives/mc26/AmethystSDLHost.m` and the existing
  `ctxbridges`.
- **Vulkan works** through MoltenVK **1.4.2** (`Natives/resources/Frameworks/libMoltenVK.dylib`);
  the game renders and audio works.
- JNA **5.17.0** is bundled in `JavaApp/libs343/` and copied into the game library directory
  at launch (`Tools.ensureMc26Jna`), because MC 26.3 requires `com.sun.jna.LastErrorException`.
- A stub `com.mojang.blaze3d.platform.MacosUtil` lives in `JavaApp/libs343/macos-stub.jar`
  so MC does not load the macOS-only `jcocoa` native library.
- In-app updater: `Natives/LauncherUpdateViewController.{h,m}`; feed is the latest GitHub
  Release of the builder repo, version scheme `1.0.<GitHub run number>`.
- Latest tested build starts at **v1.0.23** (auto-published).

### Known open issues (highest priority first)

1. **Background → foreground** can still lose the Vulkan device
   (`VK_ERROR_DEVICE_LOST ... BackgroundExecutionNotPermitted`). v1.0.23 added a Mach
   `thread_suspend()` of the Java thread whose pthread name contains `Render`, plus
   `AMETHYST_SetWindowActive()` and a swap-buffer block. Verify on device via logs:
   `render-thread found/suspend/resume`; if it still fails, implement a **Vulkan proxy
   dylib** that wraps `vkGetInstanceProcAddr`/`vkGetDeviceProcAddr` and blocks
   `vkAcquireNextImageKHR`, `vkQueueSubmit`, `vkQueuePresentKHR` while backgrounded
   (the game calls LWJGL Vulkan directly, so host swap blocking alone is insufficient).
2. **Grab/relative touch mode**: v1.0.23 detects SDL relative mode via
   `SDL_GetRelativeMouseMode()` and sends `SDL_SendMouseMotion(relative=1)` deltas.
   Verify log `[MC26/input] cursor relative=1`; if camera still does not move, inspect
   `SurfaceViewController.sendTouchPoint:` coordinate space, `resolutionScale`, and whether
   MC calls `SDL_SetRelativeMouseMode` at all. `pojavPumpEvents` is GLFW-only and must not
   be used for SDL.
3. **OpenGL backend** still fails with `glGetError mismatch` in `GlBackend.loadLibrary`.
   Vulkan is currently selected, so this only matters as a fallback.
4. Offline account: MC logs 401 `/player/attributes` and Realm errors; gameplay works.
   Do not "fix" by adding a real token; offline mode must stay.
5. App update flow depends on GitHub Releases being published by the build workflow; if a
   release tag and built version differ, the updater loops (see §4).

## 3. Repository map

| Path | Purpose |
|---|---|
| `Natives/mc26/sdl-driver/` | SDL3 Amethyst video/GL/Vulkan/input driver (compiled into `libSDL3.dylib`) |
| `Natives/mc26/patch_sdl.py` | Applies the driver to SDL3 source, registers bootstrap, patches `SDL_InitSubSystem` to call `SDL_SetMainReady()` for LWJGL |
| `Natives/mc26/AmethystSDLHost.m` | Host callbacks: ctxbridges/EGL, renderer, surface/Metal layer, Vulkan loader path, lifecycle pause, exception/startup diagnostics |
| `Natives/mc26/AmethystSDLInput.m` | GLFW→SDL input injection; `AME_MC26` activation; relative mouse |
| `Natives/input_bridge_v3.m` | UIKit touch/keyboard → `AmethystSDL_*` forwarding for 26.x |
| `Natives/LauncherUpdateViewController.m` | In-app updater UI/download/TrollStore handoff |
| `JavaApp/src/launcher/net/kdt/pojavlaunch/Tools.java` | MC launch, JNA 5.17 setup, glfw/sdl diagnostics, log tailer, shutdown dump |
| `JavaApp/src/launcher/net/kdt/pojavlaunch/PojavLauncher.java` | uncaught-exception logging (writes `mc26-uncaught.txt`) |
| `JavaApp/libs343/` | LWJGL 3.4.3 jars, JNA 5.17 jars, macOS stub jar |
| `JavaApp/src/patchjna_agent/` | JNA `Platform` patch for iOS |
| `Natives/resources/Frameworks/lwjgl343/` | SDL3, 3.4.3 core/module dylibs, spirv-cross, jemalloc |
| `.github/workflows/build-ios-unsigned.yml` | private build workflow (version injection, auto release) |
| `tools/amethyst/` | Local Python helpers: API branch push, dispatch builder, watch, download, probes |

`docs/Amethyst-26x-SDL3-方案.md` is the detailed change log (sections 7.1–7.33) including
every failure and fix; read it before re-debugging.

## 4. Build & release pipeline

The private/source repo does **not** need Actions. The public builder repo clones the source
and runs macOS:

- Source branch: `feature/mc26-native`.
- Builder repo: `yangguangkailangdananha/amethyst-ios-builder`.
- Workflows: `build-ios.yml` (app, auto-publishes release), `build-sdl3.yml` (SDL3 dylib),
  `release.yml` (manual release; normally unnecessary), `simulate-mc26.yml` (macOS simulation).
- Required builder secrets: `SOURCE_TOKEN` (PAT with repo access) and `UPSTREAM_TOKEN`
  (used to fetch upstream nightly IPA for JRE extraction). **Never commit a token.**
- Version scheme: build workflow writes `CFBundleShortVersionString = 1.0.${GITHUB_RUN_NUMBER}`
  then creates release `v1.0.<run>` and uploads TIPA/IPA. The updater compares versions.
- Java classes must be rebuilt from scratch: workflow runs `rm -rf JavaApp/build`; keep this.

Local helper commands (all via Git Bash, Python 3.12):
```bash
cd /d/DeepSeek
GITHUB_TOKEN=... python tools/amethyst/push_branch_api_new.py feature/mc26-native
GITHUB_TOKEN=... python tools/amethyst/dispatch_builder_new.py build-ios.yml
GITHUB_TOKEN=... python tools/amethyst/watch_builder.py yangguangkailangdananha/amethyst-ios-builder <run-id>
```
If you change the SDL driver, rebuild SDL3 first (`dispatch_sdl3_new.py`), download the
`libSDL3.dylib` artifact, copy it into `Natives/resources/Frameworks/lwjgl343/`, commit, then
build the app.

## 5. On-device diagnostics

- `Documents/latestlog.txt` — launcher/JVM log; `latestlog.old.txt` after restart.
- `Documents/mc26-uncaught.txt` — uncaught Java exception, written by `Tools`/`PojavLauncher`.
- `Documents/mc26_sdl.log` — native SDL driver log (`AMETHYST_FileLog`).
- `Documents/mc26-shutdown.txt` — all Java thread stacks at exit (shutdown hook).
- `instances/default/crash-reports/crash-*.txt` — Minecraft crash report (has renderer info:
  `Graphics Backend`, `Window size`, `Backend failure message`).
- In-app “更新” page downloads the latest release and hands it to TrollStore
  (`apple-magnifier://install?url=...`).

## 6. Hard-won constraints (do not regress)

- `SDL_MainIsReady` must be forced in `SDL_InitSubSystem`; LWJGL has no SDL_main.
- LWJGL 3.4.3 requires a **matching 3.4.3 native core**; do not load legacy 3.3.3 first.
- JNA 5.17 jar must exist at the exact game-library path **and** be on the classpath;
  `ensureMc26Jna` handles both.
- MC 26.3 checks `MacosUtil.IS_MACOS`/loads jcocoa; the stub must stay ahead on classpath.
- MoltenVK 1.4.2+ is required for the MSL pipeline compilation
  (`oit_transmittance_flat_clouds`, `vertex` keyword issue in 1.2.9).
- `os.name` must remain macOS for LWJGL; do not fake Linux.
- The Java uncaught handler must write to files, not only stdout/stderr.
- `AME_MC26=1` can be set after early touch events; never cache an inactive input state.

## 7. User-visible requirements

- Chinese UI; app should support offline accounts without a Microsoft login.
- In-app mod browser/one-click local mod import (existing).
- In-app update must let the user download the latest installer without asking the agent.
