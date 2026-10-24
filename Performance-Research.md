# Performance Research

## What to do first

1. **Protect correctness and establish the exact candidate.** Reconcile this public snapshot with the active developer's current source and installed bytes before applying a recommendation. Keep existing failures and pending qualification gates open.
2. **Measure the largest delays first: RA-P01 and RA-P02.** Published V312 member presentation is 631–749 ms and initial uncontended Live switching is 1.47–2.04 s. The current pair-panel update is already 1–2 ms. Trace the pre-first-frame path and complete durability path, not only the cheap widgets.
3. **Remove repeat pure work: RA-P03 and RA-P11.** Operation-local expected-fingerprint reuse is lower risk than a new transaction architecture. Tray paging currently rebuilds the library; connect that concrete gap to the already-approved shared-index work.
4. **Remove unrelated waiting: RA-P05, with RA-P06 for measurement validity.** Separate optional F11 previews from interactive dispatch; mark capture frames and avoid synchronous capture I/O in clean timing runs.
5. **Profile before suppression or wider parallelism: RA-P04, RA-P08, RA-P09 and RA-P12.** Preserve external edits, owner authority, exact source proof and visual completion. Then address per-frame F11 parsing and browser-only polling with RA-P07/RA-P10.

No fixed percentage gain, FPS increase or zero-hitch guarantee is supported. The aim is less repeated work, shorter longest stalls and faster usable UI with identical content and preservation behavior.

## Evidence cutoff and noninterference

Revision **2026-10-24.r1**. Research cutoff: **24 October 2026, 18:05 UTC**. Public source was pinned at 17:36 UTC to development branch `apex/recover-and-harden`, commit [9093284d993297f1f7382c4cbc9cc2da4230d51f](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/commit/9093284d993297f1f7382c4cbc9cc2da4230d51f). All Apex source links in this document refer to that snapshot, not the separate local-source checkpoint below. The sparse default `main` branch is an older recovery/documentation checkpoint, not the complete implementation audited here.

**Do not interrupt or modify the active developer's work, running game, installed mods, saves or protected original profile.** Use the developer's existing approved disposable-test workflow only when its current run is complete and they choose to apply these tasks. This handoff contains research and implementation options, not permission to install, inject, change security, start profiling or run concurrent tests. No measured improvement is claimed.

**Local/runtime reconciliation remains incomplete.** A supported scoped read-only approval succeeded at **18:00:45 UTC** (exit 0): profile metadata reports **1.128.90.1030**, Config.log reports **Release DX11 64-bit**, and Mods/Apex metadata is readable. This resolves the earlier profile-access blocker. Installed artifact hashes, actual loaded-module/image identity, Git worktree/uncommitted state and runtime qualification remain unverified; a narrow installed-artifact read is underway. Profile metadata is not proof of the currently loaded image or mod bytes. Respect remaining access restrictions, do not infer deployment from source freshness, and do not treat the older public V315 qualification state as the latest local V318 result.

Evidence classes: **S** = pinned source; **R** = repository-reported runtime/benchmark result, not rerun here; **I** = engineering inference or candidate; **U** = unproved/pending. Preliminary local source observations are not runtime proof. The current priority reflects impact and risk, not a promised speedup. “Instant” means prompt honest feedback plus measured completion; pending feedback is not completed mutation.

## Local source checkpoint V318

**Source-only evidence, not deployment or runtime qualification.** Read-only capture at **17:38:29 UTC** selected **303 files / 6,176,346 bytes** with stable per-file reads. This was **not an atomic repository snapshot**. Ten key files remained unchanged on recheck at **17:51:49 UTC**. The candidate manifest identifies `2026-10-24-rust-cas-workers-v318`, 108 modules, bundle SHA-256 `c9a6c793837b5741f94720e7a563439c1ddd7b51140527cc508f7ef1b750f0e6`. Its deployed/runtime/F11-loader qualification flags are all false; they do not establish what is currently loaded.

Already present in this local source:
- `Metadata/src/appearance_worker.rs` uses **two threads / four in-flight jobs** for **copied equipped-stamp bytes only**. File SHA-256: `56eba076230381b73f9feb707464c4f78c9c511c6e8a6b26f04ce41d88f90807`.
- Native capture/serialization stays on the owner thread; result polling checks exact scope, channel, Sim, owner and generation. This does **not** offload model capture, Sync, native mutation or Live durability, and it does **not** replace complete comparators. `NativeOverlay/Source/ApexNativeCasEngineWin.h` SHA-256: `6ed21083d12cf68d291b699454ac3460188a984349e49f4f5ccfa66025f975a7`.
- `catalog_columns_methods.as` already has one geometry owner, queued preferences, one final layout per frame and a **700 ms persistence delay**. Its dirty-bit/visible recycled-cell work is not a whole-library scan. File SHA-256: `f154cb04f250518a110479a068fbca80fb612517bb7592763e621a8daeb16c9e`.

**Effect on TODOs:** do not propose another generic worker pool or rebuild the existing column batching. RA-P03 is operation-local expected-evidence reuse, not replacement of V318's stamp worker. RA-P04 still requires native capture/Sync tracing; RA-P08 should measure remaining resolution/publication cost while preserving the local geometry design. RA-P02's Live durability path is not offloaded by this stamp worker. Every remaining candidate must first be compared with the complete current local source. No local timing gain or deployed-build identity is established by this checkpoint.

## Stable TODO ledger

| ID | Priority | Status at this revision | Next action |
|---|---|---|---|
| RA-P01 | P0 | Open: critical-path tracing | Trace member switching before the first usable frame |
| RA-P02 | P0 | Open: measure, then design | Bound Live transactions without weakening durability |
| RA-P03 | P1 | Open: scoped cache candidate | Memoize immutable expected fingerprints |
| RA-P04 | P1 | Open: callback trace required | Measure native Sync and canonical-write amplification |
| RA-P05 | P1 | Open: scheduler candidate | Separate F11 interactive and slow preview work |
| RA-P06 | P1 validity / P2 optimization | Open: capture-path qualification | Keep screenshot readback and encoding out of clean timings |
| RA-P07 | P2 | Open: profile, then cache | Publish immutable F11 view data once per response |
| RA-P08 | P1/P2 after cold trace | Open: publication profiling | Bound native catalog resolution and publication |
| RA-P09 | P2 | Open: lifecycle trace required | Measure complete-transition visual refresh amplification |
| RA-P10 | P2 | Open: browser-only candidate | Coalesce fallback polling and reject stale responses |
| RA-P11 | P1 | Open: approved index workstream | Stop rebuilding Tray for each page and filter |
| RA-P12 | P1/P2 after asset trace | Open: approved index workstream | Reuse exact verified resource batches safely |

## Architecture and existing work to preserve

The gameplay backend targets Python 3.7 compatibility; Python 3.13 host CI is not the game interpreter. Native CAS is ActionScript/GFx plus C++ owner callbacks, not browser DOM. F11 is Win32/DX11 with ImGui 1.92.8; metadata uses an offline Rust/SQLite worker; preview assembly is a separate .NET 8 Windows helper. Locks/GIL do not grant engine-thread authority. See [build composition](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/CMakeLists.txt#L1-L56), [compiler/host distinction](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/.github/workflows/validate.yml#L14-L41), [preview architecture](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/PreviewWorker/README.md).

Already implemented in the public snapshot: next-frame local form gestures, typed owner/generation checks, notified CAS pipe, worker search, progressive equipped cards, retained geometry/pair caching, immutable native comparison baseline, history externalization, exact-byte acknowledgement, batched package reads, Windows pinned metadata caching, and releasing the render mutex before real Present. Do not restart these as absent features. Current local V318 may contain further changes not reconciled here.

Exactly one shared Human, independent true occult/named owners and household members, unknown/opaque fields, copy/link semantics and fresh native edits must survive. UI/thumbnail caches never become authoritative form state. Originals and issued intent must be durable before the single native action; uncertain outcomes block replay. Native owner callbacks, Python game callbacks and DX11 render ownership are distinct. [Controlling requirements](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/docs/CAS_SHARED_HUMAN_REQUIREMENTS.md), [player-first rule](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/.cursor/rules/apex-player-first-hybrids.mdc).

The [Research Proposals](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/Research-Proposals) already approve one shared persistent index with incremental dependency invalidation, coalescing, atomic/fresh snapshots, bounded reconciliation and zero warm full-content rescans. [Integration Research](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/Integration%E2%80%90Research) already covers index prototypes, thumbnail deduplication, settings snapshots, lazy diagnostics, coarse native boundaries, watcher/optional-USN reconciliation and WAL budgets. Those are prior approved work/research; host prototype counts are not Sims FPS/loading results. Dynamic CAS requirements already include one UI owner, lossless IDs, migration preserving unknown settings, stale-generation discard and exact swatches. RA-P11/P12 identify remaining concrete call sites, not competing proposals.

## Implementation and qualification tasks

### RA-P01 Trace member switching before the first usable frame

**Priority:** P0 · **Status:** Open: critical-path tracing

**Evidence and target.** Repository-reported V312 member presentation is 631–749 ms; the pair panel is already 1–2 ms. CASSetSimInfo starts the existing observer, not the physical click. Trace input → EA selection → outgoing Sync → canonical writes → model binding → notification → first frame → useful UI, with correlation IDs and nested-call/byte counts.

**Implement and qualify.** Use a bounded in-memory trace with no mutating getter/refresh merely to observe. Compare trace on/off. Test cold/return member, rapid A→B→A, stale events, sliders/modals and unload. Do not reintroduce V309's withdrawn whole-handler rewrite or optimize obsolete pair costs. Roll back the observer independently.

Sources: [presentation observer](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/semantic_methods.as#L50-L154), [native binding](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/ApexNativeCasEngineWin.h#L1204-L1262), [reported timings](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Reports/FORM_SWITCH_RESPONSIVENESS_V311_V312.json).

### RA-P02 Bound Live transactions without weakening durability

**Priority:** P0 · **Status:** Open: measure, then design

**Evidence and target.** A synchronous Live switch captures all owners, makes repeated full-payload copies/hashes, externalizes history, commits captured originals, commits issued intent, invokes native once, verifies all owners and commits completion. Each atomic save serializes and durably writes/readbacks the whole bank. A 1 ms queue budget between commands cannot preempt this operation.

**Implement and qualify.** Measure each phase/bytes and longest owner-thread slice first; preserve current V313/V314 fixes and reconcile newer local work. Explore immutable off-thread preparation and explicit resumable plan/commit only with revalidation on every owner-thread resume. Native mutation must wait for checked durable originals and intent; final success waits for durable evidence. Fault-inject crash/lost ACK/disk full/revision conflicts at every boundary. No worker game access or blind replay. Gate architecture/storage migration separately with recoverable rollback.

Sources: [switch](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/form_bank.py#L663-L866), [atomic writer](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/cas_bank_transaction.py#L174-L310), [queue budget](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/command_queue.py#L93-L130).

### RA-P03 Memoize immutable expected fingerprints

**Priority:** P1 · **Status:** Open: scoped cache candidate

**Evidence and target.** Expected appearance fingerprints repeatedly validate/decode, normalize, serialize and hash the same captured payload within guard/reconciliation loops; final diagnostics also have adjacent evidence reads.

**Implement and qualify.** Build one invocation-local immutable expected-evidence table per owner and pass it through helpers. Reuse observed results only with no intervening mutation/callback; retain the final all-owner sweep after the last setter/resend. Compare old/new normalization on unknown protobuf fields, outfit/genetic order, signed zero, custom colors, pelt, tattoos and voice. Never cache mutable dictionaries by pointer or retain stale evidence across operations. Feature-gate the cache and retain the original oracle.

Sources: [fingerprint](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/form_appearance.py#L69-L117), [guard loops](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/hybrid_persistence.py#L646-L712), [final checks](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/form_bank.py#L798-L849).

### RA-P04 Measure native Sync and canonical-write amplification

**Priority:** P1 · **Status:** Open: callback trace required

**Evidence and target.** Sync clones/compares current data and writes canonical owners; BindSelected and SelectView can Sync and write canonical owners again. Source shows repeat call sites, not their per-gesture runtime count. StoreCanonical explicitly warns that EA/other-mod cache mutations may not advance the graph generation.

**Implement and qualify.** Trace reason/nesting and bytes per Sync/bind/write. Coalesce only demonstrated duplicate work inside one uninterrupted native-owned scope. Finish preview cleanup before capture; do not persist transient hidden clothing. Same-owner refresh can contain a real edit. Test actual edits, linked/unlinked Copy, Undo, member/form switch, preview and cold acceptance with complete byte oracles. Unknown writers require the full path; keep full Sync/StoreCanonical fallback.

Sources: [Sync and existing baseline cache](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/ApexNativeCasEngineWin.h#L577-L710), [binding and selection](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/ApexNativeCasEngineWin.h#L1204-L1326).

### RA-P05 Separate F11 interactive and slow preview work

**Priority:** P1 · **Status:** Open: scheduler candidate

**Evidence and target.** One F11 FIFO worker synchronously services preview/resource/clipboard and interactive work. Preview/thumbnail assembly loops allow 90-second deadlines; idle sleeps are 120 ms visible/250 ms hidden. These are F11 opportunities, not explanations for direct native CAS member latency.

**Implement and qualify.** Wake on queue insertion/visibility/shutdown and retain only real maintenance deadlines. Isolate bounded read-only preview preparation from ordered mutation/reconciliation. Supersede only unstarted/pure work; retain submitted mutation request IDs and unknown outcomes. Measure queue age/service time and test timeout, hidden/teardown, stale target, overload and lost replies. The separate CAS pipe already signals a condition variable; do not add another polling worker. Keep scheduler rollback independent, without replay.

Sources: [FIFO worker](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/TD1ApexD3D11Proxy.cpp#L1175-L1397), [preview waits](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/TD1ApexD3D11Proxy.cpp#L678-L724), [existing CAS mailbox](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/ApexCasNativePipeWin.h#L35-L144).

### RA-P06 Keep screenshot readback and encoding out of clean timings

**Priority:** P1 validity / P2 optimization · **Status:** Open: capture-path qualification

**Evidence and target.** Explicit screenshot capture allocates a staging texture, copies and immediately Maps GPU data, converts pixels and flushes BMP output inside RenderOverlayFrame/render lock. The real Present is already outside that lock: the older accelerator document is stale on that point.

**Implement and qualify.** Mark/exclude intentional capture frames from clean latency distributions, reporting them separately. Move encoding/disk work onto bounded immutable pixel buffers; investigate reusable deferred readback slots on the render owner. Keep immediate-context/Present ownership unchanged. Test exact request/frame identity, resize/reset, MSAA/color formats, cancellation and memory bounds. Unsupported cases fall back to explicitly marked synchronous capture, never mislabeled evidence.

Sources: [capture implementation](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/TD1ApexD3D11Proxy.cpp#L1549-L1639), [render and real Present boundary](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/TD1ApexD3D11Proxy.cpp#L4118-L4197).

### RA-P07 Publish immutable F11 view data once per response

**Priority:** P2 · **Status:** Open: profile, then cache

**Evidence and target.** Visible DrawOverlay copies status/reply/log data and parses unchanged reply/status JSON every frame.

**Implement and qualify.** Measure allocations/parse counts/lock wait; publish an immutable parsed view model only on response/version changes, with exact selection generation/request identity. Swap a pointer under a short lock and format changed fields only. Clip large suitable lists without dropping content. Keep ImGui/font calls on the render owner: even text measurement is not safely worker-owned under dynamic fonts. Test replies during target/tab changes and unresolved/failure messages. Retain current snapshot fallback; no game-state authority belongs in the view cache.

Sources: [per-frame copy and parse](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/Source/TD1ApexD3D11Proxy.cpp#L3914-L3985), [ImGui 1.92.8 font warning](https://github.com/ocornut/imgui/blob/v1.92.8/imgui.cpp#L523-L536).

### RA-P08 Bound native catalog resolution and publication

**Priority:** P1/P2 after cold trace · **Status:** Open: publication profiling

**Evidence and target.** Native search already resolves up to eight rows in a nominal 2 ms inter-call slice; individual native calls remain nonpreemptible. Changed feeds still filter/sort/compare and replace all items. Equipped publication is already progressive and geometry retained.

**Implement and qualify.** Separate cold/warm native resolution, feed replacement, card bind, layout and first useful result timings. Attempt stable-identity incremental updates only if the real EA API supports them; otherwise budget publication without mismatched selection indices. Preserve lossless resource IDs, swatches, layered identities and native geometry. Test 2/6/12 columns, narrow views, large CC, new queries, snapshot/member/form changes and category return. Keep untouched-native-feed fallback; never hide entries to improve timings.

Sources: [search publication](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/catalog_search_methods.as#L265-L387), [equipped progressive updates](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/equipped_category_methods.as#L111-L183), [retained geometry](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/catalog_cards_methods.as#L94-L174).

### RA-P09 Measure complete-transition visual refresh amplification

**Priority:** P2 · **Status:** Open: lifecycle trace required

**Evidence and target.** The permanent guard resends visuals; the outer public switch finalizer also evaluates modifiers and resends appearance, and native transformation completion may finalize again. Later callbacks can be necessary for trait/wing lifecycle correctness.

**Implement and qualify.** Count refreshes and safely observable distributor work by transition and dirty reason. Coalesce only duplicate work in the same proven lifecycle boundary, not later completion. Test Fairy wing/carry objects, Vampire dark form, Werewolf animation, modifiers, tan and current outfit after simulation, with both pixels and full fields. Revert to original refresh points on mismatch; byte-equal state alone does not prove correct visuals.

Sources: [guard resend](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/hybrid_persistence.py#L394-L449), [completion/finalization](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/live_form_presentation.py#L28-L107), [public wrapper](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/live_form_presentation.py#L126-L163).

### RA-P10 Coalesce fallback polling and reject stale responses

**Priority:** P2 · **Status:** Open: browser-only candidate

**Evidence and target.** The browser fallback polls logs every 2.5 seconds without visibility/single-flight protection, adds command-related log reads, schedules status 450 ms later and replaces log DOM.

**Implement and qualify.** Coalesce read-only requests, suspend routine hidden-page polling, append new log IDs while retaining scroll, and reject replies for stale targets/generations. Preserve mutation request/outcome identity even if HTTP is aborted. Test two tabs, out-of-order/slow replies, hidden/reopened pages, target switches and timeout. Keep manual refresh. This is browser-only work, not an ActionScript/native CAS framework change.

Source: [embedded fallback](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/td1_occult_hybrid_apex.py#L4503-L4518).

### RA-P11 Stop rebuilding Tray for each page and filter

**Priority:** P1 · **Status:** Open: approved index workstream

**Evidence and target.** Every `/v1/tray/query` creates Gallery anew: full directory grouping, signatures, all trayitem/household parsing, sorting and canonical hashing. Paging/filtering takes this path. Grouping scans all bases for each file, O(files×bases); count-only Gallery requests also base64-encode Sim payloads. Work is in the external broker, but waits on the shared F11 FIFO.

**Implement and qualify.** Integrate with the existing approved shared index: immutable snapshots, changed-group/dependency parsing, atomic publication, cross-client coalescing and missed-event/overflow/offline reconciliation. Parse filename keys once and use per-group predecessor lookup; add exact count-only parsing without payload encoding. Warm pages must not reread all content. Compare incremental results/group associations against clean rebuilds under rename/delete/replace, same-time mutation, malformed/ambiguous data and concurrent readers. Retain exact selected-source validation and a safe rebuild fallback; no library caps.

Sources: [per-query reconstruction](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/live_cas_browser.py#L89-L97), [Gallery census](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/tray_browser.py#L68-L105), [grouping and count encoding](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/tray_library.py#L38-L75).

### RA-P12 Reuse exact verified resource batches safely

**Priority:** P1/P2 after asset trace · **Status:** Open: approved index workstream

**Evidence and target.** Successful single-source inspect calls resolve then prepare: four complete package-hash streams plus a full SQLite-index hash in this source path. Image batches already use read_many, and normal Windows metadata search already has a leased cached PinnedIndex. Do not re-propose per-swatch batching or claim every query rescans packages.

**Implement and qualify.** Resolve rows through the existing pinned lease and pass an operation-scoped immutable verified resource batch from selection to preparation. Cross-operation reuse needs genuine immutable content/lease/version proof, not mtime/size. Keep exact source/resource/TGI/gender/swatch identity and explicit Studio-open revalidation. Test mutation between stages, preserved metadata, replacement/redirect, duplicate providers, returned-byte equality and bounded caches. Fall back to full verification whenever proof cannot be reused. This advances the existing shared-index/thumbnail workstream, not a new architecture.

Sources: [inspect/images](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/live_cas_browser.py#L99-L162), [resolve](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/live_cas_catalog.py#L419-L440), [exact source streams](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/cas_resource_catalog.py#L98-L201), [existing batch preparation](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/tools/cas_resource_catalog.py#L489-L526).

## Measurement and acceleration rules

Use bounded monotonic phase markers and counters before broad profiling; align clocks across languages/processes. The existing game-thread-only cProfile helper is diagnostic, not a clean timing baseline. Short optional WPR/WPA captures can distinguish CPU execution, scheduling waits and I/O. PresentMon 2.6.0 (released 21 September 2026) can correlate presentation timing, but frame telemetry is not proof an appearance operation completed; use semantic markers. No automatic installation, elevation or security changes are authorized. [PresentMon release](https://github.com/GameTechDev/PresentMon/releases/tag/v2.6.0), [versioned console options](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-ConsoleApplication.md), [WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder), [existing runtime profiler](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/apex_core/runtime_profile.py).

Python 3.7 threads do not parallelize ordinary Python bytecode; async does not make CPU work parallel, and neither gives game-object authority. Worker candidates are copied plain-data parsing/hashing/encoding and I/O with owner-thread revalidation on completion. Keep engine getters/setters on verified owners. ImGui context/font work and DX11 immediate-context/Present remain on the render owner. GPU compute is an optional preview experiment only after bulk arithmetic dominates including upload, synchronization and readback; no CUDA-only dependency or deferred-context rewrite without evidence. [Python 3.7 threading](https://github.com/python/cpython/blob/v3.7.17/Doc/library/threading.rst), [asyncio](https://github.com/python/cpython/blob/v3.7.17/Doc/library/asyncio-dev.rst), [DX11 ownership](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-render-multi-thread-intro).

## Acceptance checklist

- [ ] Reconcile exact game build, installed candidate/dependency hashes, current source changes and workload. A source snapshot alone is not deployed-build proof.
- [ ] Record matched baseline/candidate runs with identical work, explicit cold/warm state and no unrelated concurrent profiling, captures or builds on the Sims machine.
- [ ] Separate input-to-feedback, queue wait, owner execution, first useful UI, actual result completion and visible presentation. Keep every small-sample value; report p50/p95/p99 only with sufficient sample counts, plus maxima.
- [ ] Count bytes, opens, fsyncs, JSON/hash/clone work, native calls, canonical writes, readbacks, refreshes, rebuilds and queue age. Measure the longest nonyielding callback, not only total time or average FPS.
- [ ] Preserve exactly one shared Human per Sim, independent occult/named owners and members, complete unknown/opaque appearance fields, exact IDs/swatches, and native gameplay/visual identity.
- [ ] Keep captured originals and issued intent durably acknowledged before the single native mutation; retain full final evidence. Test lost ACK, crash, disk full, external writer, revision mismatch and unresolved outcome with no blind replay.
- [ ] Test rapid A→B→A, stale callbacks, cancel/undo, copy/link/unlink, new edits while yielded, travel/save/load, native transformations and complete household Tray/Gallery through the existing approved workflow.
- [ ] Prove immutable-cache freshness, source-content identity and stale-result discard. Warm unchanged Tray/panels must not trigger full content rescans; a changed group/package reparses only affected dependencies, with incremental results equal to a clean rebuild.
- [ ] Keep all expected UI/content available. No library caps, fidelity/compatibility cuts, hidden failures or weaker comparators to pass timing gates.
- [ ] Compare telemetry on/off and exclude or separately label intentional screenshot/profiler frames. Keep observer overhead and competing workloads explicit.
- [ ] Stop on identity mismatch, new appearance discrepancy, uncertain native outcome or missing durability receipt. Preserve evidence; do not retry a possibly executed mutation.
- [ ] Promote only after scoped correctness and matched performance both pass. Record rollback behavior and leave unrelated failures open.

## Research status and change log

### 2026-10-24.r1

- Completed pinned public-source audit, primary-source methods review and reconciliation against existing live-wiki proposals.
- Established 12 stable RA task IDs, source spans, scope-specific priorities, implementation options and qualification/rollback requirements.
- Added concrete Tray per-query rebuild/grouping/count-only encoding evidence and repeated resource-verification pass evidence, while crediting existing batching and cached metadata search.
- Added verified local V318 source excerpt: per-file stable capture and recheck, bounded copied-stamp workers, owner-thread scope checks and existing column layout batching. Installed/deployed identity, uncommitted changes and full local-runtime reconciliation remain pending.
- Resolved the earlier profile-read blocker through the supported scoped approval: profile version 1.128.90.1030 and Release DX11 64-bit configuration metadata are readable. Installed hashes/loaded identity and runtime qualification are still unverified; configuration metadata is not deployment proof.
- No implementation, runtime benchmark, game change or production-readiness claim is made by this research revision.

For later revisions, preserve RA IDs. Update each task's status, exact source/candidate reference, new evidence class, measured sample scope, tests and rollback together in this handoff and its Performance Research companion. Mark “implemented” separately from “runtime-qualified”; a passing host fixture is not a gameplay or pixel pass. Retire a candidate when newer source already fixes it instead of reopening the same work.

The expanded companion, **APEX-PERFORMANCE-DEVELOPER-HANDOFF.md**, carries the same revision and RA IDs with detailed source evidence, options, fault-injection gates and measurement/compatibility appendices.
