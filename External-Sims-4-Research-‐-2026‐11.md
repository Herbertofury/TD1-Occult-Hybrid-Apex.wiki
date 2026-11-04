# External Sims 4 research — November 2026

**Research inventory, not a recommendation or proof of superiority.** Compare each candidate against the current Apex/Foundry implementation and its full requirements before adopting it. Verify exact versions, attribution and rights for each file; neither source availability nor a claimed performance improvement establishes reuse rights or target performance.

**Concrete next evaluations:** [External CAS reuse map](External-CAS-Reuse-Map) adds current GameTimeDev CAS/Tray/Game Link documentation, pinned SimRipper source entry points, and hybrid texture-persistence regression cases.

## Occult hybrids

- [TD1 occult hybrid source](https://github.com/L-P-TD1/ts4-occulthybrid/tree/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2): public source snapshot with v1.13.8 source and package resources. The repository includes an MIT license, but individual source headers exclude material owned by other parties. Treat inherited Iced Cream code and EA/third-party assets separately; verify their rights before copying. The snapshot predates the October 27 game update, so current-patch behavior and parity with Apex are not established. Disabled/commented pelt-cache code does not prove pelt preservation.

## CAS and renderer references

- [Maru Dynamic CAS Companion](https://www.curseforge.com/sims4/mods/dynamic-cas-columns): actual user-provided donor is the intended feature baseline. The creator documents saved column and thumbnail settings, playback controls, expanded skin-tone adjustments and detailed category filters. It conflicts with other column-altering mods; compare exact resources and preserve the user's updated package and requested controls. No compatibility or speed result for this specific Apex build is claimed here.
- [SimMattically's Styled Looks UI](https://www.simmattically.com/): creator describes a resizable grid and favorites. This is a visual and interaction reference for the requested smooth integrated expansion and heart filter; source reuse rights and actual game comparison are not established.
- [TS4 SimRipper fork](https://github.com/technificentConsulting/TS4-SimRipper): reads saves, constructs morphed Sim meshes, composites textures and exports rigged DAE. Its GPL-3.0 repository contains BGEO, DMAP, CASP, GEOM and rig implementations; inspect license and dependencies before any reuse. It is a comparison/reference tool, not a full interactive CAS or proof of native visual parity.
- [TS4 Animation Browser](https://github.com/Demeterio/TS4-Animation-Browser): creator describes browsing game animation resources, decoded-rig preview, timeline and looping; VFX and material fidelity remain experimental. Its stated copyright does not grant code reuse. Useful comparison for pose browsing and animation diagnostics, not evidence of an Apex speed or fidelity improvement.

## Testing and package research

- [Sims 4 Community Library](https://github.com/DeviantGameMods/Sims4CommunityLibrary): documents in-game test classes and a test command, as well as event and interaction APIs. Repository states CC BY 4.0; assess attribution, compatibility and overhead against Foundry's standalone goal before any adoption. It is not a complete external controller.
- [Sims 4 Toolkit](https://sims4toolkit.com/): open-source package, tuning and binary-resource tooling. Compare relevant parsers against the existing implementation with exact files, complete data, licenses and tests; package parsing alone does not establish correct Sim rendering or saves.
- [EA CAS technical test criteria](https://media.contentapi.ea.com/content/dam/eacom/SIMS/common/create-a-sim-technical-test-criteria.pdf): official visual test reference for CAS assets. Use as supplementary acceptance criteria, not as a replacement for the project's full hybrid, saving and performance tests.

Research checked 2026-11-04. Claims above reflect source descriptions and code inventory, not a completed benchmark, installed integration, or current-game qualification. Game assets and private account data must not be published.

## Additional hybrid comparisons

- [BearlyBearable Occult Hybrid Mod](https://modthesims.info/d/691009/occult-hybrid-mod.html): creator's October 28, 2026 update addresses EA's October 27 occult-trait filtering. It modifies occult tracking and warns against multiple stabilizers. A public source repository and OSI license were not verified; compare behavior and conflicts, not code-copy rights.
- [Hybrid Through Gameplay](https://www.curseforge.com/sims4/mods/hybrid-through-gameplay): gameplay conversion and unlock path, not a standalone stabilizer. The listing marks it All Rights Reserved and its reward-store traits require XML Injector.
- [Iced Cream's original stabilizer](https://modthesims.info/d/647863/all-in-one-occult-hybrid-stabilizer.html): historical baseline; its 2022 file is not proof of current-patch compatibility.
- [TD1 release page](https://modthesims.info/d/643617/occult-hybrid-unlocker-amp-stabilizer.html) and [older policy](https://td1sims.tumblr.com/policy) carry terms distinct from the later GitHub source license. Establish rights per artifact and retain inherited credits.

### Source-only build finding
The pinned [TD1 StabilizeFix module](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/Modules/TD1_OccultHybrid_StabilizeFix.py) fails a Python compile check because RAN_FIX is used before its global declaration. A false runtime flag does not avoid a compile-time error. This finding concerns that source file only; it does not establish whether the distributed script imports it or fails in game. Retain the source failure and test exact release/build behavior separately.

## Additional external CAS, pose and Tray references

- [Sims 4 Viewer](https://github.com/zsofts/Sims4Viewer): creator describes a 3D CAS/Build-Buy viewport, poses, sliders and a Tray household inspector. Its repository displays an MIT license but the visible root contains README, license and icons rather than the application source; do not treat the application implementation as available for reuse without verifying source and rights. Feature descriptions are creator claims, not independent parity or performance evidence.
- [S4AnimTools](https://github.com/thepancake1/_s4animtools): Blender tooling for multiple actors and clips, with documented rig and clip references. It complements Sims 4 Studio rather than replacing it. No explicit license was verified in the inspected repository page; request or establish reuse rights before copying code.
- [Blender Sims 4 GEOM Tools](https://github.com/blancodagoat/blender-sims4-geom): GPL-3.0 add-on describes direct package/GEOM imports, multiple UVs, vertex colors, weights, morph and rig tooling. Compare its outputs against the current decoder on owned test inputs and check GPL obligations; it does not prove in-game rendering fidelity.
- [Sims 4 Mod Manager TS4MM](https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM): MIT repository describes grouping Tray entries and detecting incomplete files and CC dependencies. Its README says certain Tray thumbnail formats are not rendered. This is a source/behavior comparison for the Tray browser, not proof of save-write correctness or external CAS parity.

Iced Cream's [creator permissions](https://modthesims.info/m/10205997) permit use with credit and a link and free uploads, subject to the author's stated conditions. These permissions do not transfer ownership of EA or other third-party material. Confirm applicable terms for the exact source and distribution.


## Additional asset and appearance research

- [sims-package2glb](https://github.com/infinition/sims-package2glb) publishes MIT-licensed Rust sources for DBPF, DST texture decoding, RCOL geometry and GLB export. Its author describes object preview and swatch extraction; this is not demonstrated full Sim assembly, posing or CAS. The [texture decoder](https://github.com/infinition/sims-package2glb/blob/main/src-tauri/src/texture.rs) explicitly unshuffles DST1/DST5 planes across the mip chain before decoding. Compare exact output pixels, alpha, dimensions, mip levels, resource coverage and malformed-input behavior against the existing decoder on authorized fixtures. The source falls back to a block count derived from body length when header-derived size differs; investigate truncated or inconsistent input explicitly instead of treating fallback output as complete. Test shader channels, UV alignment, performance and memory on representative CAS assets before drawing conclusions.
- [Copy Outfits](https://github.com/Oops19/TS4-CopyOutfits) describes copying outfits and appearance characteristics between Sims, categories and mannequins. Its README distinguishes the native skin tone from CAS-part overlays, notes modifiers are not copied, says occult Sims are not explicitly supported, and documents child/elder compatibility and mannequin limitations. Use these as concrete cases for selected-Sim outfit, skin-tone and save/reload validation; this is not proof that external CAS can write or preserve them. Its non-package content is stated CC BY 4.0 unless otherwise noted, with EA and other materials governed separately. Verify exact rights and current-game behavior before reuse.
- [TS4-Library quaternion conversion](https://github.com/Oops19/TS4-Library/blob/8ecef165bb883273c02fc37d032a4f012e35cab3/ts4lib/classes/coordinates/std_quaternion.py) constructs the game Quaternion in x, y, z, w order while its own class uses w, x, y, z. Its README cautions its vector axes may differ from the game. Check identity and known 90-degree rotations, handedness, parent-child bone transforms, normalization and a real pose against the game, then round-trip; this is a test case, not a finding that the existing renderer is wrong. Check licensing before reuse.



## Upstream hybrid regression cases from pinned source

**Checked 4 November 2026.** This is TD1/IcedCream's **Occult Hybrid Unlocker & Stabilizer**, not BearlyBearable's separate Occult Hybrid Mod. The current repository snapshot is [7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2](https://github.com/L-P-TD1/ts4-occulthybrid/tree/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2), with [v1.13.8 source added October 16](https://github.com/L-P-TD1/ts4-occulthybrid/commit/d0114cce0b4ced50fefb9a1621dec64ea955cdf8). GitHub's [published release notes are 1.13.7](https://github.com/L-P-TD1/ts4-occulthybrid/releases/tag/1.13.7), while [MTS documents 1.13.6](https://modthesims.info/d/643617/occult-hybrid-unlocker-amp-stabilizer.html). Do not equate these with the installed Apex build or claim qualification for the October 27 game update.

These cases extend, rather than repeat, the existing save-exception, CAS-cache, per-form paint and broad transition matrices. **Five isolated Python 3.12.14 AST/stub checks were executed against unchanged pinned function bodies; no game imports, mod binaries, installed files or running tasks were used.** Other cases below are source-derived tests, not executed findings. Stub behavior does not establish a current Apex defect.

### Needs display: test the final merged list

**N1. An override can undo filtering.** In [_trait_tracker.py, lines 87–95 and 229–267](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_trait_tracker.py#L87-L267), trait sort overrides are collected separately, then prepended after filtering. The later override filter only handles one Fairy/Vampire-power case. In the isolated Werewolf-form fixture, the control displayed Fury; supplying Spellcaster Charge as a trait override replaced it with Charge under the one-orb cap. A separate Ghost Stamina override also survived its blacklist.

**Acceptance:** exercise Werewolf versus Human form, selected needs panel, and trait overrides independently. Verify the final displayed set and ordering after switching household members and reopening the panel. Retain underlying statistic values, decay and threshold behavior: hiding an orb must not remove its gameplay state.

**N2. Overflow fallback has an empty occult-motive map.** [Lines 77–85](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_trait_tracker.py#L77-L85) insert a dictionary entry only in the duplicate branch, while first items are appended to an unregistered temporary list. The isolated fixture supplied two occult commodities but observed an empty map. The later cap therefore cannot remove candidates through that map.

**Acceptance:** exceed each supported display-style cap with distinct ordinary and occult motives; vary trait/commodity order. Assert the intended visible subset, not just its count. Include both long-bar Vampire/Fairy needs and the shared orb slot. This is not a claim that hidden statistics were deleted.

### Perks and points: separate reset intent from removal failure

**P1. Reset-picker currency coverage differs from removal.** [interactions.py, lines 23–44](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/interactions.py#L23-L44) hardcodes Vampire **40961/40962**, Spellcaster **49153**, Werewolf **135169**, and Fairy **129025**. The [picker and callback](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/interactions.py#L540-L572) use that map; removal instead reads the occult tuning's currency fields. The callback delegates to the game's perk API and does not calculate refunds locally.

**Acceptance:** seed distinct balances and purchased perks/weaknesses in every supported currency. Reset exactly one occult, repeat the reset, switch panels/forms, then save/reload. Check exact target accounting, no second-reset windfall, and unchanged other currencies. Include a custom occult with tuning but no hardcoded map entry. Do not infer the API's final Boolean meaning or promise point conservation from this source alone.

**P2. A failed removal still reaches reset calls.** [occult_utils.py, lines 269–303](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/occult_utils.py#L269-L303) catches an exception from the original removal and continues. With form memory disabled and a synthetic removal failure, the isolated test still recorded both Vampire currency reset calls, each with the Sim ID and final argument True. This confirms call ordering, not actual lost points.

**Acceptance:** inject failure before and during removal, separately from an explicit successful reset. Require clear failure reporting and a defined rollback/commit boundary for traits, membership, forms, purchased perks and balances. Retry must not silently repeat destructive accounting.

### Form switching and appearance failures

**F1. Current-form labels can advance after a failed switch.** [_switch_to_occult_type_internal, lines 210–226](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_occult_tracker.py#L210-L226) suppresses an original-switch exception, then assigns current_occult_types anyway. This is source inspection only.

**Acceptance:** fail the engine-switch callback and compare current/pending types, actual outfit, posture, wing attachments and membership before retrying. Exercise the direct picker separately from animated interactions. The author's historical MTS notes identify Vampire Dark Form → Werewolf → Dark Form problems involving ManualDarkForm and a later Fairy-wing carry-exit animation fix; use those exact routes, not merely a generic switch count.

**F2. Appearance evaluation and form generation need their own failure fixtures.** [_appearance_tracker.py, lines 21–40](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_appearance_tracker.py#L21-L40) temporarily narrows the membership mask but restores it only after the original call succeeds. [_generate_sim_info, lines 37–95](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_occult_tracker.py#L37-L95) also disables active modifier display before generation and later reenables it without a finally guard.

**Acceptance:** inject exceptions in modifier evaluation and new-form generation, including nested evaluation. Compare the exact original membership mask, each modifier's visibility and all untouched appearances. Do not treat a logged/swallowed exception as successful restoration.

**F3. Mermaid filtering must not alter a shared caller list.** [apply_appearance_modifiers, lines 43–81](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/_appearance_tracker.py#L43-L81) attempts to filter SET/RANDOMIZE CAS-part modifiers for shoes, socks and full-body parts, removing entries from the supplied list itself.

**Acceptance:** reuse one fixture list for Mermaid and Human evaluation in both orders. Assert exact retained entries and no cross-form list mutation; include unrelated accessories and validate BodyType versus BodyTypeFlag conversion. This source observation does not prove that game callers actually share the list.

### Save metadata: test tuning order independently of exception safety

**S1. Save-form availability can retain stale state.** [recalc_occult_form_availability, lines 160–176](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/IC_Hybrid/occult_utils.py#L160-L176) returns after the first nonmatching tuning entry in saving mode. In the isolated Human+Spellcaster fixture, stale availability remained True when Vampire preceded Spellcaster, but became False when Spellcaster was first.

**Acceptance:** permute tuning insertion order, begin with both availability values, and cover required/optional/missing forms. Compare serialized metadata and post-load form availability without regenerating intentionally removed forms. This checks deterministic field selection, separately from the already documented save-wrapper exception test.

### Reuse and evidence boundaries

The repository [MIT license](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/LICENSE) and [TD1 file notice](https://github.com/L-P-TD1/ts4-occulthybrid/blob/7aa4f8f7ce756f8d0243b5cef0a5ae7671e6a3d2/OccultHybrid/CoreLib/TD1_OccultHybrid_Config.py#L7-L28) permit reuse of covered work with notices retained, but expressly exclude other parties' code. IC_Hybrid is credited as adapted IcedCream work; verify applicable inherited permissions rather than treating every module or package asset as automatically MIT. The older [blog policy](https://td1sims.tumblr.com/policy) applies different terms to works posted there. No upstream code, game resources or release binaries were republished in this addition.

Record input/source hashes, exact operation and selected Sim/form, before/after full appearances, currency balances/perks, raw statistics, displayed motives and serialized fields. Only the existing coordinated game-testing workflow should perform the later game checks; these research results do not authorize simultaneous stabilizers or change current release gates.
