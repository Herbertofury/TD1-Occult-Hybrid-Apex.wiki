[← Apex](Home) · [CAS & content search](CAS-and-Content-Search) · [Merge notebook](Dynamic-CAS-Companion-Merge)

<!-- apex-current-catalog-20261024 -->
**Current qualification — V332, October 24:** the compact catalog renders twelve columns beside a fully visible Sim. Count changes fit smaller cards inside that footprint. Apex retains its column and card controls plus the Dynamic CAS panels, sliders, favorites and hiding. Selection supports a complete custom four-sided border.

**Responsiveness still fails.** The latest 45-second real-action capture contains 5,422 frames without lost-event warnings: median 6.89 ms, p99 41.91 ms, maximum 239.13 ms, with 137 frames above 33.33 ms. Attachment reaches 42 ms and drawing 58 ms. This includes CLI observations and has no matched unmodified-game baseline; it does not establish an FPS improvement. Explicit catalog-only observations now avoid full appearance inventories, while appearance/form/save operations retain their complete checks.

Three exact native libraries now carry the guarded listener-membership adapter. An actual-card diagnostic exposed an error in its own static singleton/map lookup, so a null diagnostic is **not proof that a listener is absent or that the optimization is active**. The next pass copies the game's exact native lookup operands and reports explicit presence/reason fields. A separate fast path targets redundant, non-dispatching listener-removal misses; positive removals, dispatch queues, alias exposure and uncertain cases retain the native path. Both changes require new actual-game measurements.

**CC search is now grounded in the active installed library.** The immutable metadata snapshot covers 904 packages, 542,860 CAS parts, 3,917 CC parts and 111 CC Hair resources. All 2,575 older version-42/43 resources were independently checked against the installed full parser. Existing rows, source provenance, creator/provider records and usage identities are retained. No package is renamed, no visual assets are exported, and no runtime network/background indexing service is added. Actual CAS filters a CC name to two eligible cards, a no-match to zero, and clearing restores all 436 current Hair entries.

**Preservation passes remain scoped.** All five saved Sims cold-load with 40 complete native appearances and 155 named looks intact. Normal full-CAS entry and the catalog/search tests retain all 195 independent native/named/active records; all 21 save/backup files remain unchanged. The preceding actual Alien → Vampire dark form → Alien round trip also retains all 195 records. This does not certify every edited category, member, MCCC/phone/F11 route, link/copy, native Tray/Gallery import/export, animation or actual-save release.
<!-- /apex-current-catalog-20261024 -->

# ✦ Inside Apex
### Independent appearances. Native controls. Evidence you can inspect.

> **Development reference · October 21, 2026**<br>
> This page explains the implementation and the remaining release tests. “Implemented” means code exists; “qualified” requires evidence from the matching game build. Apex is not yet certified for an irreplaceable save.

## October 24: normal controls, persistence and the catalog regression

**The preservation contract applies everywhere:** Save, SaveAs, household loading/travel, CAS acceptance/cancel, phone/MCCC, individual Sim and household imports/exports, local Tray and Gallery. Normal controls retain EA's availability rules. Apex's permanent guard checks authenticated data at serialization; a blanket manual-review UI lock is not the solution.

**Actual persistence evidence:** V325's ordinary EA SaveAs creates a new disposable save after all five accepted household transactions settle automatically. All40 complete native appearances and 155 named looks remain exact. V327 cold-loads that save, advances Live simulation and enters fullCAS with all 195 complete records unchanged. This is a scoped five-Sim result; it does not certify every edited route, Gallery upload or fresh-ID Tray import.

**Performance/layout failure remains open:** V327 renders32 columns, but the native pool expands48 → 640 cards for 436 items and one layout takes 23,454 ms. A 12-column release also fails its old acknowledgement check because the thumb is one twip from the ideal coordinate; the exact request is retained without replay. The owner reports the wide catalog covering the Sim. The next candidate restores a compact width independent of column count, fits more cards inside it and removes repeated scale-only resets. These source fixes still require matching runtime measurements. No hitch-free or actual-save-ready claim is made.

Four additional import/export fixes reject malformed members, recheck the complete save/household after capture, prevent unloaded-Sim ID collisions and preserve recoverable WAL state if preimage capture fails. Native Gallery writer atomicity and complete native/named round trips remain separate release gates.

**V328 actual result:** the 12-column catalog now renders beside the Sim within a 706-unit compact footprint. A 6 → 12 change still takes 3,955 ms: setup 3,212 ms, binding 742 ms, positioning 1 ms, resize 0 ms. Initial controlled Hair navigation binds 436 items in 3,214 ms. A real search test finds an unresolved native ScrollerEvent class and pauses catalog updates; the class/import and compiler gate are corrected for the next candidate, but filtering is not yet qualified. All195 complete appearance records and all 21 save/backup files remain unchanged after these UI tests. The responsiveness gate stays open.

## One Sim, one Human, many independent looks

A hybrid's occult membership and its appearance are different things. Membership determines gameplay; an appearance owns its clothes, skin, tattoos, presets, morphs, colors and other retained data. Giving a Sim Vampire and Alien gameplay must not make those appearances interchangeable.

```mermaid
flowchart TB
    S[One hybrid Sim] --> H[One shared Human]
    S --> A[Actual Alien appearance]
    S --> V[Actual Vampire appearance]
    S --> W[Actual Werewolf appearance]
    S --> O[Other actual occult and special appearances]
    H <-. Explicit link or copy scope .-> A
    H <-. Explicit link or copy scope .-> V
    H <-. Explicit link or copy scope .-> W
```

Each appearance is addressed by the household, Sim and exact appearance owner. A form's rendering type is not its identity: two special appearances may use the same renderer without becoming the same saved appearance. Internal active aliases and retained backups must not appear as extra player forms. In particular, there is never a separate Human for each occult.

**The familiar pair stays familiar.** Alien retains EA's arrangement. Other forms with no paired interface need their own occult/special portrait and the same shared Human, using the Vampire-style interaction pattern. Reusing the portrait layout must not assign Vampire data or powers to those forms.

## What each component does

| Component | Job | Important boundary |
|---|---|---|
| **Native CAS `.package`** | Patches the actual CAS interface: portrait selection, category copy/link controls, catalog layout, equipped cards and keyboard work | Retains unrelated installed UI methods; a package is real UI modification, not an F11 screenshot |
| **Native sidecar DLL** | Owns the selected appearance graph, native synchronization fixes, rendering integration, 3D preview and background transport | Game objects remain on their owning callback thread; workers receive copied data |
| **Python 3.7 `.ts4script`** | Gameplay integration, canonical appearance banks, history, commands, household/Live routes and permanent preservation checks | Changing scripts requires a fresh game process; source files alone are not a working script archive |
| **Metadata and asset workers** | Read package resources, search the catalog, resolve images, prepare previews and open verified package copies in Studio | No package scanning or thumbnail decoding inside a card click or interaction-menu callback |
| **CLI and qualification tools** | Exercise real game paths, retain exact receipts, export complete appearance evidence and compare results | A completed request is not replayed because its receipt was inconvenient or a visual update was delayed |

The candidate bundles matching packages, script and DLL together. An old cached DLL with a new package is not an equivalent test environment.

## Editing and switching

The native engine captures complete appearance records, including fields an older feature might not understand. On a genuine form switch, it synchronizes the outgoing selected model, binds the chosen owner and checks that the resulting renderer, portrait and owner agree. The inactive partner is supplied from its own graph entry rather than accepted as an incidental copy of the outgoing form.

EA's stock two-slot synchronizer performs more than serialization: it can regenerate genetic/outfit data and copy between layers. Apex replaces the qualified destructive path with selected-model capture and explicit owner binding. The preservation guard remains enabled as a second line of protection; it is not a substitute for fixing the native behavior.

Unknown fields stay in complete records. Selective copying uses understood category boundaries, and refuses unsupported scopes rather than treating unknown fields as permission to copy everything.

### Link and copy mean different things

**Link** is an ongoing, explicitly chosen propagation relationship. **Unlink** stops future propagation. **Copy** is a one-time transfer from a named source to a named destination. Whole appearance, clothes, hair, body, details and other supported scopes must all retain this distinction.

A copy must not relay through unrelated links or another household member. Opening a menu or synchronizing an unchanged model is not a new edit. Complete serialized comparisons distinguish genuine edits from repeated reads.

## The catalog is not the wardrobe

The installed library contains EA and CC resources. The equipped view contains only the current appearance/outfit's worn parts. Search finds library candidates; swatches are variants of an item, not hundreds of separate base-item cards.

The native **All equipped** category uses EA's tile renderer and swatch controls. It publishes cards progressively, while the optional text inventory remains available for exact IDs and categories. Browsing has no reason to create or delete an outfit.

Package names, internal codes and localized titles remain separately available. A filename-derived creator is a useful **hint**, not verified authorship. A package containing a resource is not automatically the winning resource loaded by the game. [Content search explains the metadata chain](CAS-and-Content-Search).

## Performance without hidden work

Expensive metadata work happens outside gameplay callbacks. Search has a pinned read-only index, bounded cached pages and a latest-request worker. Hidden tools should not scan Sims, poll gameplay state or continually rebuild the catalog.

Native layout work is guarded by actual geometry/context changes. Progressive publication prevents a single event from binding every thumbnail synchronously. These improvements still need frame-time comparison on equivalent workloads; backend query timing alone cannot establish smoother gameplay.

## Current evidence and open failures

**V261 · edited-save baseline.** Fresh full CAS entry passes the complete pre-entry comparison for all five Sims and 195 internal appearance records. A no-edit cycle through their shared Human appearances and household handoffs leaves every captured field unchanged. These records include stored variants; the count is audit coverage, not 195 distinct player forms.

**Correct the native destination.** The game's inspected household export writer chooses Human versus the first non-Human record. For a hybrid whose first stored occult differs from the form being exported, that can overwrite the wrong record and create a duplicate. V260 routes only authenticated CAS exports to the exact existing record during that native call, then restores the original record order. Ordinary exports, malformed rosters and other native callers remain outside the patch. The matching V261 edited return qualifies all five exact outgoing records, including the three previously failing tracker orders. Normal save and cold-load proof is recorded below. [Implementation and limits](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_EXACT_OCCULT_RECORD_V260.json).

**Retain captured custom genetics.** V260's fresh-entry verifier caught five unique genetic part types disappearing from the stored Human/CC Werewolf appearance. V261 allows only types already present in that exact supplied genetic message, only while it imports into its exact temporary native destination and genus. The shared game predicate and unrelated imports are unchanged. The corrected fresh-entry and no-edit household passes use the retained look, with no reset that could hide the defect. [V261 evidence and remaining gates](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_RETAINED_GENETICS_V261.json).

**Preservation limits remain explicit.** Creator metadata now has an exact root/occult wire mapping and passes the real detached native codec probe. The same codec omits Ghost color fields; preserving unrelated incoming wire fields does not establish per-form Ghost color support. That work remains open. Complete native CLI packets use bounded POST requests and retain their original request identity without automatic mutation replay.

**Responsiveness is measured separately.** V259's bounded member bootstrap is included, but the actual native portrait-input probe remains incomplete/failed. Semantic CLI operation duration and cold room initialization cannot establish player click latency or a universal 0–1 ms guarantee.

### V261 edited household, save and cold load

V261 now completes 30 real Alien/Vampire eyebrow, skin-detail and earring selections across all five household members, including repeated Alien → Vampire → Alien and member revisits. Complete comparisons retain the other 185 internal records. Native acceptance verifies all five exact outputs without root memory writes or faults, and all 40 Live appearances match before explicit disposition. The edited household survives a normal save, normal exit and same-candidate cold reload: all 40 native appearances remain exact before and after simulation advances, and all 155 named looks are admitted from saved metadata without native restore or draft resumption. This is scoped persistence proof, not a full release qualification.

The separate native portrait-input probe remains failed/incomplete: three selections completed with observer-contaminated 21–23 second timings; the fourth accepted window message did not select the target Sim. A metadata query measurement or successful typed command does not close that responsiveness gate.

### V263 normal entry and saved-name upgrades

V263 admits the reviewed V261 saved named looks without native restoration. The matching game retains all 40 native appearances and 155 exact named looks. Full CAS opens without manual research arming and preserves all 195 captured internal records; returning to Live preserves all 40 before explicit disposition. After review, the native scope retires, and a second same-process entry creates a fresh scope with every captured field unchanged. Saved files remain unchanged. This is same-household lifecycle proof, not every requested form/category/edit route or production readiness.

Active CAS RPCs reuse the export bound to the authenticated loaded DLL instead of hashing disk inputs on each heartbeat. That change is code-level removal of repeated I/O, not measured end-to-end player latency. Initial preparation also performed a game-thread command exceeding 35 seconds in this five-member fixture; profile that separately from native menu input. Mixed/new CAS, other households, all editing categories and Tray/Gallery remain unqualified.

### V263 quiet member presentation

A quiet V263 pass verifies actual background portrait switches from member one to five and back, with no semantic claims during each settling interval. EA link/copy controls become ready 1,066 and 1,166 ms after CASSetSimInfo notification. All 195 fields and saved files remain unchanged, desktop focus stays fixed, and idle setup frames stop. Click-to-notification time is not measured. These samples do not form an A/B comparison with the earlier contaminated 21–23 second observations, and they do not meet the responsiveness goal.

### Earlier test history

The V253 equipped-category qualification covered five household members and a return to the first, publishing complete native thumbnail views without unresolved slots. Its recorded same-member publication maximum was 10 ms and native binding maximum 5 ms. Cold/member changes were slower; this is not a 0–1 ms end-to-end claim.

A first real Alien → Vampire → Alien run read back distinct eyebrow, skin-detail and earring edits but failed its strict comparison because Human genetic data changed. Forensics found the updated physique already present in that Human's own scalar data, and the updated hairstyle already present in its ordinary outfits. Other genetic root chunks, other part rows and unknown fields remained identical. This supports genetic-cache reconciliation, not a demonstrated Alien-to-Human appearance merge. Controlled initialization qualification remains open; the comparison was not weakened.

The second household member then passed six actual Alien/Vampire category edits and three repeated form visits. All 193 other retained appearance records and all 20 save/backup files remained unchanged. This covers three categories on that member, not the full release matrix.

Members three and four also passed their six selections and repeated Alien/Vampire visits. The later fifth-member handoff nevertheless changed member four's Alien outfits and genetics after its earlier export. The added eyebrow/skin-detail parts match member four's own approved choices, and its genetic physique then matches its already stored scalar physique. This is consistent with delayed outgoing-model synchronization; it does not prove a cross-member merge. The controlled follow-up then explicitly flushed member five while still unlinked: all 39 of its complete records remained identical after leaving it. This qualifies that one settled handoff. It does not convert the earlier failed baseline into a pass or qualify the whole edited CAS/Live/save/Tray matrix. No CAS acceptance or save was sent.

A separate Bald eyebrow swatch still returned a different native swatch. CAS acceptance and saving were withheld for these tests.

Counts such as 195 retained internal records are useful audit coverage, but do not prove 195 real forms or successful editing. Release requires visually distinct actual forms, all supported categories, all household members, CAS/Live/MCCC/F11 routes, normal save/cold-load and Tray/Gallery round trips.

**Trace the work:** [PR #8](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/pull/8) · [shared-Human requirements](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/docs/CAS_SHARED_HUMAN_REQUIREMENTS.md) · [open issues](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues)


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
