# Simulation performance research — November 2026

**Research-only inventory.** These sources are not recommended replacements or proven improvements for Apex. None has been compared here against this project's current implementation, the same game build and equivalent workload. Never stack overlapping simulation patches blindly, drop user-visible behavior, or infer zero hitching from a creator claim.

## Existing work to investigate

- [TS4 Unofficial Fixes](https://github.com/ExtReMLapin/ts4-unofficial-fixes) contains source and describes per-fix fingerprint checks which decline to patch changed game functions. One documented case concerns situation Sim data pruning. Its README says tested on game 1.128.90, not the newer game build used by this project; current compatibility is unverified. The repository states MIT, while the author says replacement functions contain EA code, so assess rights and provenance separately. Useful as an exact-function, failure-reporting research reference, not a proven Apex optimization.
- [Smart Simulation](https://github.com/invinciblebug/SmartSimulation) describes stall and timeline recovery, routing diagnostics and logging. The creator says it is proprietary and source is not public. Its README lists tested game 1.126.73.1030; claims of no overhead and broad compatibility are not independently established. Treat as a black-box comparison candidate only, subject to current compatibility and license.
- [Simulation Lag Fix Definitive Edition](https://www.curseforge.com/sims4/mods/simulation-lag-fix) describes modifying game timing to mitigate simulation lag. Its creator now marks it retired and lists the project All Rights Reserved. Do not describe a retired release as verified current or copy it based on availability.
- [Simulation Flow Unleashed](https://www.curseforge.com/sims4/mods/simulation-flow-unleashed-a-reworked-simulation/license) describes an alternative simulation approach and lists CC BY 4.0 on the linked page; check all inherited material and exact file terms before reuse. The listing's shown game versions do not establish compatibility with the current installation. No Apex comparison has been performed.
- [Simulation Overhaul](https://www.curseforge.com/sims4/mods/simulation-overhaul) describes adaptive simulation budgets and lists conflicts with other approaches. Its listed build targets an earlier game version. The creator's effectiveness and replacement claims need independent current-game validation; its own conflict guidance makes stacking a meaningful test concern.
- [Sims4ScriptCore](https://github.com/AlinaNikitina1703/Sims4ScriptCore) exposes Python and tuning sources and describes simulation and gameplay tools. Verify its actual license, upstream provenance, dependencies and current patch support before extracting ideas or code.

## Evaluation contract

Use matched game version, household, save copy, mods and scenario. Establish repeatable base-game and current-Apex baselines, retain complete raw frametime and timing evidence, and compare each change one at a time. Measure startup, CAS interaction and scroll, Live-mode frame-time tails and stalls, memory and correctness. Confirm autonomy, animations, interactions, clocks, all occult forms and save/reload behavior remain intact. Preserve failures and roll back changes that do not pass; an isolated microbenchmark or a clock-speed change is not proof of smoother gameplay.

Checked 2026-11-04. Creator descriptions and source review are not proof of compatibility, current runtime behavior, or an improvement in this project.


## Targeted profiling and guarded fixes: Loose Ends

[Loose Ends](https://github.com/BigBadBleuCheese/LooseEnds) is MIT-licensed source describing pie-menu lookup and scoring, autonomy participant/tag checks, and event-listener lifecycle fixes. Its author also documents menu and autonomy profilers, picker timing, and a tick-triggered lag watcher. The watcher profiles the period after a slow tick, not the tick that has already elapsed; correlate it with independent frametime captures rather than treating it as the cause by itself.

The repository describes per-function code fingerprints, per-fix all-or-nothing installation with rollback, selective wrapper stacking, and a separate in-game testkit. Its unit tests use the local game’s Python 3.7 bytecode with stubs; they are not a substitute for actual runtime tests. Its claimed fixes, guards and performance have not been verified on this user’s game build or compared to Apex.

Evaluation cases: inventory exact functions already patched by Apex and other mods; compare function fingerprints on the current build; test the base game, current Apex and one isolated candidate at a time in the same busy household and menu/autonomy scenarios. Retain profiler overhead, full frametime captures, disabled/conflict reasons, correctness and save/reload results. Test changed fingerprints, wrapper order, partial installation failure and rollback. Review EA-derived material and attribution separately before reuse. Do not install or stack overlapping fixes without the comparison.

### Specific cache invariant to test

In [tag_checks.py](https://github.com/BigBadBleuCheese/LooseEnds/blob/master/src/codebleu_loose_ends/fixes/tag_checks.py), the build/buy-tag cache refreshes when the array identity or length changes; the source assumes EA replaces arrays rather than editing them in place. The [upstream test](https://github.com/BigBadBleuCheese/LooseEnds/blob/master/tests/test_tag_checks.py) covers replacement and append, not a same-length element change. A same-object, same-length mutation would leave the cached set stale by inspection; whether such mutation occurs in the current game or installed mods is unknown. Include that adversarial case, cache bounds and memory, alongside current-build vanilla equivalence and full-game profiling before considering reuse.

## Capture integrity: dropped display frames versus lost trace data

[PresentMon's trace-consumer interface](https://github.com/GameTechDev/PresentMon/blob/main/PresentData/PresentMonTraceConsumer.hpp) says its event buffer can overflow if not drained fast enough and exposes an overflow counter. Events are ordered by present-start time within a swapchain, but separate swapchains may interleave out of order. The [current CLI source](https://github.com/GameTechDev/PresentMon/blob/main/PresentMon/CommandLine.cpp) contains a circular-buffer option and an ETW-status flag; verify the installed binary's actual options before use.

For each real capture, retain the binary version/hash, command, process lifetime, swapchain identity, trace start/end, row counts and loss/overflow status. Distinguish frames dropped before display from telemetry lost by the collector. Mark incomplete traces rather than treating missing events as zero hitching. Match scenario and capture settings across baseline/candidate, record capture overhead and retain raw logs. [Microsoft's WPR/WPA reference](https://learn.microsoft.com/en-us/windows/apps/develop/performance/winui-perf) documents ETW recording and analysis; CPU samples are sampled activity, not proof of causation. No tool or buffer setting here has been demonstrated to fix this user's capture loss.

