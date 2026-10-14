[← Home](Home) · [Roadmap](Roadmap-and-Verification) · [References](Tools-and-References)

# ✦ Live CAS & Tray Studio
> **Required product experience.** This is a design and acceptance guide; current-game validation is still required. Owner-reported missing thumbnails and slider/conflict displays remain open.

## One familiar room, more control
F11 should match the actual game CAS room in visual quality and interaction: faithful Sim/form rendering, camera rotation and zoom, lighting and background, crisp catalog images, familiar categories, swatches and responsive input. Apex adds safe form switching, precise values, dependency inspection and history. A debug panel is not the finished experience.

## Browse → inspect → preview → apply → verify
| Step | Required behavior |
|---|---|
| Browse | Search households, individual Sims, lots and rooms; filter and sort without silently omitting items |
| Inspect | Expand household members; identify occult memberships, stored forms, outfits, categories and dependencies |
| Preview | Choose source and destination Sim/form; show exactly which fields will change |
| Apply | Copy the selected scope on the game thread, with validation and rollback |
| Verify | Check resulting appearance, form ownership, save/reload and Undo/Redo |

Tray data may not contain every runtime property. Missing or unsupported data must be labelled, never invented. Appearance-only copy must not silently replace identity, relationships or occult progression.

## Exact CC inspection
The target is Sims 4 Tray Importer-quality insight integrated into Apex. Each resolved dependency should expose its name, resource key, exact installed package path and source. Track per-Sim/outfit/form references where available, plus build/buy dependencies for lots and rooms.

Distinguish **EA content · installed CC · missing CC · missing pack · intentional override · conflicting provider · unresolved**. Filenames alone cannot prove usage. Include reveal-in-folder, copy-details and supported Sims 4 Studio opening. Never automatically delete a dependency.

## Real CAS pictures
- Correct EA/CC CAS thumbnail and swatch identity, including skin details and hidden categories.
- Handle custom thumbnails, decoding, overrides and update-driven invalidation.
- An unavailable image needs a clear state or faithful supported preview, not an unrelated image labelled as real.
- Keep thumbnails separate from live 3D Sim preview; a catalog picture does not prove the rendered Sim matches.

## Sliders and conflicts
Show actual numeric mod slider values for the selected Sim/form and relevant outfit/part, including face/body modifiers and color controls. Show provider identity, known range/default, effective versus saved/pending values, and freshness. Unknown is not zero. Preserve precision and custom ranges.

Conflict details need affected resources/features, providers, evidence, severity and safe next steps. Distinguish an overlap from a confirmed malfunction. Do not promise detection of every script interaction.

## Copy modes and history
Preserve the existing exact ColorState contract: base swatch, Hue, Saturation, Brightness/Value and Opacity. Support explicit Part+Color, Part-only, Color-only and base-swatch modes when valid. History must retain Sim/form/outfit ownership, preview/diff, Undo/Redo and safe restoration.

## Proof before completion
- Mixed EA/CC multi-Sim households, occult forms, lots/rooms and missing dependencies.
- Correct image-to-item/swatch mapping and accurate slider values across context changes.
- Form switching, travel and save/reload without unrelated changes.
- Matched screenshots and interaction tests against game CAS at supported display scales.
- Measured cold/warm opening, large-library scrolling/indexing, memory and gameplay frame times. Incremental work and bounded image caches, without limiting catalog content.

**Source of truth:** [Issue #6](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/6) · [Slider/conflict checklist](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/7#issuecomment-6175501199) · [Live CAS specification](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/APEX_LIVE_CAS_STUDIO.md) · [Color specification](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/APEX_COLOR_STUDIO.md)
