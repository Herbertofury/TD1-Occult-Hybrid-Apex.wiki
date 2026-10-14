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
