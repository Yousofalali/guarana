# Roadmap

What Guarana is working on, in order. Each item is written like an issue: the problem, the plan,
and what "done" means. There are no dates: an item is done when its evidence says so.

- **Now:** in progress.
- **Next:** planned after the current work. Help is welcome now.
- **Later:** wanted, not started.

A performance item is done only with valid benchmark rows that show the gain, made as described in
[docs/BENCHMARKING.md](docs/BENCHMARKING.md). Work that already exists upstream is ported or helped
along, not rewritten: upstream links point to [Lichii](https://github.com/zortos293/Lichii). To
propose an item, open a [discussion](https://github.com/Yousofalali/guarana/discussions) with the
problem and how you would measure it.

| | Item | Area |
|---|---|---|
| **Now** | [N1. Vblank-locked presenter](#n1-vblank-locked-presenter-for-generated-frames) | Frame generation, pacing |
| | [N2. Intel pipeline-cache crash](#n2-intel-driver-crash-when-the-pipeline-cache-is-saved-during-builds) | Shaders, Intel |
| | [N3. Test builds for every PR, nightlies](#n3-test-builds-for-every-pull-request) | CI |
| | [N4. Switch registry](#n4-switch-registry) | Docs, tooling |
| | [A1. NPU feasibility (measured)](#a1-npu-feasibility) | AI, NPU |
| **Next** | [X1. Shader translation off the GPU thread](#x1-shader-translation-off-the-gpu-thread) | Shaders, stutter |
| | [X2. Persisted SPIR-V](#x2-persisted-spir-v) | Boot, shaders |
| | [X3. Non-blocking boot and memory-mapped caches](#x3-non-blocking-boot-and-memory-mapped-caches) | Boot |
| | [X4. Cheaper Intel pipeline compiles](#x4-cheaper-intel-pipeline-compiles) | Shaders, Intel |
| | [X5. Pipeline-library fast-link](#x5-graphics-pipeline-library-fast-link) | Shaders, stutter |
| | [X6. Shader warm-up](#x6-shader-warm-up) | Shaders, stutter |
| | [X7. AMD Radeon iGPU path](#x7-amd-radeon-igpu-path) | Devices, AMD |
| | [A2. Disocclusion fill for predicted frames](#a2-disocclusion-fill-for-predicted-frames) | Frame generation, NPU |
| | [A3. The game's anti-aliasing network on the NPU](#a3-the-games-anti-aliasing-network-on-the-npu) | Image quality, NPU |
| | [A5. Shader-need prediction](#a5-shader-need-prediction) | Shaders, stutter, AI |
| **Later** | [L1. LSE atomics in the JIT](#l1-lse-atomics-in-the-jit) | CPU |
| | [L2. Handheld mode and hotkeys](#l2-handheld-mode-and-hotkeys) | Frontend |
| | [L3. Portable mode out of the box](#l3-portable-mode-out-of-the-box) | Frontend, packaging |
| | [L4. Auto-update](#l4-auto-update) | Frontend, packaging |
| | [A4. Battery-mode super resolution](#a4-battery-mode-super-resolution) | Power, NPU |
| | [A6. AI eyes for every build](#a6-ai-eyes-for-every-build) | CI, quality, AI |
| | [A7. Learned autopilot](#a7-learned-autopilot) | Tuning, AI |
| | [A8. Offline AI doctor on the NPU](#a8-offline-ai-doctor-on-the-npu) | Launcher, NPU |

## Now

### N1. Vblank-locked presenter for generated frames

`area: present` · `switch: EDEN_NX2_FLUID=1 (experimental, in progress)`

**Problem.** With frame generation on, v20 reads 26.7-28 game fps in Ocarina of Time, so a real
frame arrives every 36-37 ms: more than two 16.67 ms refreshes and fewer than three. Shown frames
cannot all stay up for the same time, and the result is visible micro-stutter.

**Plan.** A presenter locked to the display's vblank, so every shown frame, real or predicted, stays
up for exactly one 16.67 ms refresh at 60 Hz. It ships first as an experiment behind
`EDEN_NX2_FLUID=1`.

**Done when.**
- A present-level capture in the Hyrule Field scene with frame generation on shows every shown frame
  lasting one refresh at 60 Hz.
- Game fps in the same scene is not lower than v20 (valid [bench rows](docs/BENCHMARKING.md)).
- It is on by default and the switch is gone, once rows from the Arc 140T and at least one other
  device agree.

**Help wanted.** Shown-frame captures on 60 Hz and high-refresh displays.

### N2. Intel driver crash when the pipeline cache is saved during builds

`area: shaders` · `vendor: Intel` · driver report:
[IGCIT #1614](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/issues/1614)

**Problem.** Intel's Vulkan driver can crash when the pipeline cache is saved while other threads
are still building pipelines into the same cache.

**Plan.** Never save the cache while a build into it is in flight, without making the game wait for
the save. Fix in progress.

**Done when.**
- A stress run that saves the cache during heavy shader building no longer crashes on Arc.
- Bench rows show no new frame-time spikes, and the cache still loads on the next boot.

### N3. Test builds for every pull request

`area: ci`

**Problem.** Testers and agents without a local toolchain cannot try a change until it is merged.

**Plan.** `build-check.yml` already builds every pull request. Attach the build as a downloadable
artifact and publish nightly builds from the default branch.

**Done when.** Every PR links a build that runs on a clean Windows machine, and a nightly build
appears on the [releases page](https://github.com/Yousofalali/guarana/releases).

### N4. Switch registry

`area: docs` · `area: tooling`

**Problem.** `EDEN_NX2_*` switches are read in many places across `src/`. Players and agents cannot
tell which ones are measured, which are experiments, and which are diagnostics.

**Plan.** One table in [docs/switches.md](docs/switches.md): name, default, effect, scope, status and
the evidence behind it.

**Done when.** Every switch read in `src/` is listed, and CI flags a new switch that is missing from
the table.

## Next

### X1. Shader translation off the GPU thread

`area: shaders` · upstream: [Lichii #1378](https://github.com/zortos293/Lichii/issues/1378),
[Lichii #1379](https://github.com/zortos293/Lichii/issues/1379)

**Problem.** On a pipeline cache miss, the GPU back thread still reads the shader environments and
translates the programs to IR itself before the draw can go on. SPIR-V emission and the driver
compile already run on worker threads
([docs/nx2/async-native-pipelines.md](docs/nx2/async-native-pipelines.md)).

**Plan.** Move the remaining translation off the GPU thread without discarding draws and without
reading guest state unsafely. Port or help land the upstream work rather than writing a second
version.

**Done when.** With a fresh cache on the same route, `EDEN_NX2_STUTTER_TRACE=1` logs fewer and
shorter hitches whose top cause is a pipeline built on the GPU thread, and the image is unchanged.

Plan and status: [docs/console-boot.md](docs/console-boot.md), step F3.

### X2. Persisted SPIR-V

`area: boot` · `area: shaders` · upstream: [Lichii #1366](https://github.com/zortos293/Lichii/issues/1366)

**Problem.** Translated SPIR-V is not kept across restarts, so every pipeline built after a restart,
cached or not, has to translate its shaders again first.

**Plan.** Persist the translated SPIR-V next to the pipeline cache, keyed so that a stale entry is
rebuilt, and load it instead of translating again.

**Done when.** The boot phases in `Nx2Boot` lines (`EDEN_NX2_STUTTER_TRACE=1`) show less time
loading shaders on a warm cache, on the same machine, with identical pipelines.

Plan and status: [docs/console-boot.md](docs/console-boot.md), step B7.

### X3. Non-blocking boot and memory-mapped caches

`area: boot`

**Problem.** The game's first frame waits for boot work, loading the disk caches among it, that
could overlap with the game starting.

**Plan.** Let the game start while that work finishes in the background, and memory-map cache files
instead of reading and copying them.

**Done when.** Time from launch to the first game frame drops on a warm cache, measured with
`Nx2Boot` lines on the same machine, with no new hitches after boot.

Plan and status: [docs/console-boot.md](docs/console-boot.md), steps B1 to B6.

### X4. Cheaper Intel pipeline compiles

`area: shaders` · `vendor: Intel`

**Problem.** Intel's driver takes 0.4-1 s to compile one pipeline, which is where first-visit
hitches come from.

**Plan.** Measure what drives the compile time (`EDEN_NX2_PIPELINE_BUILD_TRACE` for build times,
`EDEN_NX2_PIPELINE_STATS` for what the driver's compiler made), then change what we hand the driver
where its output stays the same.

**Done when.** The median build time per pipeline on Arc drops for the same shader set, with
unchanged screenshots and frame captures.

Plan and status: [docs/console-boot.md](docs/console-boot.md), step F2.

### X5. Graphics pipeline library fast-link

`area: shaders` · upstream: [Lichii #1173](https://github.com/zortos293/Lichii/issues/1173),
[Lichii #1177](https://github.com/zortos293/Lichii/issues/1177)

**Problem.** The first draw that needs a new pipeline waits for its full compile.

**Plan.** Where the driver supports `VK_EXT_graphics_pipeline_library`, link pre-built stages
quickly for the first draw and switch to the fully optimised pipeline once it is ready.

**Done when.** First-visit hitch time drops on a supporting driver, the image is unchanged, and
drivers without the extension keep today's path.

Plan and status: [docs/console-boot.md](docs/console-boot.md), steps F1 and F2.

### X6. Shader warm-up

`area: shaders` · upstream: [Lichii #1183](https://github.com/zortos293/Lichii/issues/1183)

**Problem.** Most pipelines are built the moment they are first drawn.

**Plan.** Build pipelines that are known to be needed in the background before gameplay reaches
them, building on upstream's `shader_warm` precaching.

**Done when.** A scripted route on a fresh cache shows fewer first-visit hitches in the stutter
trace, without a longer boot.

Plan and status: [docs/console-boot.md](docs/console-boot.md), steps F4 to F6.

### X7. AMD Radeon iGPU path

`area: devices` · `vendor: AMD`

**Problem.** Radeon 780M, 880M, 890M and 8060S devices are untested here, and AMD drivers differ
from NVIDIA's in ways upstream has documented ([docs/nx2/amd.md](docs/nx2/amd.md)). The only number
so far is a third-party report of about 30 fps in Ocarina of Time on an 890M
([Lichii #1433](https://github.com/zortos293/Lichii/issues/1433)).

**Plan.** Collect bench rows from real AMD handhelds, check every Intel-tuned switch
(`EDEN_NX2_GM=11`, `EDEN_NX2_POWER_POLICY=igpu`) on them, and fix AMD-only problems upstream first.

**Done when.** Valid rows from at least two AMD iGPU devices, a recommended AMD config in
[docs/DEVICES.md](docs/DEVICES.md), and its known issues listed there.

## AI and the NPU in every track

Intel Core Ultra and AMD Ryzen AI laptops and handhelds carry a neural processor (NPU) that games leave idle.
It cannot run emulation code, but it can take neural work off the iGPU, which shares the same power budget.
Each item ships only if it fits the frame budget it claims, measured the same way as everything else.

### A1. NPU feasibility

`area: ai` · status: measured on 2026-11-13

**Problem.** Nobody has published what an integrated NPU can do inside a 16.7 ms frame.

**Result** (Core Ultra 9 285H, Intel AI Boost NPU driver 32.0.100.5540, OpenVINO 2026.4, FP16, p50 latency):

| Workload | NPU | Arc 140T iGPU | CPU |
|---|---:|---:|---:|
| Super resolution 720p → 1440p | 67.7 ms | 28.8 ms | 74.2 ms |
| Super resolution 540p → 1080p | 43.6 ms | 17.2 ms | 43.0 ms |
| Image-to-image network at 1440p, 16 channels | 72.3 ms | 33.0 ms | 70.2 ms |
| Small policy network, one call | 0.45 ms (p99 2.2) | 0.09 ms | 0.02 ms |

Moving one 2560x1440 half-float frame to the NPU and back costs about 30 ms on its own. **Verdict:** per-frame image
work (A2, A3, A4) does not fit on this NPU generation: the iGPU is faster and the transfer alone exceeds a frame.
The NPU's strengths here are background models (A5, A7) and an offline AI doctor (A8). The verdict is re-tested on
each new NPU generation (Lunar Lake, Panther Lake, Ryzen AI 300). Scripts: `tools/npu/` (to be added).

### A2. Disocclusion fill for predicted frames

`area: frame generation, ai`

**Problem.** A predicted frame moves the last real frame along its motion vectors; surfaces the camera reveals
have no pixels yet and show as smears at edges.

**Plan.** A small inpainting network fills only those pixels, on the NPU when it is free, else on the GPU,
running in parallel with the next real frame so it adds no latency.

**Done when.** Side-by-side captures show fewer edge artifacts at the same shown-frame pacing and no added latency.
On the Arc 140T laptop this runs on the iGPU, not the NPU (see A1).

### A3. The game's anti-aliasing network on the NPU

`area: image quality, ai`

**Problem.** Ocarina of Time runs a tensor network on its image; on GPUs without matrix cores it is too costly,
so it is skipped (`oot_anti_aliasing`) and the image loses that anti-aliasing.

**Plan.** Run an equivalent of the network on the NPU, reading its weights at run time from the player's own game
(never stored or shipped), and composite the result.

**Done when.** The game's own anti-aliasing is back on an Arc iGPU with no loss of game fps.

### A4. Battery-mode super resolution

`area: power, ai`

**Problem.** On battery the iGPU's share of the power budget limits the render resolution.

**Plan.** Render at a lower internal resolution and upscale on the NPU, so the iGPU and CPU keep more of the budget.

**Done when.** Longer battery life at the same game fps and a sharper image than plain bilinear scaling.
Blocked on current NPUs by A1's numbers; re-tested on newer NPU generations.

### A8. Offline AI doctor on the NPU

`area: launcher, ai`

**Problem.** "Ask AI" today opens a web chat; some players want help that never leaves their PC.

**Plan.** The launcher offers, with consent and a size shown up front, a small local language model run through
OpenVINO on the NPU (CPU fallback). It reads the scrubbed session log and the doctor's checks, explains what went
wrong in plain words and proposes the setting change, which the player applies with one click.

**Done when.** On an NPU laptop the doctor answers in under 10 s without a network and its suggestion fixes the
seeded test cases (wrong present mode, power policy on a CPU-bound game, a cold shader cache).

### A5. Shader-need prediction

`area: shaders, stutter, ai`

**Problem.** A new area still compiles pipelines the first time it is seen.

**Plan.** Learn from sessions (the player's own and, with consent, anonymised community lists of pipeline keys)
which pipelines follow which area and build them ahead of time, feeding [X6](#x6-shader-warm-up).

**Done when.** The stutter trace shows fewer first-visit builds on a scripted route.

### A6. AI eyes for every build

`area: ci, quality`

**Problem.** About 50 upstream pull requests land a day; a rendering regression can slip through.

**Plan.** Deterministic image diffs on fixed frames gate the build; vision models describe and group the failures
for a human, on contributors' machines (NPU where present).

**Done when.** A broken frame in a test build is flagged before it reaches a release.

### A7. Learned autopilot

`area: tuning, ai`

**Problem.** The best settings differ per device, game area and power state.

**Plan.** The in-engine autopilot (`EDEN_NX2_AUTOPILOT`) starts from rules; community reports train a small policy
that picks frame generation, resolution and power settings per device class.

**Done when.** Auto beats the hand-picked profile on shown-frame pacing on two or more device classes.

## Later

### L1. LSE atomics in the JIT

`area: cpu` · `component: dynarmic`

**Problem.** Games use ARMv8.1 LSE atomic instructions, and how the JIT translates them shows up in
guest CPU time.

**Plan.** Emit host atomic instructions for the guest's LSE atomics in dynarmic's x86-64 backend
wherever the semantics match exactly.

**Done when.** Dynarmic's tests pass and `EDEN_NX2_GUEST_THREAD_STATS=1` shows less JIT time in a
scene that leans on atomics, with game fps not lower.

### L2. Handheld mode and hotkeys

`area: frontend`

**Problem.** Windows handhelds are played with a controller; the desktop interface expects a mouse
and keyboard.

**Plan.** A controller-first mode: the game list and the common settings navigable with a pad, and
hotkeys for frame generation, a frame-time overlay, pause and quit.

**Done when.** A handheld player can set up and play without a keyboard, mouse or touch screen.

### L3. Portable mode out of the box

`area: frontend` · `area: packaging`

**Problem.** A `user` folder next to the program already makes an install portable, but
`nx2_switches.txt` is read only from the program's folder and from `%APPDATA%\guarana`, so a portable
install cannot keep its own switches.

**Plan.** Read `nx2_switches.txt` from the portable `user` folder too, and document portable use as
a first-class way to install on handhelds and USB drives.

**Done when.** A fresh portable install keeps settings, saves, caches and switches in its own folder
and writes nothing to `%APPDATA%`.

### L4. Auto-update

`area: frontend` · `area: packaging`

**Problem.** Updating means downloading and extracting a zip by hand.

**Plan.** Start from the update checker and installer already in `src/frontend_common` (off in
release builds): an opt-in check against this repository's releases that downloads, verifies and
installs the new build in place, keeping settings and caches.

**Done when.** An older build updates itself to the latest release after the player agrees, and the
check can be turned off.

## Shipped

See [CHANGELOG.md](CHANGELOG.md).
