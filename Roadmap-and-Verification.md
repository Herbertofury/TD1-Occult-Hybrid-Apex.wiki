[← Home](Home) · [Live CAS](Live-CAS-and-Tray) · [Research proposals](Research-Proposals)

<!-- apex-current-catalog-20261024 -->
**Current qualification — V332, October 24:** the compact catalog renders twelve columns beside a fully visible Sim. Count changes fit smaller cards inside that footprint. Apex retains its column and card controls plus the Dynamic CAS panels, sliders, favorites and hiding. Selection supports a complete custom four-sided border.

**Responsiveness still fails.** The latest 45-second real-action capture contains 5,422 frames without lost-event warnings: median 6.89 ms, p99 41.91 ms, maximum 239.13 ms, with 137 frames above 33.33 ms. Attachment reaches 42 ms and drawing 58 ms. This includes CLI observations and has no matched unmodified-game baseline; it does not establish an FPS improvement. Explicit catalog-only observations now avoid full appearance inventories, while appearance/form/save operations retain their complete checks.

Three exact native libraries now carry the guarded listener-membership adapter. An actual-card diagnostic exposed an error in its own static singleton/map lookup, so a null diagnostic is **not proof that a listener is absent or that the optimization is active**. The next pass copies the game's exact native lookup operands and reports explicit presence/reason fields. A separate fast path targets redundant, non-dispatching listener-removal misses; positive removals, dispatch queues, alias exposure and uncertain cases retain the native path. Both changes require new actual-game measurements.

**CC search is now grounded in the active installed library.** The immutable metadata snapshot covers 904 packages, 542,860 CAS parts, 3,917 CC parts and 111 CC Hair resources. All 2,575 older version-42/43 resources were independently checked against the installed full parser. Existing rows, source provenance, creator/provider records and usage identities are retained. No package is renamed, no visual assets are exported, and no runtime network/background indexing service is added. Actual CAS filters a CC name to two eligible cards, a no-match to zero, and clearing restores all 436 current Hair entries.

**Preservation passes remain scoped.** All five saved Sims cold-load with 40 complete native appearances and 155 named looks intact. Normal full-CAS entry and the catalog/search tests retain all 195 independent native/named/active records; all 21 save/backup files remain unchanged. The preceding actual Alien → Vampire dark form → Alien round trip also retains all 195 records. This does not certify every edited category, member, MCCC/phone/F11 route, link/copy, native Tray/Gallery import/export, animation or actual-save release.
<!-- /apex-current-catalog-20261024 -->

# ◈ Roadmap & Verification
**Status reviewed: October 21, 2026.** Existing broad issues remain open. Current work includes real disposable-household testing; this wiki does not certify the build for an actual save.

## October 24: normal controls, persistence and the catalog regression

**The preservation contract applies everywhere:** Save, SaveAs, household loading/travel, CAS acceptance/cancel, phone/MCCC, individual Sim and household imports/exports, local Tray and Gallery. Normal controls retain EA's availability rules. Apex's permanent guard checks authenticated data at serialization; a blanket manual-review UI lock is not the solution.

**Actual persistence evidence:** V325's ordinary EA SaveAs creates a new disposable save after all five accepted household transactions settle automatically. All40 complete native appearances and 155 named looks remain exact. V327 cold-loads that save, advances Live simulation and enters fullCAS with all 195 complete records unchanged. This is a scoped five-Sim result; it does not certify every edited route, Gallery upload or fresh-ID Tray import.

**Performance/layout failure remains open:** V327 renders32 columns, but the native pool expands48 → 640 cards for 436 items and one layout takes 23,454 ms. A 12-column release also fails its old acknowledgement check because the thumb is one twip from the ideal coordinate; the exact request is retained without replay. The owner reports the wide catalog covering the Sim. The next candidate restores a compact width independent of column count, fits more cards inside it and removes repeated scale-only resets. These source fixes still require matching runtime measurements. No hitch-free or actual-save-ready claim is made.

Four additional import/export fixes reject malformed members, recheck the complete save/household after capture, prevent unloaded-Sim ID collisions and preserve recoverable WAL state if preimage capture fails. Native Gallery writer atomicity and complete native/named round trips remain separate release gates.

**V328 actual result:** the 12-column catalog now renders beside the Sim within a 706-unit compact footprint. A 6 → 12 change still takes 3,955 ms: setup 3,212 ms, binding 742 ms, positioning 1 ms, resize 0 ms. Initial controlled Hair navigation binds 436 items in 3,214 ms. A real search test finds an unresolved native ScrollerEvent class and pauses catalog updates; the class/import and compiler gate are corrected for the next candidate, but filtering is not yet qualified. All195 complete appearance records and all 21 save/backup files remain unchanged after these UI tests. The responsiveness gate stays open.

## Current evidence, without shortcuts

- **V261 edited household/save/cold load:** 30 actual Alien/Vampire selections across five members and three categories pass; all five native outputs verify and all 40 Live fields match before disposition. Normal save/exit/reload retains all 40 appearances and 155 named looks without native restoration.
- **V260 exact routing and V261 genetic import:** qualified in this edited V261 return. The earlier V260 import rejection remains historical evidence. Complete comparisons and the permanent guard remain enabled.
- **UI responsiveness:** the earlier portrait probe remains incomplete/failed. A separate quiet V263 test verifies first ↔ fifth background switches and unchanged fields/focus. Notification-to-controls times are 1,066 and 1,166 ms; physical click-to-notification is unmeasured. This still fails the responsiveness target.
- **V263 automatic lifecycle:** reviewed V261 names reopen, all 40/155 remain exact, normal CAS arms itself, and verified return/retirement permits a fresh same-process entry with all 195 fields retained. This covers the same five-hybrid household.
- **Current open proof:** other/mixed/new CAS households, every requested form/category/edit route, full Tray/Gallery, native search UI, Ghost colors, player responsiveness and the remaining release requirements.
- **Search placement:** use the existing **Filter Items…** bar below the category title, preserving native chips, ordinary filters, cards and swatches. The metadata backend is not proof of an editable native search bar.

### Earlier scoped evidence

- V253: five-member native equipped-thumbnail category and return to the first member qualified; optional text list retained.
- New search work: pinned metadata cache, typo planning, camel-case aliases and a latest-request DLL transport are implemented. Native CAS search presentation and exact card-selection proof remain open.
- Keyboard card navigation is being built with native click routing, actual column geometry and background CLI key delivery; runtime proof is pending.
- Dynamic CAS Companion: supplied package audited, shared resource collisions identified and the feature comparison published. Full feature merging and runtime A/B performance comparison are pending.
- Real Alien → Vampire → Alien edits: the second member passed all six requested category selections, repeated switching, 193 other-record comparisons and unchanged saves. The first member's strict comparison still fails a Human genetic-cache change; forensics match that Human's already stored shape and hairstyle. Qualify initialization separately; do not silently exempt genetics from comparison.
- Bald eyebrow family: an explicitly requested swatch returned a different swatch. Keep the native mismatch open.

The full CAS/Live/MCCC/F11, every-category/member, normal save/cold-load and Tray/Gallery release matrix is still required. [Architecture and failure detail](How-Apex-Works) · [Search detail](CAS-and-Content-Search) · [Merge inventory](Dynamic-CAS-Companion-Merge)

## Evidence levels
| Label | Meaning |
|---|---|
| Required | Agreed product goal; implementation may be partial or absent |
| Reported defect | Owner/community report; reproduce on an exact build |
| Implemented | Code exists; requires the relevant runtime proof |
| Validated | Exact artifact, environment, test steps and results are recorded |
| Research proposal | Candidate awaiting agreement; not a committed dependency |

## Workstreams
| Area | Tracker | Current obligation |
|---|---|---|
| Overall execution | [#1](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/1) | Reconcile artifacts and finish release gates |
| Historical regressions | [#2](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/2) | Preserve R001–R010 and add reproducible newer cases |
| History / Undo / Redo | [#3](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/3) | Scoped, hybrid-aware recovery and history |
| CAS unlock catalog | [#4](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/4) | Patch-aware categories and installed-pack capabilities |
| Hybrid core | [#5](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/5) | First-party runtime with stable forms |
| Live CAS / Tray / F11 | [#6](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/6) | Complete visual browsing, copying and real thumbnails |
| Exact color / sliders | [#7](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/7) | Exact color preservation and visible mod slider/conflict data |

## Latest owner-reported defects
- EA/CC library does not display the expected CAS images.
- F11 does not display the expected mod slider values and conflicts.

These need reproduction, repair and screenshots/value comparisons. Their presence here is not proof of a diagnosed cause.

## Definition of done
- [ ] Record game patch, packs, OS, mod profile and exact package/script/native artifact hashes.
- [ ] Exercise actual F11 and gameplay paths, not only helpers or mocked menus.
- [ ] Verify Sim/form/outfit ownership, exact colors and scoped edits through CAS, switching, travel, save/reload and Undo/Redo.
- [ ] Cover missing CC/packs, stale snapshots, unsupported special states, multiple Sims and representative hybrids.
- [ ] Confirm accurate catalog images, source resource identities and dependency mappings.
- [ ] Compare numeric slider values to authoritative data; distinguish possible collisions from confirmed conflicts.
- [ ] Measure startup, catalog/indexing latency, memory and gameplay frame-time tails on equivalent workloads. No arbitrary content caps or quality reduction.
- [ ] Verify hidden overlay performs no polling and expensive work is bounded by actual user/events.
- [ ] Include failures and unsupported cases in the report; do not mark a feature complete because its documentation exists.

## Useful bug report
Include the feature, expected result, actual result, exact reproduction steps, Sim/form/outfit context, patch/build identity, minimal implicated mod versions and sanitized logs/screenshots. Distinguish saved-data loss from a visual-only failure. Keep personal saves and credentials private.

## Canonical engineering documents
- [Complete execution handoff](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/CODEX_APEX_COMPLETE_EXECUTION_HANDOFF.md)
- [Master task list](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/CODEX_MASTER_EXECUTION.md)
- [Regression ledger](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/USER_REPORTED_REGRESSIONS.md)
- [Authorized baseline strategy](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/AUTHORIZED_BASELINE_STRATEGY.md)

New live-wiki requirements must be reconciled into the source mirror before automated sync. Preserve existing task IDs and evidence.


### V310 completed switching run and V311 performance failure

The V310 matrix completed **355 CAS selections across all five members**, including every directed native pair, actual alternate-owner regression legs and all twenty exposed choices per member. All 195 complete captured records remained exact. CAS acceptance retained all forty native appearances before the guard disposition, and all 155 named looks remained exact. A separate explicit Apex Live run completed **45 selections** across the household. Every existing appearance field and outfit row remained unchanged; EA appended one runtime Spellcaster outfit, so whole-record equality is not claimed for that run. The native Fairy interaction was refused by EA's swim-posture test before enqueue; that native interaction is still unqualified.

V311 passes **2,926 Python tests**. Its native EA pair-widget update takes **0–1 ms** once the member event reaches the panel, but actual member clicks still take **605–1,023 ms**. Explicit Live switches take **4,075–4,146 ms**. These are failures of the responsiveness goal, not instant switching. The actual category-link test passes Alien, Vampire and Mermaid, then rejects Spellcaster tattoo-link → hair-unlink because EA's detached importer reorders unrelated outfits. The complete comparator blocks publication; it has not been relaxed. Normal CAS cancellation retains all forty complete native appearances. The session closes without saving; all twenty save/backup files remain exact.

V312 is built to avoid re-encoding unchanged historical receipts, reuse exact whole-file lock decisions, and archive inactive diagnostic history through verified content-addressed storage. A private-copy check reduces this bank from **12,979,465 to 3,094,726 bytes**, with current named looks and recovery records unchanged. Its no-change category path deep-copies the destination rather than invoking EA's unrelated outfit importer; changed copies still require the full strict readback. All **19 native tests** pass. Actual-game performance and the original Spellcaster case must pass before calling these fixes qualified. Keep actual-save, category-edit, special-form visual and Tray/Gallery gates open.


### V312 completed Live matrix; V315 verification pending

V312 completes **230 Live selections**: every directed native pair separately on all five Sims, followed by extra Fairy → Vampire → Fairy return legs. Every existing appearance field and outfit row remains exact, as do all 155 named looks. Native category-9 outfit additions are retained and separately classified; this is not a claim of complete original-byte equality. Full CAS then retains all 195 captured records. Actual member clicks measure **631–749 ms** in this pass; the pair-panel update itself measures **1–2 ms**. The initial uncontended Live measurements improve to **1.47–2.04 seconds**, which still fails the speed goal.

The original Spellcaster tattoo-link → hair-unlink case fails again: the no-change deep copy itself changes category traversal. Publication remains blocked. Normal CAS cancellation retains all forty complete appearances, and all twenty disk save files remain exact. The process is later observed absent before another exit-confirmation input; the exit cause is unqualified, and no input is replayed. Captured metadata is archived with the original bank preserved.

V313's archive-directory batching passes **2,935 tests**; V314's complete-byte write acknowledgment and exact-type checks pass **2,942 tests**. These are combined in V315. The new native path preserves the destination's independent category-chain order after EA's head-insert copy/import, with every outfit payload unchanged. It validates the full map before linking any detached node, rejects source aliases/cycles/foreign categories and handles immutable empty buckets without writes. The original strict appearance comparator remains. All **19 native targets**, **26 seal tests** and **26 upgrade tests** pass. The next actual-game run must verify both the original failed pair operation and switching speed. Actual-save readiness and the other release gates remain open.


### V319: performance-first merge, with parallel visual QA

Apex retains the donor panels, favorites/hide controls and sliders. Apex owns the clothing geometry and its dedicated **2–12 column slider**. Eight narrow donor adapters preserve their original fallback bodies while routing active clothing-layout controls into one geometry owner. Current Outfit refreshes coalesce, run in bounded UI slices and verify the exact current Sim/form/outfit before publishing. Stale or partially published cards are masked rather than becoming actionable for another form.

The DLL now includes an **edition-2024 / Rust 1.99** appearance worker using a bounded Rayon pool: **one or two threads, four in-flight snapshots maximum**, copied immutable bytes, no game pointers, game API calls, rendering or disk access on those workers. All **33 Rust tests** and **20 native test targets** pass. Sixty-four generated complete packets match the independent existing C++ canonicalizer; malformed, foreign, replaced and excessive requests are tested. A synthetic 4 MiB test reduced caller work from 5.20 ms synchronously to 0.62 ms submitting, with 3.08 ms on a worker. That fixture exceeds the current native capture limit and is **not a game-FPS claim**.

Actual V318 cold load retains all **40 native appearances and 155 named looks**, and full CAS retains all **195 complete records**. Its real 17,733-byte snapshot takes **0.636 ms to capture/submit and 0.067 ms to normalize/hash off-thread**. The initial Current Outfit pass also records a **682 ms work slice / 2,048 ms total refresh**, while native GPU tests were running concurrently. That spike is retained as a failed responsiveness observation; it cannot identify the engine call or qualify uncontended FPS. V319 adds separate per-job/lifetime timing for selected-ID queries, product lookup, category filtering, eye color, feed publication, cell positioning and final layout.

Preview HLSL now compiles during the build into embedded DXBC. Switching scenes on the same GPU device reuses immutable vertex/pixel shaders and input layout. GPU skinning and render-state isolation remain; readback tests produce identical pixels after reuse. Actual preview speed remains a separate runtime gate.

V315's eight native pair-setting checks passed, but its real selected-category copy still refused because a unique detached destination record was absent; **no appearance was published**. Real copy/Undo/linked edits and the broader edited-household/save/Tray/Gallery gates remain open. This is a development candidate, **not an actual-save release or a zero-hitch claim**.

**Current order:** finish quiet per-phase profiling and remove the remaining atomic stalls; run visual-control QA alongside that work; retain all appearance guards; then finish the remaining persistence and compatibility gates. CPU/GPU utilization alone is not success.


### V319 quiet finding and V320 lazy swatches

The quiet V319 capture runs without compiler/test/screenshot work during refresh. All forty native appearances and 155 named looks survive cold load; all 195 captured CAS records remain exact. Current Outfit takes **2,007 ms total**, with **583 ms maximum / 1,259 ms combined** in four feed publications. The fifty selected-ID queries total **1 ms** and eighteen product lookups total **2 ms**. PresentMon 2.6 records 2,088 frames without a lost-event warning: frame intervals p50 **6.69 ms**, p95 **11.86 ms**, maximum **918.34 ms**; CPU busy maximum **918.18 ms**, GPU busy maximum **8.92 ms**. This is a measured remaining CPU/UI hitch, not a smoothness pass.

Inspection finds the merged donor eagerly builds full color-swatch display grids for closed, unhovered Current Outfit cards. V320 adds two narrowly reviewed lazy-swatch adapters: retain the complete donor continuation, defer hidden grids, and populate normal hover/open controls. Favorites/hide, thumbnails, removal, category routes, saved outfits and history remain. The retained-bytecode contract now permits exactly these two additional methods and preserves **2,621 other native methods** verbatim. Tests run the actual patched donor method bodies, including 10,000 closed visits, hover, cached hair colors, open grids and other-context isolation. The candidate builds with 108 script modules, seven packages and 275 independently Rust-verified resources.

The parallel visual pass keeps the column/card-size tracks fixed under the pointer while the catalog reflows, then settles them on release. Three actual-method tests cover both sliders and viewport cleanup. Movable/scalable panels, deferred preference writes and compact controls remain. Actual V320 quiet runtime results are pending; do not close the responsiveness, category-copy or actual-save release gates from offline tests alone.


### V321/V322: measured native engine path and exact ownership

V320’s quiet repeat still fails:588 ms maximum feed publication and872 ms maximum frame interval. V321 reuses card control trees and publishes one full product per turn. Its first Current Outfit pass lowers the maximum slice to117 ms, but total refresh takes 2,366 ms. An actual second-member portrait click reuses 19 cards; its subsequent refresh takes 1,231 ms with 126 ms maximum slice. The entire capture contains a 3,855.9 ms frame interval and a 3,041 ms member-notification-to-first-frame delay. That remains a failure, not an instant-switching result. All 195 complete appearance records remain exact after the member change.

V322 adds explicitly scoped, patch-pinned native service timing. Actual Current Outfit enumeration is fast:50 selected queries total 0.0938 ms, color families 0.0955 ms and color-list 0.0935 ms. Publishing 19 cards still costs 885 ms / max 98 ms. Body→Tattoo catalog calls total 5.1536 ms, while six tattoo cards require 66 ms UI binding; a 176-row Body catalog requires 226 ms binding. The next intervention targets retained native card Draw/thumbnail/super work. Suitable copied-byte CPU work already runs on bounded Rust workers; GPU preview shaders compile offline. Increasing utilization without removing the measured blocking span would not establish a win.

The parallel correctness pass fixes queued Saved Outfit/Remove consumers to await an exact fresh Sim/form/outfit view, cancel stale context/dialog intent, and guard the one physical persistence sink shared by named and anonymous handlers. Toolbar capture prevents donor popup teardown from intercepting owned controls. Column/thumbnail geometry changes no longer invalidate appearance products. Offline/serialized fixtures pass; actual Save/remove UI remains unqualified.

V322’s cold load retains all 40 native appearances and 155 named looks. Normal full-CAS entry and a later complete 195-record comparison after the engine timing hooks and Body → Tattoo → Hair navigation pass; all 20 save/backup files remain unchanged. These are preservation observations without an appearance edit or save. Full independent edits, real changed-category copy/Undo and whole-household save/Tray/Gallery remain open. Every Sim keeps its own native and named owners; no test-household appearance or identity is a runtime rule.


### V323 diagnostic regression withdrawn; V324 requires actual qualification

The full V323 offline suite passes 2,990 tests, but the actual diagnostic build produces null-object card Draw errors and zero usable samples. It is withdrawn. The bytecode reassembler omitted unconditional-jump relocation, and its original verifier repeated that mistake. V324 independently checks every jump/conditional destination and marker value stack, preserves the native scope prologue and inspected Function receiver, and makes callback disposal owner-specific. New serialized corruption/ABI fixtures pass; this does not close the actual UI gate.

All 195 complete appearance records remain exact after the errors, and all 40 native appearances remain exact after actual CAS cancellation. Every one of the 20 save/backup files stays unchanged; no appearance edit or save is submitted. The next run must demonstrate callback_active, nonzero actual Draw samples, no new UI exceptions and complete ownership retention before phase timings are usable. Native Save/remove, real changed-category copy/Undo, persistence and Tray/Gallery remain open.
