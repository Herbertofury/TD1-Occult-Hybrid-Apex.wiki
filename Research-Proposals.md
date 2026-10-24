[← Home](Home) · [Tools & References](Tools-and-References) · [Roadmap](Roadmap-and-Verification)

# ✧ Research Proposals
**October 14, 2026 · owner-approved priorities: shared content index and trustworthy slider inspector.** These extend the agreed product requirements with proposed implementation approaches. No code adoption, runtime speedup or completed fix is claimed.

## 1. A slider inspector that explains the real data
**Suggestion:** show a friendly slider control with an expandable raw modifier view, source package, form ownership and saved/current values.

**Why:** the appearance tutorial documents face/body modifier records and paired positive/negative modifiers rather than a universal signed scalar. A displayed slider number can be misleading if Apex collapses that relationship incorrectly. [Author tutorial](https://thesims4moddersreference.org/tutorials/modifying-sim-appearances/)

**Implementation hypothesis:** resolve modifier IDs through installed resources and known pair mappings. Keep raw values available; expose an unresolved pair honestly rather than guessing. Do not assume every custom slider follows one mapping.

**Acceptance:** cross zero in both directions; verify raw records, visual result, form switches, Undo/Redo and save/reload. No unintended paired modifier left behind.

## 2. One shared content index, several useful views
**Suggestion:** a reusable backend index linking resource IDs to EA/CC providers, CAS images, slider definitions and Tray dependencies. F11 queries it instead of independently rescanning packages for every panel. This could also serve Foundry through a versioned interface.

**Evidence:** TS4MM describes a UI-independent core and cached game indexing; the existing Apex toolbox already identifies package-model/reader candidates. These are evaluation leads, not proof of complete compatibility. [TS4MM](https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM) · [Apex toolbox](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/DEVELOPER_TOOLBOX.md)

**Tradeoff:** index invalidation is critical. Key caches by game build, pack set, resource identity and content generation; reconcile missed file events and changed packages. Prefer staged queries and incremental updates, with progress/cancellation, over freezing the render thread.

**Acceptance:** cold/warm comparison, renamed/changed/removed packages, duplicate providers, game updates and large libraries. Query results must be identical to a correct full rebuild.

## 3. Conflicts with explanations, not a wall of red warnings
**Suggestion:** separate exact duplicates, intentional overrides, unresolved collisions and reproduced harmful conflicts. Show affected feature, provider chain, payload difference and confidence.

**Evidence:** resource-key collision tools exist, and TS4MM documents duplicate-content handling. A collision detector is not proof of every runtime script interaction. [Small conflict finder](https://github.com/mulieris/sims4-mod-conflicts) · [TS4MM](https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM)

**Guardrail:** do not equate a newer filename/date with the right mod, automatically remove resources, or blame the last traceback module without corroboration. Read-only diagnostics first; any repair needs a preview, explicit scope and rollback.

**Acceptance:** identical content in different compression, benign override, known harmful pair, unreadable package and clean control profile. Validate actual precedence before declaring a winner.

## 4. Separate authentic thumbnails from live 3D preview
**Suggestion:** distinct tested paths for catalog thumbnails, Tray portraits and the rendered Sim. Resolve exact item/swatch identity for each image; preserve camera/lighting/form context for 3D comparisons.

**Why:** a useful Tray parser need not solve thumbnail rendering. TS4MM explicitly lists unrendered Tray thumbnails and incomplete coverage for some lot/room dependency counts. Do not assume a ready-made library meets our visual target. [Project limitations](https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM)

**Candidate references:** [Sims4Tools](https://github.com/s4ptacle/Sims4Tools), [TS4SimRipper](https://github.com/CmarNYC-Tools/TS4SimRipper), and the owner-selected [Tray Importer](https://luniversims.fr/files/file/73-sims-4-tray-importer/). Review license and current format support before reuse.

**Acceptance:** a golden fixture set of EA/CC items, multiple swatches, skin details, custom/missing thumbnails and hybrid portraits. A pretty but wrong thumbnail fails. A thumbnail cache must never become authoritative appearance data.

## Proposed order
1. Reproduce the missing value/image defects with a small fixture collection.
2. Implement trustworthy resource/provider identity and slider inspection.
3. Feed the same verified data into thumbnails, Tray dependencies and conflict explanations.
4. Polish CAS-room presentation while preserving the measured performance and safety gates.

The owner approved the shared content index and trustworthy slider inspector on October 14, 2026, explicitly requiring no repeated scans. These are implementation priorities; completion still requires code and test evidence. Other proposals remain recommendations. This approval does not restart paused testing.


## Approved requirement: no redundant scans

- One reusable indexing backend owns discovery, package parsing and invalidation. F11, Tray browsing, thumbnails, slider identities and conflict diagnostics consume the same versioned snapshots. Keep the interface reusable by Foundry and other tools.
- Persist the index across launches. Opening or switching panels must not enumerate, hash, decompress or reparse the whole Mods/CC collection. Cache decoded thumbnails separately from authoritative resource identity.
- Coalesce concurrent requests for the same work. Coordinate writers across clients so Apex and Foundry cannot start duplicate indexing jobs.
- Process additions, edits, removals and renames incrementally. Invalidate affected dependencies and derived results rather than unrelated cached data.
- Filesystem events are hints, not infallible truth. Recover missed events, overflow, interrupted writes and offline edits through bounded reconciliation. Timestamp/size alone is not proof of identical content.
- Cold build, incompatible schema/game update, damaged index or explicit repair can require broader validation. Explain the reason, reuse valid records and support cancellation/resume. No silent rebuild on each UI visit.
- Publish snapshots atomically. Keep the last consistent snapshot with clear freshness status while updating. Never label stale values current or unreadable packages conflict-free.
- Keep disk work and parsing off render/simulation paths. Live Sim mutations retain correct game-thread transaction and undo safety.

### Required evidence
- Count enumerations, package opens, bytes read, parses/decompressions, cache hits, invalidations and coalesced jobs. Measure UI latency, frame times, startup time, memory and disk-cache growth.
- Warm unchanged launch and repeated panel switching: zero full package-content rescans and no duplicate whole-library discovery jobs. Report necessary freshness checks separately from parsing.
- One changed package only reparses that package and refreshes affected dependents. Unchanged packages are reused.
- Concurrent Apex/Foundry requests share completed or in-flight work. Crash/restart and watcher overflow preserve correctness without endless rebuild loops.
- Incremental results match a clean rebuild across additions, removals, renames, same-size edits, duplicate providers, interrupted copies, patch changes and large libraries.
- Compare baseline and candidate with identical settings. No missing content, arbitrary library caps, fidelity loss or compatibility regression to manufacture speedups.

## Dynamic CAS → Apex: community evidence and merge safeguards

Research captured 21 October 2026. Published as a research addendum on 22 October 2026. Research only: no Sims runtime tests were restarted, no fixes are claimed, and no third-party source code was adopted during this review.

### Evidence and current baseline

Reviewed the [Dynamic CAS Companion comments](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/comments), including all 122 rendered comment/reply entries and expanded “Read more” sections. A deleted entry cannot be recovered or interpreted. The public listing attributes the project to maru. Comment claims are not automatically confirmed defects in Apex.

The latest listed file was [9253317, uploaded 19 October 2026](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/files/9253317), for game 1.128.90. Its file page explicitly had no changelog. Therefore an older author's promise to fix something is not proof the current file still has the issue, nor proof the fix shipped.

The [current description](https://www.curseforge.com/sims4/mods/dynamic-cas-columns) already documents Ctrl+Shift+2 layout reset, up/down catalog navigation, P playback toggle, saved layouts, hidden-item management and an Alpha CC background warning. Preserve and verify those features; do not present them as newly invented requests. The [license page](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/license) displays Creative Commons Attribution 4.0 International. Preserve attribution and exact provenance; review individual bundled components before adopting code/resources.

### 24 October 2026: newest community feedback delta

**Scope:** the [official comments](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/comments) advertised 155 entries at **20:09:37 UTC on 24 October 2026**. This refresh reviewed only the **10 newest rendered top-level threads and visible replies**. Times below are the site's relative labels at that capture, not exact posting times. The historical 21 October review remains intact; no Apex defect or runtime pass is established.

The listing linked [file 9311338](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/files/9311338), labelled 24 October 2026. Its binary and file-page changelog were not inspected or installed. The [official description](https://www.curseforge.com/sims4/mods/dynamic-cas-columns), read at 20:12:17 UTC, supplies the dated release claim below. Commenters' exact installed artifacts remain unverified.

- **Popup/continuous-slider lifetime, unresolved:** jeyelbee1 ("11 hours ago") reports Skin Details swatches closing after selection and the Body Details color slider disappearing during dragging. maru ("8 hours ago") promised a fix that day; no observed confirmation closes it. Extend RA-P08 tests with repeated selections and uninterrupted drags during publication, card reuse and donor decoration, including pointer leave, keyboard opening, focus changes and mid-gesture refresh. Preserve popup/drag ownership, intended item/swatch and final appearance. This does not establish V320's guards as the cause.
- **Naming shortcuts, documented shipped-change claim:** Zasz_ ("21 hours ago") reports C taking screenshots and W switching household members while naming outfits. maru ("16 hours ago") promised the next update; the description's **24 October** notes say naming now disables shortcuts. No reporter confirmation or Apex verification was observed. Qualify C/W/P/arrows during editing, commit/cancel and focus loss, with shortcuts restored only after editing ends.
- **Current Outfit navigation, author-only fix claim:** cerulyn ("10 hours ago") reports item clicks no longer opening their category. maru ("2 hours ago") says a suspected cause was fixed in the new upload and asks for retesting. Reporter confirmation is absent. Verify exact category/item/swatch navigation.
- **Skin Details lag, one user-confirmed improvement:** cheshire_simms ("5 hours ago") reports lag/stuck subfilters with and without other mods. After maru's "2 hours ago" reply, the reporter's "31 minutes ago" reply says the new upload works. Keep that sequence as a first-use/steady-state regression case with content and gesture checks. It does not qualify general performance or resolve Apex's current catalog bottleneck.
- **Accessories, unresolved:** sabirah ("4 hours ago") reports missing entries/categories after updating. maru ("2 hours ago") requests exact categories and a screenshot. Reproduction remains insufficient; distinguish filtering, navigation and absent content before diagnosing deletion or an Apex regression.

**Next step:** compare these claims and cases against **Apex's exact bundled donor version/resources and current merge patches**. Do not blindly import the latest upstream package or overwrite Apex-specific adaptations. Add remaining cases to the existing approved qualification workflow; no code/game changes or paused-test restart are authorized by this research update. Performance Research r4 remains unchanged.


### Priority 0: protect saved outfits and occult state

#### CAS-01 — Incomplete removal of the nine-outfit limit

Evidence: user_fd9c3r8ghx0llw01 reported a full-list error with no visible outfits six days before capture. Suzuli_x reported a nine-outfit error while only one outfit was visible five days before capture. The author acknowledged a leftover testing limit and later said its removal was incomplete. Another report could not see outfits even between two young-adult Sims. Separately, the author explained legitimate filtering by Sim type.

Status: author-acknowledged historical defect; current-file resolution unverified. Do not collapse invisible filtered records, unsuccessful writes and count-limit failures into one diagnosis.

Apex proposal:
- No testing cap in the shipping persistence path. Count committed records, not stale counters or a filtered view.
- Atomic outfit saves, validated read-back, stable record IDs, clear success/failure state and recovery of interrupted writes where possible.
- Explicit total/compatible/filtered counts and an explanation of why a saved outfit is hidden.
- Key ownership by Sim/form context and outfit category/slot. Never infer occult-form ownership from whichever form is currently rendered.

Acceptance when testing is authorized: 0/1/8/9/10/100+ outfits; delete and resave; rename; interrupted write; upgrade/migration; adults/children/pets; two Sims of the same age; hybrid forms; clothing-only/makeup-only/hair-only application; undo; save/reload/restart. Preserve all unselected outfit slots and secondary forms. This extends existing Apex R001/R002/R004/R005, not a replacement for them.

#### CAS-02 — Persistent preferences and lossless identity

Evidence: a user asked whether hidden/favorite state survives restart; the author said it should. This is not yet a reproduced persistence failure. Shared settings examples contain long numeric resource IDs, while reinstalling did not reset off-screen layouts for multiple users.

Apex proposal: versioned, idempotent migration of DCC layout/history/favorites/hidden state into Apex; preserve the old file and unknown keys; never equate reinstall with a settings reset. Keep resource identities lossless, using a 64-bit-capable representation or decimal/hex strings across JSON/JavaScript boundaries rather than unsafe numeric coercion. This precision risk is a design safeguard, not an established cause of the reported bugs.

Acceptance: exact round-trip of IDs above JavaScript's safe-integer range, missing/reinstalled CC, duplicate providers, renamed packages, restart, partial migration failure and rollback. “Reset layout” must not erase favorites, history, hidden items or unrelated UserSetting.ini entries. Do not adopt commenters' broad settings-deletion workaround as product behavior.

### Priority 1: compatibility and reliable navigation

#### CAS-03 — Detect actual resource conflicts, not mod-name stereotypes

Evidence: users isolated eyebrow-slider and CASQuickFind conflicts. Current documentation lists column-changing mods and Color Sliders' eyebrow package as conflicts, while listing base Color Sliders and More Traits as compatible. An older author reply also identified the More CAS Columns add-on as unnecessary/incompatible. Dsketch Pink UI was isolated by a user with empty head-category panels; other users reported different results with font/recolor variants. Early Color Sliders and More Traits comments contradict one another.

Apex proposal: a single first-party CAS UI implementation with module feature flags, rather than independent overlapping override packages. Index exact GFX/UI resource IDs, payload hashes, versions and winning providers. Explain which feature loses ownership. Do not label every color/texture replacement safe or every font package broken solely by its name. Offer a non-destructive compatibility diagnostic, not automatic removal or load-order renaming.

Acceptance: clean Apex; old DCC + Apex; duplicate DCC versions; More CAS Columns and its add-ons; base Color Sliders versus eyebrow package; CASQuickFind; named recolor/font variants; More Traits; Tidy CAS; HIDE CAS UI. Test head categories separately from body categories and separate package versions. Empty results must distinguish truly empty filters from failed initialization, resource conflict or unavailable data. Capture lastUIException/lastException evidence with consent and redact private paths where appropriate.

#### CAS-04 — Off-screen controls, panel overlap and initialization

Evidence: multiple users lost the resize handle beyond the viewport and reinstalling did not help. Reports also place the three side-panel icons over back buttons in traits, likes/dislikes, gender, orientation and boundaries panels. The author acknowledged overlap work and suspected initialization when History/Current Outfit tabs were missing.

Current status: reset shortcut is documented now; some newer overlap and missing-tab reports remain useful regression fixtures, not proof they affect the current file.

Apex proposal: clamp layout against the actual viewport and UI scale; keep a reachable reset command; recompute bounds after resolution/DPI/window-mode changes; give contextual menus input priority; suspend or reposition custom controls while native subpanels are active. Initialize once per valid CAS lifecycle, dispose listeners cleanly and expose failed initialization rather than silently omitting tabs. Feature-level toggles should share the same UI owner and data services.

Acceptance: 2–6 columns, 50–100% thumbnails, accessibility scale extremes, narrow windows, resolution changes, repeated CAS entry/exit, head/body transitions, nested menus, swatch popups, focus changes and missing initialization dependencies. A layout reset preserves user content preferences.

#### CAS-05 — Alpha CC transparency and background customization

Evidence: a user reported selected Alpha hair rendering incorrectly with DCC; the author suspected the background feature and advised disabling it. The current description explicitly warns that transparent Alpha CC parts may disappear while that feature is enabled.

Status: current documented limitation; exact rendering cause and Apex behavior not reproduced here.

Apex proposal: isolate optional background rendering from Sim material/render ownership. Preserve Alpha CC transparency and draw order; provide a clear reversible background-off fallback. Do not “repair” the hairstyle/CASP or overwrite form appearance to fix a renderer problem.

Acceptance: Alpha hair, eyelashes and transparent clothing; multiple backgrounds; rotate/zoom; human/occult forms; background off/on/off; saved background restoration; reference screenshots under the same lighting. Diagnose render-only disappearance separately from missing catalog entries or persistent CAS-part loss.

#### CAS-06 — Eyebrow thumbnails and selected-item identity

Evidence: user_xt4qql1y7vtevh4o described a regression eight days before capture: eyebrow thumbnails disappeared again, and selecting the eyebrow on the Sim no longer highlighted its catalog entry. The author promised another alignment fix. This is distinct from the separately reported eyebrow-slider package conflict. Current-file resolution is unverified.

Apex proposal: maintain exact item/swatch/category selection identity across grid reflow, filters, thumbnail size and history/current-outfit navigation. Test eyebrow and other close-up categories separately; a visible but wrong thumbnail or highlighted item is a failure, not a cosmetic pass. Preserve the existing authentic-thumbnail research contract.

### Priority 2: useful workflow improvements

- **Current Outfit freshness:** the author describes clicking the icon to refresh after switching outfit category. Prefer event-driven refresh using Sim/form/category/slot generation IDs. Discard stale asynchronous results. Reuse the shared index and cached thumbnails, not another content scan.
- **Exact outfit-slot copying:** Simterior explicitly requested individual slots, not whole categories. A reply about category checkboxes does not satisfy that request. Preview source, destinations and affected CAS categories, with undo and protection of unrelated forms/slots.
- **Filename search, missing dependencies and cleanup export:** several users want CC filename search, a hidden-item cleanup list and broken-content reporting. Route all three through the already approved shared persistent content index. Show provider ambiguity and confidence; one package can own multiple items. Export a review list, not silent in-game file deletion. Any later cleanup should be explicit, reversible and performed safely outside active file use.
- **Favorites and organization:** add visible favorite/hidden badges and optional category/subcategory browsing. Distinguish user-hidden catalog entries from EA reward/debug locks. The author currently recommends a separate unlocker rather than claiming DCC unlocks rewards. Keep masculine/feminine preference filters separate from eligibility or occult ownership.
- **Keyboard and playback consistency:** P is documented and one user said it avoided the mouse-button pose-transition problem. Another reported fast-forward-like motion on resume with a controlled-position mod. Compare button and key paths, focus/text-entry guards and resumed animation time; do not blame PC performance without evidence. Arrow scrolling is already documented, so item-by-item preview navigation would need a distinct specification.
- **Screenshot-friendly controls:** preserve the documented HIDE CAS UI compatibility and provide a discoverable way to hide custom overlays without losing state.

### Reports not established as causal bugs

A loading-screen freeze with lost unsaved progress has no logs or isolated reproduction in the thread. Treat its severity seriously, but do not claim DCC caused it or that its CAS-only scope proves it impossible. The comments about AI authorship likewise are not evidence of a specific security defect. Use reproducible builds, provenance and actual tests to establish trust.

### Fit with the existing Apex research plan

This work reinforces the existing shared-index/no-redundant-scans contract, authentic thumbnail identity, explainable conflicts and protected occult-form persistence. It must not create a separate CAS scanner, redefine a thumbnail as authoritative Sim state, or convert a UI cache into a saved-form baseline.

Suggested order when implementation/testing is authorized:
1. Persistence/identity/migration and the existing release-blocking occult regressions.
2. One CAS UI resource owner, diagnostics, robust initialization and reachable controls.
3. Alpha-background rendering, selection/highlight and category-specific regressions.
4. Shared-index search/export and exact scoped outfit workflows.
5. Optional organization and cosmetic polish, with measured frame/startup/memory and equivalent-work baselines.

References: [Apex regression ledger](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/USER_REPORTED_REGRESSIONS.md), [execution handoff](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/CODEX_APEX_COMPLETE_EXECUTION_HANDOFF.md), [toolbox and provenance rules](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/DEVELOPER_TOOLBOX.md). This addendum records evidence and proposed acceptance checks. It is not a completed implementation, compatibility certification or authorization to resume paused tests.
