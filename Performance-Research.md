# Performance Research

## What to do first

1. **Protect correctness and identify the exact tested candidate.** The last verified installed-disk checkpoint is V319; loaded-code identity remains unknown and V320 is a source candidate. Keep existing failures and qualification gates open.
2. **Prioritize RA-P08's reported native-catalog failure and qualify the active V320 change.** The updated developer-labeled quiet V319 run reports 2,007 ms refresh, including 1,259 ms feed publication total and a 583 ms maximum publication slice. V320 already adds deferred donor swatch decoration; test its keyboard/open/hover/recycling behavior and first-hover cost rather than reimplementing the guards. No V320 runtime pass is established.
3. **Keep the other P0 scenarios distinct: RA-P01 and RA-P02.** Published V312 member presentation is 631–749 ms and initial uncontended Live switching is 1.47–2.04 s; its pair-panel update is already 1–2 ms. Trace member pre-first-frame delay and Live durability separately. These are not directly comparable with the newer catalog refresh scenario.
4. **Remove repeat pure work: RA-P03 and RA-P11.** Operation-local expected-fingerprint reuse is lower risk than a new transaction architecture. Tray paging currently rebuilds the library; connect that concrete gap to the already-approved shared-index work.
5. **Remove unrelated waiting: RA-P05, with RA-P06 for measurement validity.** Separate optional F11 previews from interactive dispatch; mark capture frames and avoid synchronous capture I/O in clean timing runs.
6. **Profile before suppression or wider parallelism: RA-P04, RA-P09 and RA-P12.** Preserve external edits, owner authority, exact source proof and visual completion. Credit the existing V318 worker/layout and V319 shader work. Then address per-frame F11 parsing and browser-only polling with RA-P07/RA-P10.

No fixed percentage gain, FPS increase or zero-hitch guarantee is supported. The aim is less repeated work, shorter longest stalls and faster usable UI with identical content and preservation behavior.

## Evidence cutoff and noninterference

Revision **2026-10-24.r3**. Research cutoff: **24 October 2026, 18:37 UTC**. This is a research checkpoint, not a runtime acceptance. Public source was pinned at 17:36 UTC to development branch `apex/recover-and-harden`, commit [9093284d993297f1f7382c4cbc9cc2da4230d51f](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/commit/9093284d993297f1f7382c4cbc9cc2da4230d51f). All Apex source links in this document refer to that snapshot, not the separate local-source checkpoints below. Later local files are identified by relative name, verified line spans where available and SHA-256, not falsely linked to the older commit. The sparse default `main` branch is an older recovery/documentation checkpoint, not the complete implementation audited here.

**Do not interrupt or modify the active developer's work, running game, installed mods, saves or protected original profile.** Use the developer's existing approved disposable-test workflow only when its current run is complete and they choose to apply these tasks. This handoff contains research and implementation options, not permission to install, inject, change security, start profiling or run concurrent tests. No measured improvement is claimed.

**The last verified disk checkpoint is V319; V320 is an unqualified source candidate.** Supported scoped read-only approval at **18:00:45 UTC** established profile metadata **1.128.90.1030** and Config.log **Release DX11 64-bit**. Six installed artifacts were then read twice, stably, at **18:05:05 UTC**; all six hashes match the inspected V319 candidate manifest. The script contains epoch `2026-10-24-precompiled-preview-rust-v319`. These are time-bounded installed disk facts, not proof of what the running process imported or mapped or that later V320 source is installed. Loaded-module/image identity, Git worktree/uncommitted state and V320 runtime qualification remain unknown. The updated developer-reported V319 quiet run documents a native-catalog latency failure, not an independently rerun result. Respect remaining access restrictions and keep source, disk, report and loaded-runtime identities separate.

Evidence classes: **S** = inspected source, with public commit or local file digest specified; **D** = stable installed-disk identity; **R** = repository-reported runtime/benchmark result, not rerun here; **I** = engineering inference or candidate; **U** = unproved/pending. Source and disk observations are not loaded-runtime proof. The current priority reflects impact and risk, not a promised speedup. “Instant” means prompt honest feedback plus measured completion; pending feedback is not completed mutation.

## Local source checkpoints and installed identity

### V318 source baseline

**Source-only evidence, not deployment or runtime qualification.** Read-only capture at **17:38:29 UTC** selected **303 files / 6,176,346 bytes** with stable per-file reads. This was **not an atomic repository snapshot**. Ten key files remained unchanged on recheck at **17:51:49 UTC**. The copied V318 candidate manifest identifies `2026-10-24-rust-cas-workers-v318`, 108 modules, bundle SHA-256 `c9a6c793837b5741f94720e7a563439c1ddd7b51140527cc508f7ef1b750f0e6`. Its deployed/runtime/F11-loader qualification flags are all false; this historical manifest does not establish current disk or loaded identity.

Already present in this local source:
- `Metadata/src/appearance_worker.rs` uses **two threads / four in-flight jobs** for **copied equipped-stamp bytes only**. File SHA-256: `56eba076230381b73f9feb707464c4f78c9c511c6e8a6b26f04ce41d88f90807`.
- Native capture/serialization stays on the owner thread; result polling checks exact scope, channel, Sim, owner and generation. This does **not** offload model capture, Sync, native mutation or Live durability, and it does **not** replace complete comparators. `NativeOverlay/Source/ApexNativeCasEngineWin.h` SHA-256: `6ed21083d12cf68d291b699454ac3460188a984349e49f4f5ccfa66025f975a7`.
- `catalog_columns_methods.as` already has one geometry owner, queued preferences, one final layout per frame and a **700 ms persistence delay**. Its dirty-bit/visible recycled-cell work is not a whole-library scan. File SHA-256: `f154cb04f250518a110479a068fbca80fb612517bb7592763e621a8daeb16c9e`.

**Effect on TODOs:** do not propose another generic worker pool or rebuild the existing column batching. RA-P03 is operation-local expected-evidence reuse, not replacement of V318's stamp worker. RA-P04 still requires native capture/Sync tracing; RA-P08 should measure remaining resolution/publication cost while preserving the local geometry design. RA-P02's Live durability path is not offloaded by this stamp worker. Every remaining candidate must first be compared with the complete current local source. This source baseline alone establishes neither a timing gain nor installed identity.

### V319 bounded source delta and reported validation

**S:** A later exact-file checkpoint at **18:14:55 UTC** read **27 files / 1,714,111 bytes**, with **zero unstable reads**: **6 changed, 16 identical and 5 new** relative to the V318 comparison set. It is a bounded per-file comparison, not an atomic repository snapshot or a Git-clean declaration.

V319 primarily moves preview shader compilation to build-time embedded DXBC and reuses the vertex shader, pixel shader and input layout for the **same DX11 device**. Source locations: `ApexSimPreview.h:6–7,196–207` and `ApexPreviewShaders.cmake:3–26`. Shader equations match the old version after comments/whitespace are removed. That textual equivalence is not independent pixel/runtime proof. Scene buffers, textures and setup remain; this is not a general scene-cache or GPU-compute rewrite.

The Rust stamp worker, column/search/equipped UI, native Sync, Live transactions/finalizer, F11 FIFO and browser paths in this comparison are **unchanged from V318**. Thus V319 does not resolve RA-P02's synchronous durability or RA-P05's queue head-of-line risk. RA-P08 already has partial implementation (bounded worker/layout/publication mechanisms), but qualification remains open. **None of RA-P01–RA-P12 is runtime-closed by this update.**

| Local V319 evidence | SHA-256 |
|---|---|
| `ApexSimPreview.h` | `b8807d8d635bf0f38296df2fa2bc540fda5de99d7eca56607adf167f0bd6734a` |
| `ApexPreviewShaders.cmake` | `c19dc47ebdfa56354f4a932e0a0722a05121ff665d7630058dbf11dee971767f` |
| HLSL shader source | `2b3c163532aa87f4e206e9a464bbd231f47e9988480558b77e6d1172d3ecbc1c` |
| `Reports/CAS_MERGE_OPTIMIZATION_V319.json`, earlier pre-quiet-update revision | `9529c652b317985c0a417a6e870c691c5aff112a8ba2b53f2489fb742fb688a8` |
| `manifests/candidate-build.json` | `cef999297b3aa83baa91e23ff9c35504fe293678dc7d5f8e4ceb72a37d03b06a` |

**Earlier R, not independently rerun:** `CAS_MERGE_OPTIMIZATION_V319.json:15–32` reports 20 native targets, 33 Rust tests, 64 differential packets and preview pixel validation. Its **V318 actual-game subsection** reports a **17,733-byte packet**, **0.6361 ms capture/submit**, **0.0671 ms compute**, **2,048 ms refresh** and **682 ms maximum slice**. Native/GPU tests were running concurrently, so this earlier result is **not uncontended performance qualification** or a measured V319 speedup. The later quiet-run update below has a different report digest and must not be merged into this earlier sample. Do not add overlapping spans or extrapolate tails from these observations.

### Updated V319 quiet-run report and active V320 candidate

**R, developer-reported and not rerun:** the updated V319 report now records a developer-labeled quiet run with **2,007 ms native-catalog refresh**, **1,259 ms feed publication total / 583 ms maximum publication slice**, **1 ms selected-query total / 2 ms product-query total**, and **0.5545 ms copied-stamp capture / 0.0594 ms compute**. Its preservation checks report **40 native appearances, 155 named looks and 195 CAS records** retained. These checks apply to that reported V319 scenario, not to V320 or every gameplay/save route.

This is a **reported latency-gate failure**, and RA-P08 is now P0 for the native-catalog scenario. Feed publication is the largest named timed subphase in this report; low copied-stamp/query totals do not justify another generic worker/GPU rewrite. The report is not a complete additive accounting of the refresh. It is also not the same scenario as the historical member-selection or Live-switch timings.

PresentMon records **918.18 ms maximum CPU-busy** and **8.92 ms maximum GPU-busy**. Do **not** assume these maxima belong to the same frame or compute a CPU/GPU ratio from them. Correlate frame IDs/timestamps with the catalog phase markers before attributing stalls or claiming a bottleneck fix.

**S, active implementation already present:** the developer's V320 source candidate defers closed, unhovered-card swatch-grid work in two donor `Decorate` methods while retaining the original body for hovered or open cards. Locations: `tools/maru_companion_performance.py:8–47`; integration in `tools/cas_ui_build.py:309–324`; call-route/early-guard/lexical-scope verification in `CasBytecodePatch.java:1563–1592,2049`. Do not re-propose these guards as absent. The static integration/verification does not prove V320 runtime correctness, timing, installation or loaded identity; none is established yet.

| Updated local evidence | SHA-256 |
|---|---|
| Updated `Reports/CAS_MERGE_OPTIMIZATION_V319.json` | `9c28055096be87194b4e186f46dd090a0bf7fa92a8a43ff664d76cf6c7ac2f76` |
| V320 candidate manifest | `a97c57e7a1408d138ce65f461e98c948325a78db84c59f3f56e3d84c1d30b2e0` |
| `tools/maru_companion_performance.py` | `4ca094748e8f71e61b68aeb812df68d9b539d54a750782337640fcdbf31657c4` |
| `tools/cas_ui_build.py` | `72fbf81dbf3aaebd0c7f398a4512296b2e550b66420981387b712c414bc09515` |
| `CasBytecodePatch.java` | `cf13948274646aefa4e9196f49c8d90c7135dd9949777f6c2608fa1ea549f16c` |

**Next qualification, not duplicate implementation:** test keyboard opening without hover; pointer leaving a still-open grid; recycled cells and stale product identity; category and member changes; and the cost of first hover/open. Preserve swatch identity, selection/navigation and the donor's original open/hover body. Compare identical cold/warm work with the previous donor behavior, including whole refresh and longest slice, not just the guarded call. Keep the existing scoped rollback to the original donor behavior; on stale identity, missing swatches or worse first-hover latency, stop promotion and revert only this candidate through the developer's established safe workflow. No V320 runtime test or rollback was performed by this research.

### Installed V319 disk checkpoint

**D:** At **18:05:05 UTC**, six installed artifacts had identical hashes across two reads and unchanged three-point size/mtime/creation stats. Each file was stable during its reads; the set is **not an atomic cross-file snapshot**. All six hashes match the later inspected V319 candidate manifest. The installed script's version constant is `2026-10-24-precompiled-preview-rust-v319`; the overlay manifest references the measured script/DLL hashes and declares `game_runtime_verified:false`.

| Artifact relative to the Apex mod folder | Bytes | SHA-256 |
|---|---:|---|
| `ApexCASBridge.package` | 1,504,983 | `700cac3631af5a0a3c5178306ee27e79f637430f59a2ff6ad3a807a55bca0148` |
| `ApexCASUnlocks.package` | 16,550 | `b6e59c33b783530ba6d771fc98e69d21b719d95e48d9329f59ce5f2f4379c6e5` |
| `ApexOccultHybrid.package` | 264,471 | `db8d3b8ec49fed2d798f4d061a919b4f8d116ac320a8556fc0b4880a776055c2` |
| `ApexOccultHybrid.ts4script` | 1,062,224 | `1ca340e57790283c704cdeeec5697ce98f978409a5c6d1358536feedfd39807a` |
| `Native/ApexOverlay.dll` | 4,957,696 | `3a83d2d4008f674fbbc6b2a055ce1236394625644f2be9fcb3cf2cb087e21e22` |
| `Native/overlay-manifest.json` | 1,248 | `fee202b7bd860c827b9384b7d1fb1fa496c0e54a29ed71497de1983d9c9e1b1c` |

CASBridge/script/DLL/overlay-manifest differ from the copied V318 candidate; the two other packages match. Files changed between the 18:00 metadata observation and 18:05 hash reads. Matching disk references establishes manifest/artifact correspondence, **not reproducible-build proof, currently loaded code or gameplay acceptance**. The existing source/runtime distinction and unresolved Git/loaded-image limits remain.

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
| RA-P08 | P0 native catalog | Open: reported latency failure; V320 candidate unqualified | Qualify the active donor-decoration candidate and remaining publication cost |
| RA-P09 | P2 | Open: lifecycle trace required | Measure complete-transition visual refresh amplification |
| RA-P10 | P2 | Open: browser-only candidate | Coalesce fallback polling and reject stale responses |
| RA-P11 | P1 | Open: approved index workstream | Stop rebuilding Tray for each page and filter |
| RA-P12 | P1/P2 after asset trace | Open: approved index workstream | Reuse exact verified resource batches safely |

## Architecture and existing work to preserve

The gameplay backend targets Python 3.7 compatibility; Python 3.13 host CI is not the game interpreter. Native CAS is ActionScript/GFx plus C++ owner callbacks, not browser DOM. F11 is Win32/DX11 with ImGui 1.92.8; metadata uses an offline Rust/SQLite worker; preview assembly is a separate .NET 8 Windows helper. Locks/GIL do not grant engine-thread authority. See [build composition](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/NativeOverlay/CMakeLists.txt#L1-L56), [compiler/host distinction](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/.github/workflows/validate.yml#L14-L41), [preview architecture](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/PreviewWorker/README.md).

Already implemented in the public snapshot: next-frame local form gestures, typed owner/generation checks, notified CAS pipe, worker search, progressive equipped cards, retained geometry/pair caching, immutable native comparison baseline, history externalization, exact-byte acknowledgement, batched package reads, Windows pinned metadata caching, and releasing the render mutex before real Present. The local checkpoints additionally credit V318 worker/column batching, V319 embedded/reused shaders and V320's active donor-decoration guards. Do not restart these as absent features. V320 still needs runtime qualification; later developer changes require reconciliation.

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

**r2 local-source reconciliation.** The compared V319 Live transaction/finalizer paths are unchanged from V318. The current durable writer enforces canonical-thread ownership and cannot simply be invoked on a worker unchanged. An off-thread durability design requires an explicit new ownership/acknowledgement contract, not just a thread wrapper. Installed V319 bytes and preview shader reuse do not qualify this redesign.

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

**r2 existing-work credit.** Local source already uses ImGuiListClipper in F11 grids (`TD1ApexD3D11Proxy.cpp:1962,2776,3717`). Reuse those paths; do not propose basic grid clipping as absent. The remaining source-supported candidate here is unchanged-response copying/parsing, not a wholesale renderer replacement.

### RA-P08 Qualify the active donor-decoration candidate and remaining publication cost

**Priority:** P0 native catalog · **Status:** Open: reported latency failure; V320 candidate unqualified

**Evidence and target.** Native search already resolves up to eight rows in a nominal 2 ms inter-call slice; individual native calls remain nonpreemptible. Changed feeds still filter/sort/compare and replace all items. Equipped publication is already progressive and geometry retained.

**Implement and qualify.** Separate cold/warm native resolution, feed replacement, card bind, layout and first useful result timings. Attempt stable-identity incremental updates only if the real EA API supports them; otherwise budget publication without mismatched selection indices. Preserve lossless resource IDs, swatches, layered identities and native geometry. Test 2/6/12 columns, narrow views, large CC, new queries, snapshot/member/form changes and category return. Keep untouched-native-feed fallback; never hide entries to improve timings.

Sources: [search publication](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/catalog_search_methods.as#L265-L387), [equipped progressive updates](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/equipped_category_methods.as#L111-L183), [retained geometry](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/9093284d993297f1f7382c4cbc9cc2da4230d51f/Source/CASUi/catalog_cards_methods.as#L94-L174).

**r3 P0 reported latency failure; active V320 candidate, not runtime-qualified.** The updated developer-labeled quiet V319 report records 2,007 ms catalog refresh, 1,259 ms feed publication total / 583 ms maximum slice, versus 1 ms selected-query total / 2 ms product-query total and 0.5545 ms stamp capture / 0.0594 ms compute. These are reported scenario-specific observations, not our rerun or an additive complete breakdown. V320 already defers closed/unhovered donor swatch-grid decoration, preserving the original hover/open body; do not re-propose those guards. Qualify keyboard-open without hover, pointer leave while the grid remains open, recycled/stale product cells, category/member changes and first-hover/open cost. Preserve exact swatches and original donor navigation, compare cold/warm whole-refresh and longest-slice costs, and retain scoped original-behavior rollback. Neither source/verifier success nor the older V319 preservation checks closes V320 correctness, timing or loaded-identity gates.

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

V319 already embeds build-time DXBC and reuses same-device shaders/input layout. Do not prescribe those as missing optimizations. Remaining scene buffers/textures/setup need separate measurement; preserve device-loss/change, lifetime, pixel/color and bounded-memory checks. A matching shader equation or reported pixel check is not proof of a frame-time gain.

## Acceptance checklist

- [ ] Bind the intended test candidate to exact installed and loaded code through the established permitted workflow. The verified V319 disk hashes do not establish V320 installation or loaded identity; reconcile game build, source and workload.
- [ ] Record matched baseline/candidate runs with identical work, explicit cold/warm state and no unrelated concurrent profiling, captures or builds on the Sims machine.
- [ ] Separate input-to-feedback, queue wait, owner execution, first useful UI, actual result completion and visible presentation. Keep every small-sample value; report p50/p95/p99 only with sufficient sample counts, plus maxima.
- [ ] Count bytes, opens, fsyncs, JSON/hash/clone work, native calls, canonical writes, readbacks, refreshes, rebuilds and queue age. Measure the longest nonyielding callback, not only total time or average FPS.
- [ ] Preserve exactly one shared Human per Sim, independent occult/named owners and members, complete unknown/opaque appearance fields, exact IDs/swatches, and native gameplay/visual identity.
- [ ] Keep captured originals and issued intent durably acknowledged before the single native mutation; retain full final evidence. Test lost ACK, crash, disk full, external writer, revision mismatch and unresolved outcome with no blind replay.
- [ ] Test rapid A→B→A, stale callbacks, cancel/undo, copy/link/unlink, new edits while yielded, travel/save/load, native transformations and complete household Tray/Gallery through the existing approved workflow.
- [ ] Prove immutable-cache freshness, source-content identity and stale-result discard. Warm unchanged Tray/panels must not trigger full content rescans; a changed group/package reparses only affected dependencies, with incremental results equal to a clean rebuild.
- [ ] Keep all expected UI/content available. No library caps, fidelity/compatibility cuts, hidden failures or weaker comparators to pass timing gates.
- [ ] Compare telemetry on/off and exclude or separately label intentional screenshot/profiler frames. Keep observer overhead and competing workloads explicit.
- [ ] Qualify V320 keyboard-open without hover, pointer leave while open, recycled/stale product cells, category/member changes and first-hover/open cost; preserve the original donor behavior and scoped rollback.
- [ ] Correlate catalog phase markers with individual PresentMon frames/timestamps. Do not combine CPU-busy and GPU-busy maxima from potentially different frames or merge member/Live/catalog scenarios into one distribution.
- [ ] Stop on identity mismatch, new appearance discrepancy, uncertain native outcome or missing durability receipt. Preserve evidence; do not retry a possibly executed mutation.
- [ ] Promote only after scoped correctness and matched performance both pass. Record rollback behavior and leave unrelated failures open.

## Research status and change log

### 2026-10-24.r3

- Preserved r2 byte copies and hashes before this research update; no new runtime test was performed by this investigation.
- Added the updated developer-reported V319 quiet-run timings, preservation scope and PresentMon maxima with explicit scenario and same-frame limitations.
- Raised RA-P08 to P0 for the reported native-catalog latency failure. Its V320 candidate is active in source, not runtime-qualified; no RA task is closed.
- Credited the implemented V320 donor `Decorate` guards/integration/verifier and added keyboard/open/hover/recycling/identity/first-use tests plus scoped rollback. No duplicated source implementation is requested.
- Kept the last verified V319 disk checkpoint separate from the newer V320 source manifest and unknown loaded identity.

### 2026-10-24.r2 historical checkpoint

- Preserved the original r1 files byte-for-byte before this targeted update.
- Added stable installed V319 disk hashes and their match to the later candidate manifest; loaded-code identity and Git worktree state remain unknown.
- Added the bounded 27-file V319 delta: embedded build-time DXBC and same-device shader/input-layout reuse. Credited existing work rather than reopening shader compilation/cache tasks.
- Added report-qualified V318 packet/worker/refresh timings and V319 host/differential/pixel validation claims, explicitly not independently rerun or uncontended performance qualification.
- Marked RA-P08 partial implementation with qualification pending. All 12 RA tasks remain open; unchanged Live/native/F11 paths retain their previous investigation scope.

### 2026-10-24.r1 historical checkpoint


- Completed pinned public-source audit, primary-source methods review and reconciliation against existing live-wiki proposals.
- Established 12 stable RA task IDs, source spans, scope-specific priorities, implementation options and qualification/rollback requirements.
- Added concrete Tray per-query rebuild/grouping/count-only encoding evidence and repeated resource-verification pass evidence, while crediting existing batching and cached metadata search.
- Added verified local V318 source excerpt: per-file stable capture and recheck, bounded copied-stamp workers, owner-thread scope checks and existing column layout batching. Installed/deployed identity, uncommitted changes and full local-runtime reconciliation were pending at r1's cutoff.
- Resolved the earlier profile-read blocker through the supported scoped approval: profile version 1.128.90.1030 and Release DX11 64-bit configuration metadata became readable. Installed hashes/loaded identity and runtime qualification were unverified at that checkpoint; later disk evidence is recorded in r2 above.
- No research revision claims to implement the mod, run a new runtime benchmark, change the game or establish production readiness.

For later revisions, preserve RA IDs. Update each task's status, exact source/candidate reference, new evidence class, measured sample scope, tests and rollback together in this handoff and its Performance Research companion. Mark “implemented” separately from “runtime-qualified”; a passing host fixture is not a gameplay or pixel pass. Retire a candidate when newer source already fixes it instead of reopening the same work.

The expanded companion, **APEX-PERFORMANCE-DEVELOPER-HANDOFF.md**, carries the same revision and RA IDs with detailed source evidence, options, fault-injection gates and measurement/compatibility appendices.
