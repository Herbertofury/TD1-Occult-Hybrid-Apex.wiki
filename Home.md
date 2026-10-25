# ✦ APEX

<!-- apex-current-catalog-20261025 -->
**Current measured build — V338, October 25: performance remains unfinished.** Body → Tattoos → Hair still produces an actual 692.19 ms maximum frame in a 60-second run; p99 is 19.83 ms, with 18 frames above 33.33 ms. The separate quiet 30-second grid has p99 14.51 ms and maximum 20.74 ms. Own compilation was stopped during both captures. There is no matched unmodified-game baseline or universal hitch-free claim.

**The finer trace narrows the work.** An explicit bounded diagnostic completes 55 real card draws with no errors; the maximum synchronous draw is 6 ms. Context-menu work reaches 4 ms, state 3 ms and favorites 2 ms. Those inclusive diagnostic measurements do not explain the whole-frame stall. Earlier UI-thread CPU stacks lead into native renderer snapshot allocation/free work; exact native call counts and cost are the next test, rather than treating sample weights as allocation counts.

**Live status is lighter and measured honestly.** The visible F11 refresh reads fresh identity/household/occult metadata without full appearance, drift or library audits. Actual high-resolution owner samples average 0.29 ms and peak 0.51 ms across 24 successful calls. HTTP/queue latency remains separate and can reach 211 ms. Raw flags 65 are retained separately from all six tracker memberships (mask 126) and the one stored Human. No synthetic membership mask grants mutation authority.

**The next native build, V339, is built and not yet runtime-qualified.** All 24 native targets pass. Its retained worker notification removes the deliberate idle 120/250 ms dispatch sleep; every queue producer signals, bursts drain without lost notifications, and failure keeps a bounded fallback. Native HTTP now completes at the declared Content-Length rather than waiting for Python to close TCP. Optional renderer profiling is scope-bound, defaults uninstalled, forwards original arguments/returns/exceptions, and restores owned native entries at timeout. It does not retain/substitute pages or claim an optimization gain. V340's immutable native F11 mailbox is being developed separately.

**Another major blocker is confirmed:** five unchanged members still cost 5.54 s average to observe, 4.34 s to prepare and 12.23 s to commit, with a 13.22 s maximum commit on the game owner. Repeated complete-bank validation/storage multiplies the work. The implementation task is an owner continuation plus immutable worker I/O, retaining every CAS journal barrier, complete-field check and non-replay fence. The existing experimental Live-switch worker cannot be dropped into CAS unchanged.

**Preservation passes for this no-edit workload.** Cold load, full CAS and the category run retain 40 native appearances, 155 named looks and every compared field in 195 owners across five Sims. Normal CAS return and all five no-edit dispositions retain them again; all 21 save/backup files remain unchanged. The 12-column catalog remains compact beside the fully visible Sim; donor panels/sliders/favorites/hide and Apex column/card controls remain. No appearance edit or save was submitted. Edited-category/link-copy/MCCC/phone/F11/save/Tray/Gallery and actual-save release gates stay open.

Evidence: [V338 timing and preservation report](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_TIMING_AND_DISPLAY_V338.json). Follow [Active Player Checklist](Active-Player-Checklist) for remaining player-visible work; fixture counts and no-edit record comparisons are not release certification.
<!-- /apex-current-catalog-20261025 -->

### Occult freedom. CAS precision. One beautiful control center.

Apex is a Sims 4 hybrid-occult project combining stable forms, a polished F11 Live CAS Studio, exact appearance copying, visual history, and integrated Tray/CC inspection.

> **Development wiki · updated October 25, 2026**
> This wiki describes the product contract and evidence needed to ship it. A documented feature is not automatically implemented or validated. The repository contains recovered implementation and ongoing work; current-game release proof remains required.

## Inside the mod

**[Active Player Checklist](Active-Player-Checklist)** — the current execution order: remove the measured CPU/UI stalls, retain and finish the literal Dynamic CAS features, then complete independent-edit/save/Tray and compatibility gates. Unproved work stays unchecked.

**[How Apex Works](How-Apex-Works)** — appearance ownership, native CAS fixes, packages/scripts/DLL responsibilities, linking/copying and what still fails.

**[CAS & Content Search](CAS-and-Content-Search)** — filenames and readable names, creator hints, swatch families, typo search, keyboard navigation and measured worker timings.

**[Dynamic CAS Companion Merge](Dynamic-CAS-Companion-Merge)** — read-only donor audit, every identified convenience, which implementation to retain, compatibility and integration gates.

> **Current development check · V335:** Compact layout, CC search and scoped five-Sim preservation pass. Actual responsiveness still fails; the native listener/removal work above remains under qualification. Actual-save readiness is open. See the [Active Player Checklist](Active-Player-Checklist).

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
