# Apex — owner requirements and completion checklist

**Start here before each pass and before declaring the mod finished.** This is the owner's outcome checklist; the detailed [Active Player Checklist](Active-Player-Checklist), current reports and latest user instructions remain authoritative for specific evidence and ordering. Unchecked means the complete player-facing outcome is not yet established, even if individual pieces pass.

## Rebuild and performance

- [ ] Preserve the current mod and source; use them as the base. Establish a repeatable base-game baseline, add existing Apex elements incrementally, and isolate and fix hitching before adding the next element. Preserve features, prior evidence and rollback points.
- [ ] Improve actual CAS and Live-mode behavior, including load time, UI responsiveness, input/scroll latency, frame-time tails, freezes, memory and large mod/CC collections. Measure matched workloads against both base game and current implementation; retain raw evidence and failures. Do not equate an offline test or faster cache with a hitch-free game.
- [ ] Use both package and DLL capabilities where justified and compatible. Research existing work before replacement, verify provenance/licensing and do not remove correctness or features for speed.

## Updated Dynamic CAS and UI

- [ ] Integrate **all features from the owner's updated Dynamic CAS package**, not an older donor. Audit exact package/resources and reconcile with current work before merging. Preserve favorites, hide/right-click, panels, history, swatch preview, current outfit, categories, filters, playback, settings, sliders and other donor functionality established by the actual package.
- [ ] Implement smooth integrated edge-drag expand/collapse in the spirit of the owner's SimMattically reference, not a detached button. Use the heart as Favorites control and filter favorites when clicked. Keep the bottom size and column sliders the owner likes.
- [ ] Preserve Apex's requested 2–32 columns and 20–160% card sizes, compact placement, search and readable metadata. Verify every applicable category, window size, scrolling, navigation, selection and native controls without stale or blank content.
- [ ] Implement the actual separate Styled Looks preview/page/variant behavior and test it, not a substitute numbered grid. Preserve other mods' compatibility and diagnose shared resource conflicts.

## Hybrid and occult behavior

- [ ] Support Vampire, Alien, Mermaid, Spellcaster, Werewolf and Fairy combinations where their packs and game capabilities apply; separately account for Ghost, PlantSim, Servo, Reaper, scarecrow and custom/unknown states without forcing temporary or special states into a linked-form model. Test single-occult controls, pairs and representative larger combinations.
- [ ] Provide explicit Add Occult, Remove Occult, Switch Active Form, Select Gameplay/Perk Panel and Repair/Diagnose actions. Removing one identity must not erase another form or its data.
- [ ] Preserve each supported occult's ranks, powers, perks, weaknesses, points, spells, motives and resources, including Spellcaster charge, Werewolf Fury and applicable Vampire, Mermaid, Fairy and Alien state. Keep gameplay-panel selection separate from occult membership.
- [ ] Preserve normal compatible transformation paths: Spellcaster Rite, Mermaidic Kelp, Vampire and Werewolf conversions, and applicable Alien, Fairy and future occult paths. Verify pack/version-specific eligibility rather than removing unrelated tests.
- [ ] Detect and recover stuck, partial or snapping-back transformations without deleting forms. Verify target form, visible appearance, linked identity and selected panel; use a human intermediate only when required for that transition.
- [ ] Keep human and occult appearances independently editable where requested; support safe link, unlink, exact copy and undo without altering unrelated forms, outfits or Sims.
- [ ] Verify household-wide editing, aging, pregnancy/genetics, removal/addition of occult states, missing packs, CC werewolf anatomy, paints, wings/tails and sliders where applicable.
- [ ] Verify CAS accept/cancel, travel, Live, save/cold-load and repeated entry, with exact before/after data and recovery. Do not call temporary snapshots proof of durable preservation.

## Studio, content and integration

- [ ] Complete F11 Live CAS Studio with authentic thumbnails and item/swatch identity, real names/filenames, creators, slider values, conflict information, content search and responsive browsing.
- [ ] Finish shared favorites and outfits, history/undo, organization, Reveal in Folder, Open in Sims 4 Studio and exact CC/Tray dependency views.
- [ ] Verify phone/MCCC and other requested integrations, multiple household Sims, Tray/Gallery import/export and round trips without unwanted changes. The standalone external CAS is tracked in its [own owner checklist](External-CAS-Owner-Checklist).
- [ ] Use standalone [Sims4Foundry](https://github.com/Herbertofury/Sims4Foundry/wiki/Owner-Requirements-Checklist) for non-Computer-Use game testing as its real capabilities are qualified; it must not depend on Apex to test other mods.

## Completion and continuity

- [ ] Test the actual game and the owner's required configurations, not only fixtures; distinguish functional success, failures, untested cases and release readiness. Preserve save/profile data and do not blindly repeat uncertain actions.
- [ ] Publish conflict-aware code, documentation and evidence checkpoints to GitHub; verify exact remote artifacts and CI. Keep substantive work moving at each closeout until the full requested mod is complete.

The owner manually supplied a newer Dynamic CAS package on 2026-11-04. The smooth drag/heart design and retained bottom sliders supersede earlier conflicting presentation ideas. See [research inventory](External-Sims-4-Research-%E2%80%90-2026%E2%80%9011) and the detailed [execution checklist](Active-Player-Checklist) for source evidence and finer gates. Last reconciled 2026-11-04.

## Detailed existing project contracts to reconcile

These items are drawn from the pinned project documentation and remain unchecked until qualified. Later direct owner instructions take precedence. Read the linked documents for complete details rather than treating this summary as the whole specification.

- [ ] **Hybrid state and regression coverage:** separate membership, current form, selected panel and saved state; preserve add/remove, transitions, progression, needs and genetics. Cover the documented regression ledger, transformed werewolf editing and special forms such as Ghost, Reaper, scarecrow, PlantSim and Servo where supported. [Hybrid core](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/APEX_OCCULT_HYBRID_CORE.md) · [regression ledger](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/USER_REPORTED_REGRESSIONS.md).
- [ ] **Live CAS and copying:** support documented identity, face/body/morph, outfit and slot operations; selected-category, outfit and appearance copying with explicit target forms; preview, semantic diff, apply/cancel and verified undo/rollback without copying unrelated gameplay data. [Live CAS contract](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/APEX_LIVE_CAS_STUDIO.md).
- [ ] **Change journal and recovery:** reconcile the documented shared history across Live CAS, MCCC Shield, Drift Guard, post-CAS commit and saved forms, with per-form history, branches, checkpoints, category reverts and recovery. Do not let stale snapshots overwrite newer edits. [History contract](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/CAS_HISTORY_STUDIO.md).
- [ ] **Color:** retain exact swatch and compatible color state across copy, presets, history, Tray and forms; support documented part/color modes, palettes and color controls without assuming another color mod is a runtime dependency. [Color Studio contract](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/APEX_COLOR_STUDIO.md).
- [ ] **CAS unlocks:** implement and test the documented first-party core and occult-expanded policies, including applicable werewolf and other occult surfaces, pack-aware safety, explicit advanced bypass and conflict diagnostics. [Unlock contract](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/APEX_CAS_UNLOCK_CORE.md).
- [ ] **Complete master scope:** reconcile every applicable item in [master execution](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/CODEX_MASTER_EXECUTION.md) and [complete handoff](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/6a0bb2a6012e3ed9895a14a1c73dacbe1555d53e/docs/CODEX_APEX_COMPLETE_EXECUTION_HANDOFF.md) against current code and newer user instructions. The older document's priority order does not override the owner's later hitching-first request.

## Updated Dynamic CAS package inventory

The owner's November 4 package was read-only inspected: SHA-256 d8c005adebdf78974b750dfec2f85886c3d24bb955b26fb0414cbdbb6d5fbd44, 88 DBPF resources. The following are static English labels and UI symbols in that exact file, not proof of working behavior. Map every supplied-package feature and resource to Apex implementation and parity tests; preserve the owner's newer drag/heart design and bottom sliders.

- [ ] Swatch preview; Current Outfit; saved outfit naming, rename, search and gender filters, including the donor UI's nine-outfit limit as behavior to examine rather than an assumed Apex cap.
- [ ] Eye-color preview and saved colors; favorites manager, category groups and randomize favorites; hidden-item editing and list.
- [ ] Background and floor color editing, saved colors, hex input and color wheel; skin brightness numeric controls; body-fat values; tag exclusion and sub-slot/category filters.
- [ ] Styled Looks; cross-category saved CC-list creation, filtering, editing and export to UserSetting.ini for companion consumption.
- [ ] Feature toggles that hide panels without deleting saved data, plus every remaining donor resource and setting discovered by the complete audit. Test migration, persistence, identity and failure handling in the actual game.

### Additional donor parity cases

- [ ] Original-outfit preview/restore; category-scoped removal that preserves protected hair, skin, body and wings; saved outfits create/name/rename/search/delete and gender filters; clothing/accessory, makeup and hair application plus exact outfit-slot copy. Show missing or unverified parts and permit recheck.
- [ ] Favorites across ordinary items, eyes and Styled Looks; hidden-item lists and hide/unhide without deleting packages or worn items; donor shortcuts, preset catalog, worn-item checks and tag exclusions.
- [ ] Background/floor presets and H/S/B controls, saved colors, HEX and color wheel, original-background restoration; eye reset/saved colors; muscle and body-fat numeric values.
- [ ] Saved cross-category CC-list select/edit/filter/commit/cancel/delete and companion export; feature switches and scoped resets for history, favorites, hidden items, outfits, display, background and compatibility cache, without silent data deletion.

### Individual special-state acceptance cases

- [ ] **Ghost:** expose and switch to the applicable ghost appearance/state in CAS; edit it independently where the game supports it, then verify switching, CAS return and save/reload preserve the other forms.
- [ ] **Scarecrow:** expose the requested scarecrow appearance/state in CAS where applicable, make its editing and switching behavior explicit, and test it alongside other states without losing their data.
- [ ] **Reaper:** expose the requested Reaper appearance/state in CAS where applicable; test edit, switching and persistence separately rather than assuming it behaves like a linked occult form.
- [ ] **PlantSim:** expose the PlantSim state and applicable appearance controls, test entering/exiting CAS and state expiry or removal, and verify other forms remain unchanged.
- [ ] **Servo and other special/custom states:** identify actual game capabilities and installed-pack requirements, expose supported editing/switching, and report unsupported cases rather than silently discarding state.
- [ ] For every supported normal occult form, explicitly test control, stable switching and independent CAS editing, not just the game's default Vampire/Alien form switcher. Verify before/after form records, switch-away/back and save/reload.

## Concrete F11, color and unlock cases

- [ ] **Identity:** select a Sim and exact human/occult form; inspect and edit first/last name, supported pronouns, voice/pitch, walk style, frame, preferences, aspiration and CAS traits through searchable controls. Validate pack/age/species restrictions, preview replacements and verify persistence. Do not expand this into unrelated career/relationship automation.
- [ ] **Face and body:** show current numeric physique/fitness/fat, face/body morph and modifier values, supported ranges and presets. Provide reset, copy/paste, lock, fine/coarse changes, before/after comparison and reversible preview; coalesce a continuous gesture into one history action.
- [ ] **CAS categories:** browse/search actual hair, hats, facial hair, brows, eyes, teeth, skin details, makeup, face paint, scars, tattoos, body hair, jewelry/piercings, nails, tops, bottoms, full body, shoes, socks, tights, gloves and occult-specific parts. Show exact image, swatch, source package and compatibility. Test newly discovered categories explicitly.
- [ ] **Outfit operations:** inspect each outfit category and slot; create, duplicate or delete supported slots; copy one slot/category/all outfits within or between Sims; save, name, tag, favorite and reload outfits; replace/clear one part and apply a scoped rule across selected outfits. Verify source and destination Sim, form, category and index.
- [ ] **Appearance copy:** offer face, body, face+body, current/selected/all outfits, hair/head details, makeup, skin details, tattoos/scars, accessories, selected categories, current/selected forms and full appearance clone. Preview a semantic diff and preserve relationships, career, inventory, genealogy and occult progression.
- [ ] **Exact color:** track part ID, swatch, hue, saturation, brightness/value, opacity, form and outfit ownership. Offer Part+exact Color, Part-only, Color-only when compatible and base-swatch-only; preserve exact compatible colors on copy, Tray, history, preset and form paths. Provide reset, numeric controls, copy/paste, saved/favorite/recent palettes and reversible randomization. Verify rendered and serialized results after save/reload.
- [ ] **Standalone unlock package:** generate and validate ApexCASUnlocks.package for installed packs and current game data. Keep normal categories and compatible occult surfaces available across Sim/form/outfit changes, CAS re-entry, MCCC entry and history restore; report resource owner/conflict. Test hidden/reward/debug/NPC visibility separately from actual item compatibility. Keep unsafe age/species/frame bypass explicitly opt-in.
- [ ] **Werewolf regression:** enter CAS from human and while already transformed; edit wolf hair, headwear, body, coat, scars, tattoos and CC; change category/outfit, switch wolf-human-wolf, save/reload and confirm no parts disappear or bleed into human form.
- [ ] **History and stale recovery:** exercise per-form branches/checkpoints, undo/redo, jump-to-state, category revert and interrupted-session recovery. A newer deliberate edit must win over an older snapshot; ambiguous ownership must preserve both states and report failure instead of silently repairing.

## Hybrid regression scenarios from creator reports

These are test cases from [BearlyBearable’s published notes](https://modthesims.info/d/691009/occult-hybrid-mod.html), not verified Apex failures or fixes.

- [ ] Create a fairy/werewolf with distinct painted wings and wolf coat. Edit wing paint and color, switch forms, exit CAS, travel, save/reload and reopen CAS. Verify both textures and form data remain independent; repeat with wolf paint and entering Build mode immediately after loading.
- [ ] Edit a hybrid mermaid, switch forms and outfits, save/reload and verify its tail mesh, swatch and appearance. Repeat with vampire or spellcaster eyes and ears; confirm the human and other forms retain their selections.
- [ ] Deliberately remove a vampire dark form, then exit CAS, travel and reload; confirm it remains removed unless explicitly restored. Switch multi-occult needs and progression panels across forms and verify needs, perks and selected panel persist without overwriting other forms.

