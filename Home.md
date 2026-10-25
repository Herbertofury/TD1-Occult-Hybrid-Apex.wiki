# ✦ APEX

<!-- apex-current-catalog-20261024 -->
**Current qualification — V332, October 24:** the compact catalog renders twelve columns beside a fully visible Sim. Count changes fit smaller cards inside that footprint. Apex retains its column and card controls plus the Dynamic CAS panels, sliders, favorites and hiding. Selection supports a complete custom four-sided border.

**Responsiveness still fails.** The latest 45-second real-action capture contains 5,422 frames without lost-event warnings: median 6.89 ms, p99 41.91 ms, maximum 239.13 ms, with 137 frames above 33.33 ms. Attachment reaches 42 ms and drawing 58 ms. This includes CLI observations and has no matched unmodified-game baseline; it does not establish an FPS improvement. Explicit catalog-only observations now avoid full appearance inventories, while appearance/form/save operations retain their complete checks.

Three exact native libraries now carry the guarded listener-membership adapter. An actual-card diagnostic exposed an error in its own static singleton/map lookup, so a null diagnostic is **not proof that a listener is absent or that the optimization is active**. The next pass copies the game's exact native lookup operands and reports explicit presence/reason fields. A separate fast path targets redundant, non-dispatching listener-removal misses; positive removals, dispatch queues, alias exposure and uncertain cases retain the native path. Both changes require new actual-game measurements.

**CC search is now grounded in the active installed library.** The immutable metadata snapshot covers 904 packages, 542,860 CAS parts, 3,917 CC parts and 111 CC Hair resources. All 2,575 older version-42/43 resources were independently checked against the installed full parser. Existing rows, source provenance, creator/provider records and usage identities are retained. No package is renamed, no visual assets are exported, and no runtime network/background indexing service is added. Actual CAS filters a CC name to two eligible cards, a no-match to zero, and clearing restores all 436 current Hair entries.

**Preservation passes remain scoped.** All five saved Sims cold-load with 40 complete native appearances and 155 named looks intact. Normal full-CAS entry and the catalog/search tests retain all 195 independent native/named/active records; all 21 save/backup files remain unchanged. The preceding actual Alien → Vampire dark form → Alien round trip also retains all 195 records. This does not certify every edited category, member, MCCC/phone/F11 route, link/copy, native Tray/Gallery import/export, animation or actual-save release.
<!-- /apex-current-catalog-20261024 -->

### Occult freedom. CAS precision. One beautiful control center.

Apex is a Sims 4 hybrid-occult project combining stable forms, a polished F11 Live CAS Studio, exact appearance copying, visual history, and integrated Tray/CC inspection.

> **Development wiki · updated October 24, 2026**
> This wiki describes the product contract and evidence needed to ship it. A documented feature is not automatically implemented or validated. The repository contains recovered implementation and ongoing work; current-game release proof remains required.

## Inside the mod

**[Active Player Checklist](Active-Player-Checklist)** — the current execution order: remove the measured CPU/UI stalls, retain and finish the literal Dynamic CAS features, then complete independent-edit/save/Tray and compatibility gates. Unproved work stays unchecked.

**[How Apex Works](How-Apex-Works)** — appearance ownership, native CAS fixes, packages/scripts/DLL responsibilities, linking/copying and what still fails.

**[CAS & Content Search](CAS-and-Content-Search)** — filenames and readable names, creator hints, swatch families, typo search, keyboard navigation and measured worker timings.

**[Dynamic CAS Companion Merge](Dynamic-CAS-Companion-Merge)** — read-only donor audit, every identified convenience, which implementation to retain, compatibility and integration gates.

> **Current development check · V332:** Compact layout, CC search and scoped five-Sim preservation pass. Actual responsiveness still fails; the native listener/removal work above remains under qualification. Actual-save readiness is open. See the [Active Player Checklist](Active-Player-Checklist).

## Explore Apex

| Studio | What you will find |
|---|---|
| **[Live CAS & Tray](Live-CAS-and-Tray)** | Game-quality F11, every Tray item, exact CC dependencies, real thumbnails and form-aware copying |
| **[Occult Forms & Safety](Occult-Forms-and-Safety)** | Independent forms, special occult states, safe mutations and recovery |
| **[Roadmap & Verification](Roadmap-and-Verification)** | Open work, reported defects and concrete acceptance gates |
| **[Tools & References](Tools-and-References)** | Direct links to existing baselines, development tools and community candidates |
| **[Research Proposals](Research-Proposals)** | Evidence-backed improvement ideas awaiting product agreement |

## The experience we are building

**Create freely.** F11 should match the actual game CAS room in visual and interaction quality, enhanced by better browsing, exact values, safe copying and diagnostics.

**Keep every form yours.** Human and occult appearances must remain independently editable and survive switching, CAS, travel and save/reload. Special states need explicit capabilities rather than misleading one-size-fits-all controls.

**Know your content.** See the actual CAS image, item/swatch identity, installed package and dependencies. Understand a slider or conflict without leaving the editor.

**Experiment safely.** Preview a scoped change, see its diff, apply it transactionally, and use Undo/Redo. Preserve unrelated Sims, forms, outfits and custom colors.

**Stay fast.** No hidden polling or constant Sim scans by default. Optimize startup, indexing and frame times without content caps, fidelity reduction or compatibility regression.

## Start here

- **Following development?** Start with [Roadmap & Verification](Roadmap-and-Verification), then [open issues](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues).
- **Implementing?** Read the [complete execution handoff](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/CODEX_APEX_COMPLETE_EXECUTION_HANDOFF.md) and [regression ledger](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/USER_REPORTED_REGRESSIONS.md).
- **Evaluating a build?** Use an isolated test profile and backed-up saves. Record exact game version, packs, artifact hashes and test evidence. Do not infer release readiness from this wiki.

## Continuing product workstreams (October 14 backlog)

1. Full Tray browser: individual Sims, their occult forms, exact CC usage and copying to current/other Sims.
2. Fix EA/CC catalog images so real CAS thumbnails and correct swatches appear.
3. Display actual mod slider values and useful, evidence-based conflicts in F11.
4. Make F11 feel like the game CAS room with Apex enhancements.

Tracked in [Live CAS #6](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/6) and [slider/conflict requirements](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/7#issuecomment-6175501199). These remain open requirements, not completed fixes.

---
**Project sources:** [Repository](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex) · [Engineering docs](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/tree/main/docs) · [Source wiki mirror](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/tree/main/wiki)

Before any automated wiki sync, reconcile the source mirror with these live pages; do not overwrite newer live requirements with the older mirror.
