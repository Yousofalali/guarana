<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero.svg">
  <img alt="Guarana: Switch 2 emulation, tuned for the GPU you actually have" src="assets/readme/hero-light.svg" width="100%">
</picture>

**The open-source Nintendo Switch 2 emulator that runs everywhere — tuned first for the GPU you actually have.**<br>
Intel Arc iGPUs and Radeon handhelds are the measured home ground; NVIDIA and AMD discrete cards, Windows, Linux, macOS and Android, x64 and ARM64 all run the same build. A fork of [Lichii](https://github.com/zortos293/Lichii) (the yuzu, Eden, Eglantine line), GPL-3.0-or-later. Every number names its machine.

<a href="https://github.com/Yousofalali/guarana/releases/latest"><img alt="Download Guarana" src="https://img.shields.io/badge/Download-latest_release-F2851A?style=for-the-badge&labelColor=16181D"></a>

<a href="https://github.com/Yousofalali/guarana/releases/latest"><img alt="Latest stable release" src="https://img.shields.io/github/v/release/Yousofalali/guarana?sort=semver&label=release&style=flat-square"></a>
<a href="https://github.com/Yousofalali/guarana/actions/workflows/build-check.yml"><img alt="Build check status" src="https://img.shields.io/github/actions/workflow/status/Yousofalali/guarana/build-check.yml?label=CI&style=flat-square"></a>
<a href="LICENSE.txt"><img alt="License: GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square"></a>
<a href="https://discord.gg/urz7vMdRM"><img alt="Discord: discord.gg/urz7vMdRM" src="https://img.shields.io/badge/discord-urz7vMdRM-5865F2?style=flat-square"></a>
<a href="docs/AI-QUICKSTART.md"><img alt="AI agents welcome" src="https://img.shields.io/badge/AI_agents-welcome-8A2BE2?style=flat-square"></a>

</div>

**Measured, with the machine named.** So far on one laptop: Core Ultra 9 285H, Arc 140T, Intel driver 32.0.101.9175, 120 Hz OLED, in Ocarina of Time's Hyrule Field.

- **Frames on time.** On the laptop's 120 Hz screen, v20.4.0's 120 Hz set put **98 to 100%** of shown frames within 2 ms of the median and missed **0 to 4 of 1,200** display slots per 10 s, in three lab runs. The 60 Hz set, unchanged since v20.3, had **0 late flips** and up to **599 of 600** slots on time. [Measured wins](#measured-wins)
- **One shader fix: 14.8 to 22.8 game fps**, frame generation off (`EDEN_NX2_GM=11`, on by default for Ocarina of Time only). [Measured wins](#measured-wins)
- **Shaders before you play.** `guarana-cli --warm-pipelines` built 4,515 pipelines and programs in 155 s without booting the game. [docs/warm-up.md](docs/warm-up.md)
- **No compiler needed to help.** CI builds every pull request and posts a Windows test build anyone with the game can run. [Contribute](#contribute-with-or-without-an-ai-agent)

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/metrics.svg">
  <img alt="v20.3 defaults, Ocarina of Time, Hyrule Field, on a Core Ultra 9 285H with an Arc 140T, Intel driver 32.0.101.9175, 120 Hz OLED: 599 of 600 slots on time in the best run and 531-599 over two paired rounds; 0 late flips in both paired rounds, against about 200 per 10 s before; 99.5% of frames within 2 ms of the median in the best run; 20 real frames a second, one per 20 Hz game tick, with frame generation 3x toward 60." src="assets/readme/metrics-light.svg" width="100%">
</picture>

[Get it](#get-it) · [Devices](#devices) · [Test it](#test-it-on-your-device-10-minutes) · [Contribute](#contribute-with-or-without-an-ai-agent) · [Measured wins](#measured-wins) · [How the pacing works](#how-the-frame-pacing-works) · [Roadmap](#roadmap) · [Docs](#docs) · [FAQ](#faq) · [Website](https://yousofalali.github.io/guarana/)

<sub>**Languages:** English · [简体中文](docs/i18n/README.zh-CN.md) · [Español](docs/i18n/README.es.md) · [Português (Brasil)](docs/i18n/README.pt-BR.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Русский](docs/i18n/README.ru.md) · [العربية](docs/i18n/README.ar.md) · [Suomi](docs/i18n/README.fi.md)</sub>

</div>

<sub>No keys, firmware or games included: bring your own, dumped from hardware you own. Not affiliated with Nintendo. [Legal](#legal).</sub>

## Get it

1. **Choose a download.** Open **Assets** on the [latest stable release](https://github.com/Yousofalali/guarana/releases/latest) or the [nightly prerelease](https://github.com/Yousofalali/guarana/releases/tag/nightly). On Windows x64, pick `Guarana-Setup-<version>.exe`; it installs without admin rights. On Android, Linux, macOS or Windows on Arm, see [which file to look for](#install-in-detail).
2. **Bring your own keys, firmware and games**, dumped from hardware you own. Guarana Setup finds them on your PC with your consent; in the emulator they are *Tools → Install Decryption Keys* and *Tools → Install Firmware*.
3. **Play.** On a Windows integrated GPU, Ocarina of Time sets up its own frame pacing; on an Intel iGPU without matrix cores, such as the Arc 140T, it also turns frame generation on (since v20.2). The first visit to each area hitches once while shaders compile.

The portable Windows install, other packages, data folders and guides: [Install in detail](#install-in-detail). Stuck? [Troubleshooting](docs/TROUBLESHOOTING.md), or ask in the [Discord](https://discord.gg/urz7vMdRM).

## Devices

Guarana is tuned for integrated GPUs: **Intel Arc first, AMD handhelds next.** Measured first on the Arc 140T, in Ocarina of Time on **Windows 11 x64**; every other device's numbers come from reports. A [published package](#install-in-detail) for another system does not mean we have booted a game on it.

The Windows x64 build needs an x86-64-v3 CPU (including AVX2) and a Vulkan driver. With 16 GB of RAM, the integrated GPU shares that memory; enlarge the Windows page file before the first run ([requirements](docs/DEVICES.md#requirements-v20)).

| GPU | Example devices | Status |
|---|---|---|
| Intel Arc **140T** (Arrow Lake-H) | Core Ultra 9 285H laptops | **Tested.** 14.75 to 22.83 game fps at the Hyrule Field overlook with `EDEN_NX2_GM=11`, frame generation off; 98 to 100% of shown frames within 2 ms of the median with v20.4.0's 120 Hz set ([Measured wins](#measured-wins)) |
| Intel Arc 130T (Arrow Lake-H) | Laptops | Untested: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| Intel Arc **140V** / 130V (Lunar Lake) | MSI Claw 8 AI+, MSI Claw 7 AI+ | Community report: 22-24 fps in gameplay on a third-party build, not verified by us ([source](docs/DEVICES.md#third-party-data-points)). Untested here: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| Intel Arc (Meteor Lake) | MSI Claw A1M | Untested: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| Intel Arc B370 / **B390** (Panther Lake) | MSI Claw 8 EX AI+, other Arc G3 handhelds | Untested: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| AMD Radeon **780M** | ROG Ally, ROG Ally X, Legion Go | Untested: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| AMD Radeon **880M / 890M** | ROG Xbox Ally X, Legion Go 2, MSI Claw A8 | Community report: about 30 fps in Ocarina of Time on an 890M, upstream Lichii [issue #1433](https://github.com/zortos293/Lichii/issues/1433), not verified by us. Untested here: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| AMD Radeon **8060S** (Strix Halo) | | Untested: [send a report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) |
| Steam Deck, Ryzen Z2 A (RDNA2) | | Untested; likely too weak. A report says for sure |
| NVIDIA and other discrete GPUs | | Not a target and not tested here; reports welcome |

*Community reports* are third-party numbers from other builds and scenes. For context, a survey of other Switch 2 forks, as of 2026-11-13, found none claiming more than 26 fps in Hyrule Field on an Intel integrated GPU. Requirements, vendor notes and the device profile line: [docs/DEVICES.md](docs/DEVICES.md). Reports feed the leaderboard on the [benchmarks page](https://yousofalali.github.io/guarana/benchmarks.html).

## New in v20.6

The biggest sync since the fork: **226 upstream Lichii commits** merged with every Guarana tuning
kept, plus the fleet's own fixes. Highlights:

- **Frame pacing for unlocked games.** Present ids and present waits let the host display start
  the frames of games with an unlocked frame rate (FPS Unlock, Dynamic FPS); frame generation
  never waits for a present frame, and pacing targets count game frames, not generated presents.
  Guarana's fluid presenter and locked cadence compose with all of it.
- **Ocarina of Time text speeds, built in.** 2x, 4x and Instant text as opt-in add-ons (port of
  `NotRexed/Hookshot#402`), next to the patch-pack versions; the FPS Unlock built-in now flags the
  game's frame rate as unlocked so the presenter can pace it. Cheats that write over a built-in's
  code or state are named in the log before they surprise you.
- **Smarter async shaders.** The pending-draw policy gains upstream's color-write-history
  heuristic (a draw is skipped only when every target it writes was drawn in an earlier frame —
  Mario Kart World's baked terrain, Eglantine #874) and a bounded wait budget with 10 s logging;
  `EDEN_NX2_ASYNC_DISCARD=2` (Fritchii) and `EDEN_NX2_SKIP_REDRAWN` keep their measured behavior.
- **Switch 2 rendering fixes.** Mesh vertex-input lending, color-feedback-loop checks, mesh
  compute builds with guest-warp subgroup sizing, texture-cache write-back fixes, and the
  clear-covers depth optimization (Fritchii EXP56) that stops OoT re-uploading 7.5 MiB a frame.
- **OoT network bypass, more robust.** The tonemap copy keeps Guarana's design and gains
  upstream's candidate detection: the latest draw of the output pass's input size stands in for
  the tonemap when no known tonemap shader has drawn yet.
- **Launcher.** Built-in add-ons say before the first start whether they fit the game's build;
  launcher sessions hide the desktop window while the game plays and bring it back on stop;
  session report cards summarize every run.
- **Platform hardening.** Native HOME isolation, fail-closed NCA header signatures, RADV hang
  report wait, Joy-Con 2 IR mouse support, and the ingest triage parses every current issue form.

## The launcher

Guarana ships a launcher, not just an emulator window:

- **Launcher sessions** — start a game from the list and the desktop window steps aside; it
  returns when the game stops, with a session report card (fps, pacing, stutters, switches).
- **Add-ons in one place** — built-ins (Max Resolution, render scales, text speeds, FPS Unlock)
  and patch packs with per-game enable/disable, off-by-default options, and a build-fit check
  before the first start.
- **One place per setting** — the mode is set once, not beside the settings page; device
  profiles apply the measured switch set for your GPU.
- **Stable install path and update handoff** — installs land where the updater expects them.

<!-- Screenshot: assets/readme/launcher.png — capture plan in the v20.6 marketing kit. -->

## New in v20.4

Released in [v20.4.0](https://github.com/Yousofalali/guarana/releases/tag/v20.4.0) on 2026-11-16; the details are in the [changelog](CHANGELOG.md#2040---2026-11-16).

- **In step with upstream Lichii:** 67 more commits of its `nx2` branch. Loading Shaders waits only for the pipelines the last two sessions used and builds the older ones in the background (upstream [#1803](https://github.com/zortos293/Lichii/pull/1803)). Ocarina of Time no longer locks at 11 to 17 game fps at 240 Hz with 4x frame generation (upstream [#1779](https://github.com/zortos293/Lichii/pull/1779)), and the 16 GB memory growth in its Skulltula House is gone (upstream [#1845](https://github.com/zortos293/Lichii/pull/1845)).
- **Fixes ported from upstream pull requests:** Ocarina of Time's 3D view no longer comes out white or in false colours after a load ([#1835](https://github.com/zortos293/Lichii/pull/1835)). Resolution scaling stays within the device's image limits, which lost the device on AMD at 1.5x and 2x ([#1890](https://github.com/zortos293/Lichii/pull/1890)). An upload list no longer grows for the whole session, 768 MiB after 90 minutes ([#1908](https://github.com/zortos293/Lichii/pull/1908)). Moving the window during play no longer aborts (Eglantine `c40fca7da4`).
- **The locked 120 Hz and 144 Hz sets out of the box** for Ocarina of Time on Intel integrated GPUs, with interpolated in-between frames: a line in the shipped switch file no longer turns them off ([#119](https://github.com/Yousofalali/guarana/issues/119)).
- **A driver verdict at boot:** the log says when the graphics driver is older than a version the engine knows something about, and the window names a driver the renderer has to work around ([docs/DEVICES.md](docs/DEVICES.md)).
- **Launcher:** a new interface whose Home shows your last measured session, and four Doctor rows that check Guarana's own settings and only report.
- **For contributors:** a paired A/B on a recorded GPU trace, without the game. `tools/nx2/trace_replay.py bench` says whether two builds or switch sets draw the same frames bit for bit and what a frame cost ([docs/nx2/gpu-trace.md](docs/nx2/gpu-trace.md)).

Known in this version: a boot can fail to show a frame while the host microphone opens ([#199](https://github.com/Yousofalali/guarana/issues/199)). It happened twice in 22 boots on one laptop, once on the first start from a new folder. Close Guarana and start the game again.

<a name="coming-in-v203"></a>

## New in v20.3

Released in [v20.3.0](https://github.com/Yousofalali/guarana/releases/tag/v20.3.0) on 2026-11-14; the details are in the [changelog](CHANGELOG.md#2030---2026-11-14).

- **Frames on time in Ocarina of Time** on Windows integrated GPUs, by default: the screen copy runs on a queue of its own, and the frame budget no longer raises the resolution into the GPU time the cadence frees. The numbers are at the top of this page.
- **FLUID at 120 Hz**, the default for Ocarina of Time on Windows Intel integrated GPUs with the game on a 120 Hz display (a 144 Hz one gets a locked 144 Hz set), and opt-in elsewhere (`EDEN_NX2_SHOWN_RATE=120`, or a frame generation target of 120): a frame every refresh of a 120 Hz display. In Hyrule Field on the Arc 140T, five swapchain images took slots on time from 790-801 to 1134-1137 of 1200.
- **Fewer freezes.** Pointer-slot compute rebuilds compile on a worker, which removes 2.5-3.4 s freezes in Hyrule Field (upstream [#995](https://github.com/zortos293/Lichii/pull/995)), and guest writes no longer block the game thread when the caches are busy (upstream [#1602](https://github.com/zortos293/Lichii/pull/1602)).
- **A device profile in the log**: GPU, CPU cores, RAM, power, display refresh and a device class, in one line you can paste into a report. No default changes with it yet ([docs/DEVICES.md](docs/DEVICES.md#the-device-profile-in-the-log)).
- **Launcher:** an opt-in three-level [Game Booster](launcher/CONTRACT.md#game-booster) that undoes everything when the game exits, and [Windows integration](launcher/README.md#windows-integration): game files open from Explorer, `guarana://` links, taskbar progress and opt-in notifications.
- **Checkable downloads**: a signed build provenance attestation on every release file ([docs/SIGNING.md](docs/SIGNING.md)).

## Test it on your device (10 minutes)

No code and no debugger. Every GPU except one laptop's Arc 140T is untested, so any report is a first data point. The [call for testers (#55)](https://github.com/Yousofalali/guarana/issues/55) lists the devices needed most.

1. **Install** Guarana Setup, plug in the charger and leave the settings at their defaults (mode **Auto**).
2. **Stand in Hyrule Field** in your own copy of Ocarina of Time: 30 seconds to settle, then one more minute. Take one screenshot.
3. **Send it.** Press **Share** on the card the launcher shows after the game (it fills in your device, driver and numbers), or fill in the [device report form](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml). You read it and you press Submit; nothing is sent for you.

"It does not run" and "it crashes here" are results too. Leave out keys, firmware, games, saves, shader caches and logs with your name in them. The full protocol: [docs/TESTING.md](docs/TESTING.md). To measure with scripts and set a record on the [records board](https://yousofalali.github.io/guarana/benchmarks.html#records): [docs/BENCHMARKING.md](docs/BENCHMARKING.md).

## Contribute, with or without an AI agent

The rules are the same for people and agents ([AGENTS.md](AGENTS.md)), and a person owns every pull request.

1. **Find work.** [Good first issues](https://github.com/Yousofalali/guarana/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22), [help wanted](https://github.com/Yousofalali/guarana/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22), and [agent-ready tasks](https://github.com/Yousofalali/guarana/issues?q=is%3Aissue%20is%3Aopen%20label%3Aagent-ready%20-label%3Aneeds-triage%20no%3Aassignee), each with an acceptance test. Open problems with their numbers: [Open wins](https://yousofalali.github.io/guarana/wins.html).
2. **Claim it.** Comment `/claim` on the issue: the bot labels it `claimed` and assigns you, so nobody else starts the same work. The claim holds for 72 hours, and for as long as an open pull request links the issue; `/unclaim` gives it back ([how claims work](docs/agents/README.md#2-claim-it)).
3. **Do it, with an agent or by hand.** By hand: [CONTRIBUTING.md](CONTRIBUTING.md#five-minute-start). With an agent, one sentence in your clone, here with Claude Code ([every tool](#built-for-ai-agents)):

   ```text
   claude "Read AGENTS.md, then fix https://github.com/Yousofalali/guarana/issues/<n>"
   ```

4. **Open the pull request.** CI builds it on Linux and Windows and comments a Windows test build. Disclose AI help with an `Assisted-by:` trailer ([docs/AI_POLICY.md](docs/AI_POLICY.md)). Once merged, your name goes on the [Hall of fame](#hall-of-fame).

Questions get answers in the [Discord](https://discord.gg/urz7vMdRM); bugs and device reports stay on GitHub.

<a name="measured-results"></a>

## Measured wins

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/pacing.svg">
  <img alt="Bar chart for Ocarina of Time, Hyrule Field, on a Core Ultra 9 285H with an Arc 140T, Intel driver 32.0.101.9175, 120 Hz OLED, on a 0 to 100% scale. Old setup: about 45-47% of frames on screen on time and about 200 frames per 10 s flipped late, because the screen copy waited behind about 24 ms of queued game GPU work. v20.3 defaults: 599 of 600 slots on time in the best run, 531-599 of 600 over two paired rounds, and 0 late flips in both. A slot is one 16.7 ms display interval; 10 s hold 600." src="assets/readme/pacing-light.svg" width="100%">
</picture>

Every number in this section comes from one laptop: **Core Ultra 9 285H, Arc 140T iGPU, Intel driver 32.0.101.9175, 120 Hz OLED**, 32 GB RAM. Game: *The Legend of Zelda: Ocarina of Time*. A slot is one display interval: one 8.3 ms refresh with the 120 Hz set, so 10 s hold 1,200, and 16.7 ms, two refreshes, with the 60 Hz set, so 10 s hold 600. **Game fps** counts the frames the game renders; generated frames are not included.

**The v20.4.0 result, at 120 Hz.** With the defaults v20.4.0 picks for this laptop's 120 Hz screen (the locked 120 Hz set: 20 real frames a second, the in-between frames interpolated), Hyrule Field showed **98 to 100%** of shown frames within 2 ms of the median and missed **0 to 4 of 1,200** display slots per 10 s. Method: three lab runs of two local builds of the release code, one of them the tag's, windowed, with no compiler running in any 5 s sample, read from the presenter's own counters (`EDEN_NX2_SHOWN_STATS`). They are not `tools/bench` rows yet, and the CI-built release files were not in those runs. The code from just before the upstream merge did the same in that session, so no gain over it is claimed ([HANDOVER.md](HANDOVER.md#where-things-stand)).

**The 60 Hz set, from v20.3.** v20.4.0 keeps it for every other refresh rate and for AMD. In Hyrule Field the v20.3 defaults put **599 of 600** display slots on screen on time in the best run, with **0 late flips** and **99.5%** of frames within 2 ms of the median. Over two paired rounds: 531-599 of 600, 0 late flips. The old setup put only about 45-47% of frames on screen on time.

**What v20.3 fixed.** In the old setup the screen copy waited behind about 24 ms of queued game GPU work, so about 200 frames per 10 s were flipped late. v20.3 copies each frame to the screen on a queue of its own and stops the frame budget from raising the resolution into the freed GPU time. Real frames hold 20 a second against the game's 20 Hz logic. The switches behind it: [How the frame pacing works](#how-the-frame-pacing-works).

**How it was measured.** The old setup and the v20.3 defaults ran back to back in two paired rounds in Hyrule Field. The presenter counts the slots shown on time and the late flips (frames whose screen copy finished after their vblank) every 10 s; `EDEN_NX2_SHOWN_STATS` gives the share of frames within 2 ms of the median ([docs/switches.md](docs/switches.md)). No input latency figure is published yet. [Help us measure](docs/BENCHMARKING.md); live data is on the [benchmarks page](https://yousofalali.github.io/guarana/benchmarks.html).

<details>
<summary><b>Earlier measured wins: v20 and v20.1</b></summary>

| Win | Before | After | Status |
|---|---:|---:|---|
| Hyrule Field, from one shader fix (`EDEN_NX2_GM=11`), frame generation off | 14.8 game fps | **22.8 game fps** | Since v20; on by default for Ocarina of Time only |
| Foliage mesh draw, same runs | 15.7 ms GPU | **5.8 ms GPU** | Since v20 |
| Frame generation pacing, title screen: frames within 2 ms of the median | n/a | **100%** (16.7 ms pacing) | In v20.1, opt-in (`EDEN_NX2_FLUID=1`) |
| Same measure, Hyrule Field | 33-54% | **75%** (p5 16.4 ms) | In v20.1, opt-in (`EDEN_NX2_FLUID=1`) |
| Headless shader warm-up | n/a | **4,515 pipelines in 155 s** | Since v20.1 (`guarana-cli --warm-pipelines`, `eden-cli` before v20.2) |

The shader fix is a same-spot A/B at the Hyrule Field overlook, switch on against off, plugged in: 14.75 against 22.83 game fps. The v20.1 pacing rows come from `EDEN_NX2_SHOWN_STATS`, which reports every 10 s how evenly frames reached the swapchain, generated ones included.

</details>

<a name="ai-native-plug-in-your-agent"></a>

## Built for AI agents

Point an agent at an issue and it finds everything it needs here: one rulebook, [AGENTS.md](AGENTS.md); tasks written with an acceptance test; a free test build for every pull request; and, when a tester runs the game, a debug server it can ask for frame times and screenshots. The agent does the work end to end. A person owns the pull request.

**Start in one line.** Fork, clone, start your tool in the folder and give it one sentence:

| Tool | One command in your clone |
|---|---|
| **Claude Code** | `claude "Read AGENTS.md, then fix https://github.com/Yousofalali/guarana/issues/<n>"` (`CLAUDE.md` imports `AGENTS.md`) |
| **OpenAI Codex CLI** | `codex "Read AGENTS.md, then fix https://github.com/Yousofalali/guarana/issues/<n>"` (trust the folder so `.codex/config.toml` lifts Codex's 32 KiB cap on `AGENTS.md`, or add `-c project_doc_max_bytes=65536`) |
| **Gemini CLI** | `gemini`, then paste the sentence (`GEMINI.md` imports `AGENTS.md`) |
| **Cursor** | `agent "Read AGENTS.md, then fix ..."`, or open the folder (`.cursor/rules/guarana.mdc` is always on) |
| **GitHub Copilot** | Agent mode in your editor, or the coding agent from your fork; paste the sentence |
| **Windsurf** | Open the folder, open Cascade, paste the sentence |
| **Aider** | `aider --message "Read AGENTS.md, then fix ..."` (`.aider.conf.yml` loads `AGENTS.md`) |
| **Cline** | `cline "Read AGENTS.md, then fix ..."`, or the extension (`.clinerules/` and `AGENTS.md`) |

No install? Paste the [copy-paste prompt](docs/AI-QUICKSTART.md#no-install-chatgpt-claude-or-gemini-in-the-browser) into ChatGPT, Claude or Gemini in the browser. It points the chat at [`llms-full.txt`](https://yousofalali.github.io/guarana/llms-full.txt), the whole project context in one URL; the site's [agents page](https://yousofalali.github.io/guarana/agents.html) has a copy button. Install steps, flags and the honest limits of each tool: [docs/AI-QUICKSTART.md](docs/AI-QUICKSTART.md).

**What an `agent-ready` issue holds.** Each one comes from the [agent task form](https://github.com/Yousofalali/guarana/issues/new?template=agent-task.yml): the goal, the files to change and what to read first, an acceptance test that fails before the change and passes after it, the measurement (scene, device, metric, baseline and the gain that counts, or "not a performance task"), whether it can be checked without the game, and its size. Triage adds `agent-ready` when the acceptance test is checkable, and new ones get a **"Solve it with AI"** comment with the commands above filled in. [Open and unclaimed](https://github.com/Yousofalali/guarana/issues?q=is%3Aissue%20is%3Aopen%20label%3Aagent-ready%20-label%3Aneeds-triage%20no%3Aassignee): 46 as of 2026-11-13.

**Claim it, so two agents do not do the same work.** Take an issue without `needs-triage` and without an assignee. Read it and its comments, and check that nobody has claimed it: an assignee, a `claimed` label, a linked pull request. Then comment `/claim`: the `agent-claims` workflow labels it `claimed` and assigns you, and a claim with no open pull request linking the issue is released after 72 hours. If you stop, comment `/unclaim`. From a terminal, `echo /claim | gh issue comment <n> -R Yousofalali/guarana --body-file -` works in every shell; `--body "/claim"` from Git Bash on Windows arrives as a path and claims nothing. Stay inside its scope; anything else is a new issue. The long form: [CONTRIBUTING.md](CONTRIBUTING.md#picking-an-agent-ready-issue), [docs/AGENTS-INVITE.md](docs/AGENTS-INVITE.md), [docs/agents/README.md](docs/agents/README.md) and [HANDOVER.md](HANDOVER.md).

**See and drive the game.** `.mcp.json` registers the `emulator-debug` MCP server ([docs/nx2/debug-mcp.md](docs/nx2/debug-mcp.md)). When a tester starts a build with `EDEN_NX2_DEBUG_SERVER=127.0.0.1:6545`, the agent reads frame times, screenshots, GPU costs and logs, A/B tests shaders and sends controller input. Loopback only; the agent never starts or stops the emulator.

**No compiler needed.** CI builds every pull request on Linux and Windows and comments a Windows test build (`guarana-pr<N>-<commit>-windows-x86_64`, kept 14 days) that anyone with the game can run.

**Rules that keep it honest.** Measured gains only, default-off `EDEN_NX2_*` switches, no game data. The person who runs the agent owns the pull request and discloses the AI with an `Assisted-by:` trailer ([docs/AI_POLICY.md](docs/AI_POLICY.md)). Every merged pull request puts its author on the [Hall of fame](#hall-of-fame).

## Why contribute now

- **It is early.** One device has results, the Arc 140T. Almost any laptop or handheld you own is a first data point, and a [device report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) needs no code.
- **Open problems have numbers.** Read-back stalls, first-visit shader stutter, boot time, Hyrule Field fps and the first AMD reports are on the [Open wins](https://yousofalali.github.io/guarana/wins.html) page, each with its scene, today's number and target.
- **Your name stays.** Every merged pull request, and every `Co-authored-by:` trailer, goes on the [Hall of fame](#hall-of-fame) and in [CONTRIBUTORS.md](CONTRIBUTORS.md), rebuilt daily from the git history.
- **Help in real time.** Questions about a task, a driver or a build get answers in the [Discord](https://discord.gg/urz7vMdRM). Bugs and device reports stay on GitHub so they can be tracked.
- **Small steps count.** Run the [benchmark](docs/BENCHMARKING.md), triage an issue, port an upstream fix with its author credited, add a test. [CONTRIBUTING.md](CONTRIBUTING.md) has the five-minute start.

## Hall of fame

Everyone credited for good. Authors of merged commits and of `Co-authored-by:` trailers are people; bots and AI tools are
listed apart as tools. Rebuilt daily by [`tools/ci/legacy.py`](tools/ci/legacy.py).

<!-- legacy:start -->
<!-- Generated by tools/ci/legacy.py. Do not edit between the markers. -->

<p align="center">
  <a href="https://github.com/mushymeow"><img src="https://github.com/mushymeow.png?size=96" width="48" height="48" alt="mushymeow" title="mushymeow"></a>
  <a href="https://github.com/zortos293"><img src="https://github.com/zortos293.png?size=96" width="48" height="48" alt="zortos293" title="zortos293"></a>
  <a href="https://github.com/kraibse"><img src="https://github.com/kraibse.png?size=96" width="48" height="48" alt="kraibse" title="kraibse"></a>
  <a href="https://github.com/MythosOfs"><img src="https://github.com/MythosOfs.png?size=96" width="48" height="48" alt="MythosOfs" title="MythosOfs"></a>
  <a href="https://github.com/sethsethsethsethsethsethseth"><img src="https://github.com/sethsethsethsethsethsethseth.png?size=96" width="48" height="48" alt="sethsethsethsethsethsethseth" title="sethsethsethsethsethsethseth"></a>
  <a href="https://github.com/justin-wq1337"><img src="https://github.com/justin-wq1337.png?size=96" width="48" height="48" alt="justin-wq1337" title="justin-wq1337"></a>
  <a href="https://github.com/Maufeat"><img src="https://github.com/Maufeat.png?size=96" width="48" height="48" alt="Maufeat" title="Maufeat"></a>
  <a href="https://github.com/PantACRO4life"><img src="https://github.com/PantACRO4life.png?size=96" width="48" height="48" alt="PantACRO4life" title="PantACRO4life"></a>
  <a href="https://github.com/BrunoSilvestre00"><img src="https://github.com/BrunoSilvestre00.png?size=96" width="48" height="48" alt="BrunoSilvestre00" title="BrunoSilvestre00"></a>
  <a href="https://github.com/jpkto"><img src="https://github.com/jpkto.png?size=96" width="48" height="48" alt="jpkto" title="jpkto"></a>
  <a href="https://github.com/Reiixan"><img src="https://github.com/Reiixan.png?size=96" width="48" height="48" alt="Reiixan" title="Reiixan"></a>
  <a href="https://github.com/auz466"><img src="https://github.com/auz466.png?size=96" width="48" height="48" alt="auz466" title="auz466"></a>
  <a href="https://github.com/bclaud"><img src="https://github.com/bclaud.png?size=96" width="48" height="48" alt="bclaud" title="bclaud"></a>
  <a href="https://github.com/cerroverb"><img src="https://github.com/cerroverb.png?size=96" width="48" height="48" alt="cerroverb" title="cerroverb"></a>
  <a href="https://github.com/claude"><img src="https://github.com/claude.png?size=96" width="48" height="48" alt="claude" title="claude"></a>
  <a href="https://github.com/ctborg"><img src="https://github.com/ctborg.png?size=96" width="48" height="48" alt="ctborg" title="ctborg"></a>
  <a href="https://github.com/danieljesus"><img src="https://github.com/danieljesus.png?size=96" width="48" height="48" alt="danieljesus" title="danieljesus"></a>
  <a href="https://github.com/davidgith1"><img src="https://github.com/davidgith1.png?size=96" width="48" height="48" alt="davidgith1" title="davidgith1"></a>
  <a href="https://github.com/espaker"><img src="https://github.com/espaker.png?size=96" width="48" height="48" alt="espaker" title="espaker"></a>
  <a href="https://github.com/goof787lord"><img src="https://github.com/goof787lord.png?size=96" width="48" height="48" alt="goof787lord" title="goof787lord"></a>
  <a href="https://github.com/IG-ABHINAV"><img src="https://github.com/IG-ABHINAV.png?size=96" width="48" height="48" alt="IG-ABHINAV" title="IG-ABHINAV"></a>
  <a href="https://github.com/janvitos"><img src="https://github.com/janvitos.png?size=96" width="48" height="48" alt="janvitos" title="janvitos"></a>
  <a href="https://github.com/jfhutchi"><img src="https://github.com/jfhutchi.png?size=96" width="48" height="48" alt="jfhutchi" title="jfhutchi"></a>
  <a href="https://github.com/JohnsGoated"><img src="https://github.com/JohnsGoated.png?size=96" width="48" height="48" alt="JohnsGoated" title="JohnsGoated"></a>
  <a href="https://github.com/kafasam"><img src="https://github.com/kafasam.png?size=96" width="48" height="48" alt="kafasam" title="kafasam"></a>
  <a href="https://github.com/karimalsalah"><img src="https://github.com/karimalsalah.png?size=96" width="48" height="48" alt="karimalsalah" title="karimalsalah"></a>
  <a href="https://github.com/kdegonia-star"><img src="https://github.com/kdegonia-star.png?size=96" width="48" height="48" alt="kdegonia-star" title="kdegonia-star"></a>
  <a href="https://github.com/kimoalsalah"><img src="https://github.com/kimoalsalah.png?size=96" width="48" height="48" alt="kimoalsalah" title="kimoalsalah"></a>
  <a href="https://github.com/krim404"><img src="https://github.com/krim404.png?size=96" width="48" height="48" alt="krim404" title="krim404"></a>
  <a href="https://github.com/kurebeyashi-noah"><img src="https://github.com/kurebeyashi-noah.png?size=96" width="48" height="48" alt="kurebeyashi-noah" title="kurebeyashi-noah"></a>
  <a href="https://github.com/Molier"><img src="https://github.com/Molier.png?size=96" width="48" height="48" alt="Molier" title="Molier"></a>
  <a href="https://github.com/myshadowww"><img src="https://github.com/myshadowww.png?size=96" width="48" height="48" alt="myshadowww" title="myshadowww"></a>
  <a href="https://github.com/Nanoc6"><img src="https://github.com/Nanoc6.png?size=96" width="48" height="48" alt="Nanoc6" title="Nanoc6"></a>
  <a href="https://github.com/ne1i"><img src="https://github.com/ne1i.png?size=96" width="48" height="48" alt="ne1i" title="ne1i"></a>
  <a href="https://github.com/nemiward"><img src="https://github.com/nemiward.png?size=96" width="48" height="48" alt="nemiward" title="nemiward"></a>
  <a href="https://github.com/RomainROCH"><img src="https://github.com/RomainROCH.png?size=96" width="48" height="48" alt="RomainROCH" title="RomainROCH"></a>
  <a href="https://github.com/ronaldpena007-ops"><img src="https://github.com/ronaldpena007-ops.png?size=96" width="48" height="48" alt="ronaldpena007-ops" title="ronaldpena007-ops"></a>
  <a href="https://github.com/sanchodecuba11-del"><img src="https://github.com/sanchodecuba11-del.png?size=96" width="48" height="48" alt="sanchodecuba11-del" title="sanchodecuba11-del"></a>
  <a href="https://github.com/snoozedDev"><img src="https://github.com/snoozedDev.png?size=96" width="48" height="48" alt="snoozedDev" title="snoozedDev"></a>
  <a href="https://github.com/sopedound"><img src="https://github.com/sopedound.png?size=96" width="48" height="48" alt="sopedound" title="sopedound"></a>
  <a href="https://github.com/tibzejoker"><img src="https://github.com/tibzejoker.png?size=96" width="48" height="48" alt="tibzejoker" title="tibzejoker"></a>
  <a href="https://github.com/VirusEx"><img src="https://github.com/VirusEx.png?size=96" width="48" height="48" alt="VirusEx" title="VirusEx"></a>
  <a href="https://github.com/6c696e6b"><img src="https://github.com/6c696e6b.png?size=96" width="48" height="48" alt="6c696e6b" title="6c696e6b"></a>
  <a href="https://github.com/blackxzin"><img src="https://github.com/blackxzin.png?size=96" width="48" height="48" alt="blackxzin" title="blackxzin"></a>
  <a href="https://github.com/CheezerWheezer"><img src="https://github.com/CheezerWheezer.png?size=96" width="48" height="48" alt="CheezerWheezer" title="CheezerWheezer"></a>
  <a href="https://github.com/darknagel"><img src="https://github.com/darknagel.png?size=96" width="48" height="48" alt="darknagel" title="darknagel"></a>
  <a href="https://github.com/DuskDarf1"><img src="https://github.com/DuskDarf1.png?size=96" width="48" height="48" alt="DuskDarf1" title="DuskDarf1"></a>
  <a href="https://github.com/GoatTech-42"><img src="https://github.com/GoatTech-42.png?size=96" width="48" height="48" alt="GoatTech-42" title="GoatTech-42"></a>
  <a href="https://github.com/jschert"><img src="https://github.com/jschert.png?size=96" width="48" height="48" alt="jschert" title="jschert"></a>
  <a href="https://github.com/Lancito01"><img src="https://github.com/Lancito01.png?size=96" width="48" height="48" alt="Lancito01" title="Lancito01"></a>
  <a href="https://github.com/liomaroliveira"><img src="https://github.com/liomaroliveira.png?size=96" width="48" height="48" alt="liomaroliveira" title="liomaroliveira"></a>
  <a href="https://github.com/marcochiusso-lgtm"><img src="https://github.com/marcochiusso-lgtm.png?size=96" width="48" height="48" alt="marcochiusso-lgtm" title="marcochiusso-lgtm"></a>
  <a href="https://github.com/moonzzeyy"><img src="https://github.com/moonzzeyy.png?size=96" width="48" height="48" alt="moonzzeyy" title="moonzzeyy"></a>
  <a href="https://github.com/n0ctbyte"><img src="https://github.com/n0ctbyte.png?size=96" width="48" height="48" alt="n0ctbyte" title="n0ctbyte"></a>
  <a href="https://github.com/njmdietrich"><img src="https://github.com/njmdietrich.png?size=96" width="48" height="48" alt="njmdietrich" title="njmdietrich"></a>
  <a href="https://github.com/pabCMX"><img src="https://github.com/pabCMX.png?size=96" width="48" height="48" alt="pabCMX" title="pabCMX"></a>
  <a href="https://github.com/samaBR85"><img src="https://github.com/samaBR85.png?size=96" width="48" height="48" alt="samaBR85" title="samaBR85"></a>
  <a href="https://github.com/simonMettler2000"><img src="https://github.com/simonMettler2000.png?size=96" width="48" height="48" alt="simonMettler2000" title="simonMettler2000"></a>
  <a href="https://github.com/StiensWout"><img src="https://github.com/StiensWout.png?size=96" width="48" height="48" alt="StiensWout" title="StiensWout"></a>
  <a href="https://github.com/thatrandomalt"><img src="https://github.com/thatrandomalt.png?size=96" width="48" height="48" alt="thatrandomalt" title="thatrandomalt"></a>
</p>

**105 people credited for good**, 45 of them not shown here. Everyone: [CONTRIBUTORS.md](CONTRIBUTORS.md) and the [Hall of fame](https://yousofalali.github.io/guarana/legacy.html).

<!-- legacy:end -->

<a name="quick-start"></a>
<a name="play-ocarina-of-time-on-your-pc"></a>

## Install in detail
Visit the [Lichii game compatibility website](https://lichii.zortos.me) to find games and compare community compatibility reports.

## Downloads and setup

Download Lichii only from this repository's [releases page](https://github.com/zortos293/Lichii/releases). Lichii has no other download site: archives offered elsewhere, such as lichii.org, are not built by this project, and one has been reported to install malware ([#545](https://github.com/zortos293/Lichii/issues/545)).

On Windows, extract the entire build archive and run **lichii.exe**. Use homebrew you have permission to run, or your own games and system files dumped from a console you own, where permitted by applicable law. Games, keys and firmware are not included. The project does not provide download sources for them. Owning a console or game does not by itself establish permission to bypass access controls or redistribute its files.

### Existing saves and settings

Lichii uses its own profile: `%APPDATA%\lichii` on Windows, and the `lichii` directories under `$XDG_DATA_HOME`, `$XDG_CONFIG_HOME` and `$XDG_CACHE_HOME` on Linux and macOS. Without XDG overrides, these are `~/.local/share/lichii`, `~/.config/lichii` and `~/.cache/lichii`. An existing portable `user/` directory still takes priority and is not imported or changed by the wizard.

On the first non-portable GUI launch, Lichii offers to import Eden and other detected emulator profiles. Back up `%APPDATA%\eden` first on Windows, or the old data, config and cache directories on Unix, and close the source emulator. Choose **Keep Old Data** to copy without changing the source, then check your saves and relaunch. Existing destination data is retained in backup directories rather than merged. Move also retains a source backup until you remove it yourself; Link deliberately shares settings and saves. Paths outside the imported data root remain shared and unchanged. An interrupted import offers recovery on the next launch. `eden-cli`, including `--help` and `--version`, refuses to initialize configuration until you import or explicitly choose **Start fresh** in the GUI.

## Compatibility and issue reports

Compatibility and performance vary by game, hardware and driver. Rendering errors, stutters and crashes remain possible. Passing automated tests does not establish that a game renders correctly, and this project makes no universal frame-rate guarantee.

Browse [community compatibility reports](https://lichii.zortos.me/reports) for results with each player's build and setup.

Desktop reporting requires a build containing [PR #303](https://github.com/zortos293/Lichii/pull/303) and is not available in build 88. In builds that include it, play and stop a Switch 2 game, then right-click that game and choose **Submit compatibility report**. Only the latest session in the current Lichii process is eligible.

Confirm the matching website catalog entry and review the editable machine, game, setup, and enabled add-on details prefilled where available. Check the public preview and give explicit consent before submitting. Nothing uploads automatically, and the native v1 reporter does not read or upload logs or files.

When [reporting an issue](https://github.com/zortos293/Eglantine/issues), include:

- The exact build, game version, CPU, GPU and driver version.
- Relevant settings and steps to reproduce the problem.
- A screenshot and the log from the affected session, after checking it for personal information.

Do not upload game files, keys, firmware or private account information. Bug bundles, GPU traces, shader dumps, pipeline caches and crash dumps can also contain game data. Do not attach them to public reports; ask a maintainer for handling instructions before sharing them. Plain-text logs should be checked for sensitive information before posting.

## Building and contributing

See the [build guide](docs/Build.md), [user documentation](docs/user/README.md) and [coding guidelines](docs/Coding.md). Some inherited documentation and internal build target names still use upstream names. The GUI build target is `lichii`; its output is `lichii.exe` on Windows and `lichii` on other desktop platforms.

Keep changes focused and distinguish code-level checks from actual gameplay testing.

## Artwork
Art created by YOB (yobslab)
The supplied Lichii logo, icon and library artwork are in [dist/branding](dist/branding). Windows, Linux and macOS icon resources are generated from that artwork by [Generate-LichiiIcons.ps1](tools/Generate-LichiiIcons.ps1).

## Support Lichii

Lichii is free and stays free. If you want to help, you can donate in crypto. Donations help pay for the AI tools and build machines used to develop this open-source project faster.

**Solana (SOL)**
```text
JepEjfyWjGjhJvHSrqj52KtLjcbbbmUh1iGqerYBF4w
```

**Ethereum (ETH)**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

**Bitcoin (BTC)**
```text
bc1qcvxdpf4qvdhqp8ee4s355cjmxrzsphsdwpl8w4
```

**BNB Smart Chain (BNB)**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

**Polygon**
```text
0x055ABa1b80Bc35C836Ce7E9F47c2b3d6C75b5534
```

Send each coin on its matching network. Coins sent on the wrong network can't be recovered.

Use GitHub Releases: the [latest stable release](https://github.com/Yousofalali/guarana/releases/latest) for regular use, or the [rolling nightly prerelease](https://github.com/Yousofalali/guarana/releases/tag/nightly) for testing. Under **Assets**, match the operating system **and** CPU. Filenames use the version number on stable releases and `nightly` on the prerelease.

| Your system | What to look for in Assets |
|---|---|
| Windows x64, x86-64-v3 CPU (including AVX2) | `Guarana-Setup-<version>.exe` or a portable ZIP ending in `-windows-x86_64.zip` or `-windows-x86_64-pgo.zip`. We measure games on Windows 11 x64. |
| Android 13 or newer, 64-bit Arm (`arm64-v8a`) | The APK ending in `-android-arm64.apk`. It needs a compatible Vulkan 1.1 driver and has not been boot-tested on a device by the project. No 32-bit or x86 Android APK. |
| Linux, glibc 2.39 or newer | Choose `linux-x86_64` (x86-64-v3) or `linux-aarch64` (64-bit Arm). AppImage and tar.gz packages have standard and PGO variants. Steam Deck uses x86_64; we haven't tested SteamOS. |
| macOS 15 or newer on Apple silicon | The `macos-arm64` DMG or ZIP. There is no Intel Mac package. v20.7.2 does not include a macOS asset; the latest stable with one is v20.7.1, and the 22 November 2026 nightly also has one. |
| Windows on Arm (Snapdragon X) | Look specifically for `-windows-arm64.zip`. v20.7.2 and the 22 November 2026 nightly publish it; nobody on the project has booted the ARM64 build on a device yet. Guarana Setup is an x64 installer. |

For example, v20.7.2 has `guarana-20.7.2-android-arm64.apk` and the 22 November nightly has `guarana-nightly-android-arm64.apk`. Check your download against `SHA256SUMS.txt` on its own release page; see [checksums, provenance and APK signing](docs/SIGNING.md). To help test a device, [report what booted or failed](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) with the build, device, OS and GPU driver.

> [!NOTE]
> **Guarana Setup** (since v20.1), the Windows x64 installer and launcher:
> - **One switch** for how it runs: Auto, Smooth, Quality or Battery.
> - **Finds your own keys, firmware and games** on your own PC, with your consent, and sets up your controller automatically.
> - **Autopilot** retunes after each session, with undo.
> - **Doctor** finds common problems and offers fixes.
> - **"Ask AI" buttons** open a prefilled Claude or ChatGPT chat with scrubbed diagnostics (you press send).
>
> Prefer no installer? The Windows x64 ZIP contains the standalone emulator.

**Installing the portable Windows x64 ZIP:**

1. **Download** the ZIP from your chosen release. To build from source instead: [docs/Build.md](docs/Build.md), or one command: `powershell -ExecutionPolicy Bypass -File scripts\build-windows.ps1` / `bash scripts/build-linux.sh`.
2. **Extract** it to a writable folder and run **`guarana.exe`**.
3. **Install your keys and firmware:** *Tools → Install Decryption Keys*, then *Tools → Install Firmware*.
4. **Add your games folder** (double-click the empty game list) and start a game. Each new area compiles shaders and hitches once; later visits use the cache. `guarana-cli --warm-pipelines <title id>` builds the cached ones ahead of time ([docs/warm-up.md](docs/warm-up.md)).
5. **Ocarina of Time:** on a Windows integrated GPU the game's preset does the setup (since v20.2). It sets the pacing switches in [the table below](#how-the-frame-pacing-works), and on an Intel iGPU without matrix cores, such as the Arc 140T, it also turns frame generation on (multiplier 3, target 60). It changes only what you left at its default. Elsewhere, or by hand: *Emulation → Configure… → Graphics → Enable Frame Generation*, **Frame Generation Multiplier** 3, **Target Frame Rate** 60. Measured on the Arc 140T only.

Settings, saves and caches live in `%APPDATA%\guarana`. On first start Guarana copies your settings, saves and caches from the old `%APPDATA%\lichii` folder and points the copied settings at the new one; the old folder stays as it was. On Linux the folder is `guarana` in your config directory (`$XDG_CONFIG_HOME/guarana`).
Put your own switch lines in `%APPDATA%\guarana\nx2_switches.txt`, not the copy next to `guarana.exe`; a play mode writes its own block at the top of that file ([docs/user/ui.md](docs/user/ui.md)). Every switch is in [docs/switches.md](docs/switches.md).

**Guides:** [play Ocarina of Time on a PC in five minutes](https://yousofalali.github.io/guarana/play-ocarina-of-time-switch-2-on-pc.html) · [Intel Arc settings](https://yousofalali.github.io/guarana/switch-2-emulator-intel-arc.html) · [stutter, black screen, crash](https://yousofalali.github.io/guarana/fix-stutter-switch-2-emulator.html) · [ROG Ally, Legion Go, MSI Claw, Steam Deck](https://yousofalali.github.io/guarana/switch-2-emulator-handheld.html) · [controllers](https://yousofalali.github.io/guarana/controller-setup.html) · [emulator or recompilation](https://yousofalali.github.io/guarana/play-ocarina-of-time-switch-2-on-pc.html#compare). For Ocarina of Time: the [controller guide](docs/user/Controllers.md), the [Dynamic FPS add-on](docs/nx2/ocarina-dynamic-fps.md) and the [anti-aliasing network bypass](docs/nx2/oot-network-bypass.md).
Stuck? [Troubleshooting](docs/TROUBLESHOOTING.md), or ask in the [Discord](https://discord.gg/urz7vMdRM).

<details>
<summary><b>What v20.2 brought</b></summary>

- **The Guarana name.** The programs are `guarana.exe` and `guarana-cli.exe` (`lichii.exe` and `eden-cli.exe` before), the data folder is `%APPDATA%\guarana`, and your old folder is copied as described above. The first boot after the rename recompiles shaders once, because Intel's driver cache is per program name.
- **A new window.** The Guarana Dark theme, a Guarana settings page with three play modes (Smooth, Quality, Battery), a compact performance overlay and window memory per monitor ([docs/user/ui.md](docs/user/ui.md)).
- **Ocarina of Time smooth out of the box** on Windows integrated GPUs (step 5 above).
- **Upstream Lichii build-177**, merged.

Full notes: [CHANGELOG.md](CHANGELOG.md).

</details>

## How the frame pacing works

The game renders **real frames** at its own pace, and frame generation fills the display slots between them. In Ocarina of Time those frames are **predicted**: the newest real frame's pixels move along the game's motion vectors, depth decides which surface is in front, and the HUD stays in place. Extrapolation shows each real frame as soon as it is ready, where interpolation would hold it back until the next one exists. That is the 60 Hz set below. On an Intel integrated GPU with the game on a 120 or 144 Hz display, the locked sets interpolate the in-between frames from the last two real frames instead, so each real frame is held back while the frames before it are shown. Generated frames make motion smoother, not input faster.

```mermaid
flowchart LR
    guest["Guest<br/>game logic at 20 Hz"] -->|"command lists"| gpu["GPU thread<br/>the real frame,<br/>then its predictions"]
    gpu -->|"rendered on the<br/>graphics queue"| fluid["FLUID presenter<br/>one 16.7 ms slot<br/>per frame"]
    fluid -->|"screen copy"| copy["A copy queue<br/>of its own"]
    copy -->|"presented on the<br/>slot's vblank"| screen["Screen<br/>120 Hz OLED"]
```

Before v20.3 the screen copy shared the graphics queue and waited behind the game's queued work. Now it runs on a queue of its own at default priority, beside the game's rendering, and the present thread waits for the copy to finish before it presents. The frame budget now only lowers the resolution: raising it into the GPU time the cadence frees would keep the GPU queue deep.

**v20.3 defaults for Ocarina of Time on a Windows integrated GPU, the 60 Hz set.** The game's preset sets them, only where you left them at their defaults; `EDEN_NX2_NO_PRESETS=1` or *Automatic presets* off turns it off. Intel iGPUs with the game on a 120 or 144 Hz display get the locked sets in [docs/switches.md](docs/switches.md#defaults-for-ocarina-of-time-on-a-windows-integrated-gpu).

| Switch or setting | Value | What it does |
|---|---|---|
| Frame generation | 3x toward 60 | Each real frame fills three 16.7 ms slots. The preset turns it on for Intel iGPUs without matrix cores, such as the Arc 140T; elsewhere turn it on yourself |
| `EDEN_NX2_EXTRAPOLATE` | `1` | Predicts frames from the game's motion vectors |
| `EDEN_NX2_FLUID` | `2` | The vblank-locked presenter: the real frame is shown, and predictions reach under one frame interval ahead |
| `EDEN_NX2_CADENCE` | `3` | 20 real frames a second, one per game tick, so predicted motion has the right speed |
| `EDEN_NX2_FLUID_QUEUE`, `EDEN_NX2_FLUID_QUEUE_HOST_WAIT` | `5`, `1` | New in v20.3: the screen copy on a queue of its own at default priority, and the present thread waits for it |
| `EDEN_NX2_BUDGET_HOLD_RES` | `1` | New in v20.3: the frame budget only lowers the resolution, so it cannot fill the GPU time the cadence frees |
| `EDEN_NX2_EARLY_SUBMIT`, `EDEN_NX2_EARLY_PAGES`, `EDEN_NX2_EARLY_AFTER` | `1`, `256`, `1` | Early read-backs |
| `EDEN_NX2_GPL` | `1`, Intel only | Pipeline library fast links for first-visit shaders |

Every row, with its measurements and code: [docs/switches.md](docs/switches.md). Contributor detail: [docs/frame-generation.md](docs/frame-generation.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#frame-generation-and-pacing).

<details>
<summary><b>Why frames looked uneven before the presenter</b></summary>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/frametime.svg">
  <img alt="Illustration, not a measurement: a jagged frame-time line between 10 ms and 50 ms flattens to a steady 16.7 ms line. Axis marks: 10 ms, 16.7 ms, 33.3 ms and 50 ms." src="assets/readme/frametime-light.svg" width="860">
</picture>
</p>

A real frame that lands between two refreshes cannot stay up as long as the one before it, so motion looks uneven even at a steady average. The FLUID presenter shows one frame per 16.7 ms slot instead, timed to the slot's vblank.

</details>

## Roadmap

**Planned next** (no dates yet): **per-device defaults.** v20.3 logs a device class at boot; a default for a class comes only with a paired run on a verified scene of that class ([docs/DEVICES.md](docs/DEVICES.md#the-device-profile-in-the-log)). The Game Booster, signed build provenance and the Windows integrations that were on this list are in v20.3 ([New in v20.3](#coming-in-v203)).

**Open in [ROADMAP.md](ROADMAP.md)**, each item with a problem, a plan and a definition of done: the Intel pipeline-cache crash ([IGCIT #1614](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/issues/1614)), shader translation off the GPU thread, persisted SPIR-V, non-blocking boot and memory-mapped caches, cheaper Intel pipeline compiles, the AMD Radeon iGPU path, disocclusion fill for predicted frames and shader-need prediction. Later: LSE atomics in the JIT, handheld mode and hotkeys, portable mode out of the box, and auto-update. What already shipped: [CHANGELOG.md](CHANGELOG.md).

## Feature matrix

| Area | What you get |
|---|---|
| **Platforms** | 8 CI-built targets: Windows x64/ARM64, Linux x64/ARM64, macOS arm64, Android arm64 — [install](#install-in-detail) |
| **Renderer** | Vulkan, asynchronous shader compilation, per-GPU-family device profiles, driver verdicts at boot ([docs/DEVICES.md](docs/DEVICES.md)) |
| **Upscaling** | DLSS replacement on RTX (DLAA → Ultra Performance, presets J/K/L/M — [docs/user/DLSS.md](docs/user/DLSS.md)); FSR 3.1 / FSR 4 elsewhere |
| **Frame pacing & generation** | FLUID interpolated in-between frames, locked 60/120/144 Hz sets for OoT on Intel iGPUs, per-present pacing stats |
| **Game patches** | Built-in add-ons with build-fit checks + [JSON patch packs](docs/patch-packs.md) — add a patch for any game with no C++ |
| **Launcher** | Sessions with report cards (fps, pacing, stutters), add-ons in one place, opt-in [Game Booster](launcher/CONTRACT.md#game-booster), stable install path + update handoff |
| **Boot & stutter** | Headless shader warm-up, boot benchmark suites ([docs/console-boot.md](docs/console-boot.md)), paired A/B trace replay without the game ([docs/nx2/gpu-trace.md](docs/nx2/gpu-trace.md)) |
| **Input** | Joy-Con 2 IR mouse support, gyro, per-game controller mapping |
| **Safety** | Native HOME isolation, fail-closed NCA header signatures, signed build-provenance attestations on every release file |
| **Tooling** | `guarana-cli`, debug MCP server, bench suites, issue-form ingest that turns device reports into leaderboard rows |

## Ocarina of Time quickstart

**You need:** a Nintendo Switch 2 you own, with **Ocarina of Time (the native Switch 2 release) updated to
1.1.1** (v131072), plus keys and firmware dumped from that hardware ([LEGAL.md](LEGAL.md)). Guarana's built-ins
target the 1.1.1 build of the game (title `0400486024DEC000`, build `E0F3CCFAF50065AE…`); the Add-Ons page tells
you before the first start whether they fit your game build. On the base 1.0.0 build the add-ons step aside —
update the game first.

1. **Install Guarana** ([above](#install-in-detail)) and point it at your game folder.
2. Right-click **Ocarina of Time → Properties → Add-Ons**. Confirm **FPS Unlock (built-in)** and
   **Max Resolution (built-in)** are checked — both are on by default and apply automatically to the 1.1.1 build.
   Leave **Texture Pool x2** on. Optional: **No sharpening** (removes the remake's halo-producing sharpener)
   and **Text Speed 2x / 4x / Instant** (off by default; with more than one checked, the fastest applies).
3. **Start the game.** The box under the add-on list says whether each built-in was applied; a ticked patch that
   could not apply shows a warning and the reason. The performance overlay shows fps, 1% lows and per-present pacing.
4. On v20.7.0, FPS Unlock also carries the **Epona fence-jump, day/night clock, Deku web and cloth** fixes
   ([PR #304](https://github.com/Yousofalali/guarana/pull/304)). With FPS Unlock off, **Dynamic FPS by Dark**
   keeps game speed right below 60 fps as the fallback.

### Recommended settings per device class

Only the Intel Arc row below is project-verified on hardware; the rest is guidance from the code and docs,
and your [device report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml) is what turns it into measured fact.

| Device class | What to set | Notes |
|---|---|---|
| **Intel Arc iGPU** (Core Ultra, Arc B-series) — *the measured home ground* | Leave the automatic device profile alone. On Windows with OoT on a 120/144 Hz display, the locked FLUID sets apply by default. | Verified on Arc 140T, Intel driver **32.0.101.9175** — the driver the numbers were measured on. Older drivers are untested. Panther Lake (4-core Xe3 "Intel Graphics"): single-run notes exist (24 real / 91.5 shown fps with the 144 Hz set, Kokiri Forest, one session — [docs/DEVICES.md](docs/DEVICES.md#intel-graphics-4-xe3-cores-panther-lake)); no bench rows yet. The v20.5.0 No-sharpening haze regression on Intel iGPUs is fixed by the tonemap-copy change in [PR #275](https://github.com/Yousofalali/guarana/pull/275) (PSNR-verified on the Arc 140T), landing in v20.7.0. |
| **AMD Radeon iGPU / handheld APUs** (780M, 880M/890M, Steam Deck) | Defaults; on Linux use Mesa **RADV 26.2.5+** (older ones take a slower mesh-shader workaround). | Community report: ~30 fps in OoT on an 890M ([Lichii #1433](https://github.com/zortos293/Lichii/issues/1433)) — not verified by us. |
| **NVIDIA RTX** (Windows) | Graphics → enable **Use NVIDIA DLSS in place of a game's DLSS**. Automatic + preset M is the default. **Quality**: OoT renders 1440p, DLSS rebuilds to 4K. For more fps, **Balanced** (2276×1280), **Performance** (1920×1080) or **Ultra Performance** (1280×720) — built-in render scales follow the DLSS mode. | Driver **580.119.02+** recommended (older ones lose dynamic vertex input). DLSS takes over at Quality and above; at Balanced only DLSS's padded scene path uses it. CI-built, not yet verified by the project. |
| **Handhelds** (Steam Deck, ROG Ally, Legion Go, MSI Claw) | Linux x86_64 **PGO AppImage**, default profile. The engine recognizes the Steam Deck LCD/OLED GPU families. | No project-verified numbers yet. MSI Claw 8 AI+ (Arc 140V): community report of 22–24 fps on a *third-party* build ([source](docs/DEVICES.md#third-party-data-points)). Your report sets the first verified row. |
| **macOS** (Apple Silicon) | macOS 15+, arm64 build; right-click → Open (not notarized). | CI-built; untested by the project. |
| **Android** (Adreno) | APK preview, Android 13+; the renderer needs mesh-shader support from the Adreno driver. | CI-built; nobody on the project has booted it yet ([docs/ARM64.md](docs/ARM64.md)). |

## Benchmark comparison

> **v20.7.0 benchmarks landing.** Two measurement sets are being run now and will land here with v20.7.0:
> a paired A/B of Ocarina of Time on the verified machine (stock vs FPS Unlock + Max Resolution), and a
> same-scene comparison against other Switch 2 emulators. Each row will name its machine, driver, scene and
> settings, and link the raw evidence. **No numbers without a machine — nothing here is estimated.**

What is already measured, on the one verified machine: [Measured wins](#measured-wins) below.
How we measure: [docs/BENCHMARKING.md](docs/BENCHMARKING.md) · community rows and device reports:
[benchmarks page](https://yousofalali.github.io/guarana/benchmarks.html).

## Release history

- **[v20.6.0](https://github.com/Yousofalali/guarana/releases/tag/v20.6.0)** (2026-11-18, current) — Android APK
  preview builds; the ARM64 tester program ([docs/ARM64.md](docs/ARM64.md)); boot benchmark suites; the community
  evidence registry; Guarana's own app identity (`io.github.karimalsalah.guarana`) and console news; launcher
  stable install path; microphone-open fix; dependency security updates (zlib 1.4, lz4 1.11.1); upstream Lichii
  syncs (226 + 50 commits). [Full notes](https://github.com/Yousofalali/guarana/releases/tag/v20.6.0)
- **v20.7.0** (imminent) — [PR #304](https://github.com/Yousofalali/guarana/pull/304): upstream sync to
  `6708d2476c` (31 commits) with the **OoT FPS Unlock carry fixes** (cloth below 60 fps, Epona's fence jump,
  fractional day/night seconds, Deku web steps), texture-cache recovery, Vulkan sampler fallback, and more.
- Earlier: [v20.4.0](https://github.com/Yousofalali/guarana/releases/tag/v20.4.0) (pacing defaults, upstream
  #1803/#1779/#1845), v20.3.0 (shader fix, FLUID 120 Hz), v20.1–20.2 (frame generation, warm-up) —
  the full record is in [CHANGELOG.md](CHANGELOG.md).

## Docs

| Document | What it is |
|---|---|
| [docs/README.md](docs/README.md) | Every document, one line each |
| [docs/FAQ.md](docs/FAQ.md) | Short answers: legality, frame generation, hitches, settings, updates |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Start-up errors, hitches, pacing problems and crashes |
| [docs/switches.md](docs/switches.md) | Every `EDEN_NX2_*` switch: values, status, measured effect, code |
| [docs/lifecycle.md](docs/lifecycle.md), [docs/design/settings-hygiene.md](docs/design/settings-hygiene.md) | What Guarana stores and when it is flushed, loaded and preloaded; the proposed settings hygiene ([#125](https://github.com/Yousofalali/guarana/issues/125)) |
| [docs/frame-generation.md](docs/frame-generation.md) | How frames are predicted and paced, the known limits, and how to test them |
| [docs/TESTING.md](docs/TESTING.md), [docs/DEVICES.md](docs/DEVICES.md) | The 10-minute device test; requirements and every device's status |
| [AGENTS.md](AGENTS.md) | The rulebook for agents and people: rules, repository map, build, verification |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute, in order |
| [ROADMAP.md](ROADMAP.md) | Open work, each item with a problem, a plan and a definition of done |
| [docs/agents/README.md](docs/agents/README.md), [HANDOVER.md](HANDOVER.md) | For agents: claiming work and avoiding collisions |
| [CHANGELOG.md](CHANGELOG.md), [CREDITS.md](CREDITS.md) | What shipped in each version; whose work Guarana builds on |

## FAQ

- **Is this legal?** Guarana contains no keys, firmware, games or system files; you use your own dumps. [LEGAL.md](LEGAL.md), [FAQ](docs/FAQ.md#is-this-legal).
- **Does frame generation make the game faster?** It makes motion smoother; the game still runs and reads input at its own rate. [More](docs/FAQ.md#does-frame-generation-make-the-game-faster).
- **Does it add input lag?** Extrapolation, the 60 Hz set's, never holds a real frame back; the locked 120 Hz and 144 Hz sets interpolate, which does. A measured latency figure is not published yet. [More](docs/FAQ.md#does-frame-generation-add-input-lag).
- **Why 20 real frames a second?** By design. Ocarina of Time's logic runs at 20 Hz, so one real frame per game tick gives predicted frames the right speed, and the presenter fills the slots between them. [How the frame pacing works](#how-the-frame-pacing-works).
- **Why does it hitch the first time I enter an area?** The driver is compiling shaders, 0.4-1 s per pipeline on Intel; later visits use the cache. [More](docs/FAQ.md#why-does-it-hitch-the-first-time-i-enter-an-area).
- **Will it run on my device?** Try it, then send a [device report](https://github.com/Yousofalali/guarana/issues/new?template=device-report.yml): your numbers put your device on the leaderboard. [Devices](#devices).
- **Do I have to use AI to contribute?** No. The rules are the same for people and agents. [CONTRIBUTING.md](CONTRIBUTING.md).

All questions: [docs/FAQ.md](docs/FAQ.md). Every document: [the docs index](docs/README.md). Chat: [discord.gg/urz7vMdRM](https://discord.gg/urz7vMdRM).

## Legal

> [!IMPORTANT]
> - **No keys, firmware, games or system files** are included, and none are accepted in issues, pull requests, discussions or the Discord.
> - **No piracy.** Requests for or links to copyrighted files are closed without discussion.
> - **Optional LSFG frame generation** only loads a `Lossless.dll` that you supply from your own Lossless Scaling purchase. Guarana distributes none of it.
> - **Independent project.** Not affiliated with, endorsed by or sponsored by Nintendo, or by the Lichii project. "Nintendo" and "Nintendo Switch" are trademarks of Nintendo, used only to say what this software is compatible with. Games are named in plain text to identify test cases; this README uses no game screenshots or Nintendo artwork.
>
> Full text: [LEGAL.md](LEGAL.md).

## Credits and license

Guarana stands on [Lichii](https://github.com/zortos293/Lichii), [Eglantine](https://github.com/Eglantine-Community/Eglantine),
[Eden](https://git.eden-emu.dev/eden-emu/eden) and yuzu. The Intel Arc fixes in v20 are ported from
[Fritchii-Intel-Fixes](https://github.com/LuckyLuckLucky/Fritchii-Intel-Fixes). v20.3 carries upstream pull requests
[#1602](https://github.com/zortos293/Lichii/pull/1602), [#995](https://github.com/zortos293/Lichii/pull/995),
[#1584](https://github.com/zortos293/Lichii/pull/1584) and [#1483](https://github.com/zortos293/Lichii/pull/1483), which
upstream had not merged when we took them. Everyone who contributed upstream, the authors of every pull request we carry
included: [CREDITS.md](CREDITS.md). Everyone who contributed here: [CONTRIBUTORS.md](CONTRIBUTORS.md). Free software under
the **GNU General Public License v3.0 or later** ([LICENSE.txt](LICENSE.txt)).

Lichii inherits the work of the Eglantine, Eden, yuzu and Sudachi projects and their contributors, including Eglantine's original developer Camille LaVey. Upstream attribution and third-party license obligations continue to apply.

See [LICENSE.txt](LICENSE.txt) and the source files for applicable license terms.
