# External CAS — owner requirements and completion checklist

**Read this before declaring the external CAS finished.** This checklist captures the owner's requested outcome; unchecked means not yet established end-to-end, even if a prototype or isolated test exists. Reconcile the current branch, active work and later user instructions before changing anything. Keep evidence, failed attempts and prior working checkpoints; do not overwrite the owner's changes.

## Recover the working foundation

- [ ] Inventory and recover the earlier room workspace, real-CC preview, pose playback, color edits, undo/redo and reload from the saved source/evidence checkpoints. Compare against current source before changing it; preserve the last-good version.
- [ ] Restore or rebuild required legitimate local game/CC resources and pose inputs using permitted, authorized sources. Keep creator/game assets and private account or save data out of public source. Ask for supported sign-in if genuinely required.
- [ ] Preserve progress in conflict-aware GitHub checkpoints and retain private evidence where publication is not authorized. Verify exact remote content.

## Full CAS experience

- [ ] Make the standalone room look and feel like the actual in-game CAS: authentic Sim, room, lighting, camera, scale, materials and responsive controls. Compare against actual in-game references rather than a synthetic model alone.
- [ ] Support the full applicable EA and custom-content catalog: body, face, hair, skin, makeup, clothing, shoes, accessories, tattoos, sliders, presets and swatches, across supported ages, species, genders and occult forms. Preserve correct category, item, swatch, mesh, material and ownership identity.
- [ ] Provide responsive search, filters, creator and folder organization, accurate thumbnails, large-collection browsing and explicit missing/incompatible-resource states. Reuse Apex's shared index and existing favorites/outfits rather than silently creating competing stores.
- [ ] Provide the owner's requested history, undo/redo, color editing, independent appearance changes, Reveal in Folder and Open in Sims 4 Studio where applicable. A failed operation must retain the last-good state.
- [ ] Recover and complete pose and animation browsing, actual clip playback, pause, scrubbing, favorites/recent, expressions and rig compatibility; distinguish a real clip from a diagnostic pose or fabricated fixture.
- [ ] Support the owner's hybrid requirements: independently editable human and occult forms, special states, link/unlink/copy as requested, and preservation of unrelated forms, Sims, outfits and custom colors.

## Game, save and delivery

- [ ] Integrate with the standalone Foundry tool and established non-Computer-Use methods when qualified. Coordinate live-game access and report actual start/stop; do not infer a successful mutation from a sent command alone.
- [ ] Implement safe, complete save and Tray/Gallery workflows, including original unknown data and CC references. Verify explicit save, cancel, reload, household and round-trip outcomes on appropriate test copies; preserve the original data.
- [ ] Test real installed game and authorized real CC/pose examples, plus malformed/missing cases and supported configurations. Compare rendered images, rigging, colors, materials and interaction against native CAS; record what is synthetic, actual or untested.
- [ ] Measure startup, browsing, scroll/input latency, memory and rendering under representative large libraries without removing features or losing fidelity. Keep honest failures and baselines.
- [ ] Ship an accessible, tested working build with source, instructions and recovery path; verify the exact published artifacts. Do not call the project complete on fixture-only or partial preview results.

Related: [Apex active checklist](Active-Player-Checklist), [external research](External-Sims-4-Research-%E2%80%90-2026%E2%80%9011), [Foundry](https://github.com/Herbertofury/Sims4Foundry). Last reconciled 2026-11-04; update with exact evidence as work progresses.

## Specific Tray and CAS-image acceptance cases

- [ ] Browse every relevant Tray item, including households, individual Sims, lots and rooms, with explicit handling of incomplete or unavailable files.
- [ ] Show each Sim within a household and each applicable occult form/state; allow the user to select the exact Sim and form rather than treating a household as one appearance.
- [ ] Copy a selected Tray Sim's appearance, outfit or specific occult form to the current Sim or another selected Sim, preserving unrelated forms, outfits and gameplay data. Verify the selected target, preview/diff and the result.
- [ ] Show exactly which installed or missing CC and game resources each Tray item uses, comparable in purpose to Sims 4 Tray Importer; preserve item-to-file identity and make unresolved dependencies explicit.
- [ ] Display actual game CAS images and correct item/swatch identities in the EA/CC library rather than generic stand-ins; test skin details and other categories separately.
- [ ] Verify these paths with real user-authorized Tray and CC examples, including multiple Sims and occult forms, missing CC, cancellation, save/reload and no unintended changes. Keep fabricated fixtures and real-game results distinct.

## Concrete external CAS work items

### Render and edit the Sim
- [ ] Decode and render RLE and LRLE textures used by color-slider CC clothing and other items. Check diffuse, alpha, normal/specular and applicable materials against native references, including missing or malformed resources.
- [ ] Render actual skin tone, facial features, tattoos and skin details, hair, clothing, accessories and occult parts together. Check actual meshes, UVs, normals, weights, morphs, texture composition and correct item/swatch identity; do not substitute a gray mannequin for the owner's Sim.
- [ ] Expose swatches and color sliders plus the requested color wheel and finer numeric controls. Test exact color persistence across outfit/form changes, undo/redo, reload and explicit copy/apply.
- [ ] Support the same applicable face/body presets, sliders, category/part selection and editing available in in-game CAS and Apex. Test individual controls with before/after readback, including unsupported age/species/pack states.

### Pose, animation and room
- [ ] Recover the earlier working pose browser and actual pose playback checkpoint. Browse/search/filter pose packs, select a compatible rig and clip, play/pause/scrub/reset, and preserve the last-good frame for unavailable or incompatible data.
- [ ] Pose and animate the fully dressed Sim, including skin details, hair, clothing and accessories; test reset and undo/redo and compare geometry/poses with an independent reader and real game where possible.
- [ ] Compare the external room, lighting, camera, zoom, orientation and viewport behavior to the real in-game CAS room. Record remaining differences and verify full-Sim visibility and controls at smaller window sizes.

### Apply, save and interoperability
- [ ] List the current loaded household and available in-game Sims; select an exact Sim and form. Apply a chosen external outfit, skin detail or other scoped appearance change in CAS or Live mode, with before/after readback and no changes to other Sims or forms.
- [ ] Create a Sim, save directly to Tray, load it back, and compare every applicable form, outfit, colors and CC reference. Test missing resources, partial failure, cancel and rollback without overwriting an unrelated item.
- [ ] Share saved outfits and favorites with in-game Apex CAS, including changes made on either side; exercise search by folder, folder sort, author filter, history, undo/redo, Reveal in Folder and opening the exact package in Sims 4 Studio.
- [ ] Build the external application in Rust and compare suitable current UI/runtime stacks with the real workload; Tauri is a candidate, not a fixed choice. Test responsiveness and full fidelity before selecting a stack.

## Installed comparison tools requested by the owner

- [ ] Inspect the owner's installed [GameTimeDev Sims 4 Mod Manager](https://s4mm.gametimedev.de/) including its latest/alpha CAS 3D viewer where legitimately available. Record the exact installed version and build, supported formats, visual output, controls, load times, memory and limitations on the same owned game/CC examples used for external CAS. The official site describes thumbnails and CAS/Build-Buy 3D previews; its separate pages may show different beta versions, so verify the installed version and current official release rather than assuming a number.
- [ ] Inspect the installed [Sims 4 Tray Importer by Deevo](https://luniversims.fr/files/file/73-sims-4-tray-importer/) using authorized local Tray examples. Record how it groups households, identifies each Sim and used/missing CC, and imports/exports items; compare exact identities and outputs against our Tray path. The official page lists 1.25.8.2, but confirm the installed and current versions before any update.
- [ ] Agents may update these installed tools if an official update exists, subject to normal safety and permission requirements. Verify vendor, signature, version and update impact; preserve user data and existing functionality. Do not install unrecognized executables or bypass security warnings.
- [ ] Compare our external CAS against both tools on matched real cases: same Sim/CC/Tray data, same hardware, cold/warm load, item discovery, image/mesh/texture correctness, pose and slider behavior, responsiveness, memory, failures and recovery. Preserve their useful features and add the owner's requested real CAS, editing, posing, shared libraries and safe save/apply workflows. The owner's 100x ambition is a target, not a measured result.
- [ ] Study their permitted methods and available source/documentation before writing replacements; do not assume proprietary implementation or game/creator assets are licensed for redistribution. Track exact reused code rights and provenance.
