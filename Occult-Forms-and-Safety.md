[← Home](Home) · [Live CAS](Live-CAS-and-Tray) · [Verification](Roadmap-and-Verification)

# ☾ Occult Forms & Safety
> **Product contract, not a blanket support claim.** Record capabilities against the exact tested game build and installed packs.

## Every appearance has an owner
Apex must distinguish Sim identity, occult membership, saved form appearance, active appearance, outfits and pending edits. Editing one form must not bleed into another. Appearance copying must not silently change progression, relationships or identity.

| Target | Required control | Proof needed |
|---|---|---|
| Human + ordinary occult forms | Select, inspect, edit, copy and preserve supported forms | Switch away/back, CAS round trip, travel and save/reload |
| Hybrid combinations | Explicit form destination and independent appearance ownership | Pairwise and representative multi-occult tests |
| Ghost, PlantSim, scarecrow, reaper and other special states | Clear state-specific controls and CAS editing where supported | Verify actual state model, allowed mutations, lifecycle and persistence |
| Missing packs or patch-sensitive paths | Explain the unavailable operation without corrupting unrelated data | Capability checks and clear error states |

Not every special character or state is implemented by the game as a conventional occult form. Discover and document this rather than forcing all of them through one enum or transition path.

## Safe editing transaction
1. Capture the correct Sim, form, outfit and save/session generation.
2. Validate resources, packs, compatibility and the exact edit scope.
3. Preview a semantic diff and retain recoverable before-state.
4. Apply gameplay changes on the Sims game thread.
5. Verify postconditions, then commit the journal entry. Roll back a failed transaction.

The native render thread is presentation/input only. Stale snapshots must never overwrite newer edits. Black textures or missing thumbnails are not permission to randomize a Sim.

## History, recovery and drift
- **History Studio:** Undo/Redo, jump-to-state, branches, named checkpoints and category-scoped restoration.
- **Saved Forms:** labelled/searchable snapshots with explicit destinations.
- **Post-CAS Commit:** deliberately commit visible edits into the intended stored form.
- **Drift Guard:** user/event-triggered checks; no continuous Sim scans by default.
- **MCCC interoperability:** preserve supported workflows without making MCCC a runtime requirement or taking ownership of unrelated state.

## Troubleshooting checklist
| Symptom | Collect first | Avoid |
|---|---|---|
| Form reverts after CAS | Source/destination form, exact steps, before/after snapshot, game/artifact versions | Repeated broad reset |
| Missing CC or black appearance | Resource identities, installed packages, form/outfit, render versus data result | Deleting saved appearance |
| Slider is absent or zero | Provider and resource IDs, raw/current/saved values, capability state | Treating unknown as zero |
| Conflicts listed | Exact colliding resources, payload difference, effective provider evidence | Removing every overlapping package |

Use a backed-up, isolated test profile for reproduction. Do not post private saves or a complete personal Mods folder publicly; share minimal diagnostic evidence.

## Engineering references
- [Hybrid Core specification](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/APEX_OCCULT_HYBRID_CORE.md)
- [CAS History Studio](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/CAS_HISTORY_STUDIO.md)
- [CAS Unlock Core](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/APEX_CAS_UNLOCK_CORE.md)
- [Historical regression ledger](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/USER_REPORTED_REGRESSIONS.md)
