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


## Concrete stall and loading test leads

**4 November 2026, additive research pass.** The existing inventory and Apex runtime evidence above remain unchanged. These leads distinguish queue thrashing, recurring background work, loading-lifecycle defects and scheduling starvation. None establishes faster loading, higher FPS or a completed Apex fix. No mod was installed and no running game task was changed.

### Queue Guard: repeated autonomous pushes, not every idle Sim

The [author's description](https://www.curseforge.com/sims4/mods/queue-guard) identifies a specific trigger: five pushes of the same autonomous interaction within ten game minutes. It describes clearing duplicate queued copies, blocking that interaction for fifteen game minutes, then escalating repeated blocks up to four game hours. [File 9356147](https://www.curseforge.com/sims4/mods/queue-guard/files/9356147) was published October 28, lists game 1.129.39 among supported versions, and mentions backend changes/log rotation. This is current author metadata, not independent compatibility evidence.

**Proposed test:** capture Sim, target, interaction, push source and timestamps before any correction. Exercise four versus five pushes, distinct targets/interactions, player-directed commands, cooldown expiry, repeated failure and target repair. Verify unrelated queued work and normal autonomy survive. Suppressing an interaction changes behavior; fewer queued actions alone is not a performance win. The author's broad script-mod compatibility statement is not proof of non-conflict. The listing is **All Rights Reserved**: use as a behavioral comparator, not a code donor.

### Social Bunny: unnecessary recurring work across travel

[TURBODRIVER's original November 2024 post](https://www.patreon.com/wickedwoohoo/posts/fixsocialbunnysi-116065084) attributes one slowdown to Social Bunny registering spawned Sims who do not use it, adding recurring posting work. The described fix prevents inappropriate registration and removes existing non-user registrations; it applies to High School Years. No current-build test or source-reuse license was established here.

**Proposed test:** in an authorized disposable profile, compare Social Bunny users/non-users across repeated travel and save/reload. Measure registration growth and callback count/duration, then verify legitimate posts and relationships remain intact. Do not disable the feature or erase all registrations merely to reduce work. This is a targeted cause to investigate, not evidence that this user's save has the defect.

### SFU v2.3: startup guards and honest comparison units

The [October 9 release, file 9105917](https://www.curseforge.com/sims4/mods/simulation-flow-unleashed-a-reworked-simulation/files/9105917) documents separate main/update-threshold/autonomy budgets, guarded activation after loading, and reset of wait/pressure state on travel or shutdown. Its highest listed game version is 1.128.90. The [author's current explanation](https://www.curseforge.com/sims4/mods/simulation-flow-unleashed-a-reworked-simulation) says the two timelines execute sequentially, not on separate CPU threads, and the budgets are cooperative rather than forced interruption limits.

**Proposed loading tests:** delayed, repeated and stale loading-complete events; Lot 51 absent, usable, import-failed and registration-failed; travel during startup; paused/non-advancing clocks; teardown with pending autonomy. Require exactly one current-zone activation, explicit disabled/waiting reasons and no old-zone work. These test lifecycle correctness, not loading duration.

The [measurement guide](https://www.patreon.com/Averything821/posts/sfu-v2-3-guide-171706543) distinguishes scheduling thresholds from processing budgets. Disabling its autonomy timeline requires a full restart and leaves the optional tuning package/other mods active, so that control is **not vanilla**. The release report's main-delay values are game ticks, not milliseconds; autonomy execution rate is not interaction success. Its statistics exclude loading/startup/paused updates, so they cannot prove those excluded periods are hitch-free. Use separate wall-clock action latency and complete frame traces.

The [CC BY 4.0 license](https://www.curseforge.com/sims4/mods/simulation-flow-unleashed-a-reworked-simulation/license) requires attribution/change notices; audit inherited code and the exact distributed components before reuse. The author prohibits stacking it with another Simulation Lag Fix. No binary/source equivalence or Apex coexistence test was performed here.

### TS4 Unofficial Fixes: three source-backed loading and queue cases

Pin [57a570c86db2c3eaff3380745b14624f681c65cb](https://github.com/ExtReMLapin/ts4-unofficial-fixes/commit/57a570c86db2c3eaff3380745b14624f681c65cb), dated October 4. The inspected public history has one initial commit and no automated test suite; recency alone does not establish continued maintenance. The original EA defect descriptions remain author reports; the replacement control flow below was inspected directly.

| Entry point | Reproducible proposed check | Failure boundary to retain |
|---|---|---|
| [WeeklySchedule._alarm_callback, scheduler_random_window.py lines 25–52](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/src/scheduler_random_window.py#L25-L52) | A random window ending one tick before now should clamp the random upper bound to zero and schedule the next alarm once. Compare exactly one week with one week plus 120 ticks; the source's wrap condition is strictly greater-than. | Inject failure from alarm creation or the nonrandom start callback. There is no finally block, so the next-alarm call is skipped on those exceptions. This fixes a particular negative-bound path, not every stopped schedule. |
| [SuggestedAspirationsManager.load, childhood_inspiration_refresh.py lines 18–27](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/src/childhood_inspiration_refresh.py#L18-L27) | After loading a nonempty hidden queue with no refresh handle, create one alarm. Empty queue and existing-handle controls create none. Repeat load with a stub that records the new handle and preserve the original return value. | Repeated load must not create duplicate alarms. An exception from the original loader is not recovered by this wrapper. This is post-load continuity, not a load-speed optimization. |
| [NarrativeService.update, narrative_loot_queue.py lines 20–40](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/src/narrative_loot_queue.py#L20-L40) | Seed two identifiable pending records; verify completion removes the front record and retains the next, with balanced save unlock/relock transitions and no lost or duplicate loot. | Inject a failing loot action. The Sim is popped before application, and no exception/finally handler restores that work or completes the unlock path in that invocation. Inspect the subsequent update before claiming permanent lock or permanent loss. |

### Fingerprint acceptance is not complete compatibility proof

The same project's [_fingerprint, lines 31–37](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/src/_common.py#L31-L37) hashes bytecode, referenced names and variable names, **not constants, defaults, closure contents or dependencies**. A constant-only behavioral change can pass this check. This is omitted coverage, not a demonstrated cryptographic collision.

**Executed synthetic check:** two self-authored functions returning 1 and 2 have different constant pools but identical values for the three hashed fields under host CPython 3.12.14. Both produce fingerprint `f461710ae8ba0dcb` using that algorithm. This is not Python 3.7 or game validation; no upstream mod or game ran.

The [replacement/status code](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/src/_common.py#L53-L106) checks at installation, so a later wrapper/replacement can invalidate ownership without updating the stored active status. Test changed constants, wrapper load order and post-install replacement, with the test-only mismatch bypass absent/false. Require current function ownership and real callback behavior in addition to a status string.

Retain the existing [MIT/EA-derived-code caveat](https://github.com/ExtReMLapin/ts4-unofficial-fixes/blob/57a570c86db2c3eaff3380745b14624f681c65cb/README.md#L35-L38). Neither license text nor a fingerprint match proves current-game compatibility, rights to all underlying material, or an improvement over Apex.

### Diagnose before recovery

[TURBODRIVER's diagnostic guide](https://turbodriver.io/simulation) describes a 100-update tick-time average and recommends collecting its diagnostics at normal game speed. Use that alongside active work, errors and action wait reasons; do not equate it with displayed FPS or treat its thresholds as Apex acceptance limits. Capture useful state before reset/cancellation. No public source-reuse license or current-patch qualification was established for the linked diagnostic download, so it remains a reference rather than an automatically approved dependency.

For every later experiment, retain exact artifact/version, workload, preconditions, state transitions, exceptions and excluded intervals. Successful recovery must preserve intended actions, ownership and save behavior, not merely make the queue shorter or the clock appear faster.

## When background cleanup cannot be confirmed

Use the [background-work benchmarking procedure](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/Background-Work-Benchmarking-Research-2026%E2%80%9011) to keep already-authorized functional testing moving while withholding clean performance-comparison claims. Retain unknown background state, original operation receipts and capture-loss evidence. Do not infer cleanup from parent exit or a stopped CSV, and do not launch a second collector or recover denied process metadata through another route. This is measurement guidance, not evidence of a new benchmark or completed fix.
