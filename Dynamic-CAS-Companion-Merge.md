[← Apex](Home) · [CAS search](CAS-and-Content-Search) · [How it works](How-Apex-Works)

<!-- apex-current-catalog-20261025 -->
**Current measured build — V338, October 25: performance remains unfinished.** Body → Tattoos → Hair still produces an actual 692.19 ms maximum frame in a 60-second run; p99 is 19.83 ms, with 18 frames above 33.33 ms. The separate quiet 30-second grid has p99 14.51 ms and maximum 20.74 ms. Own compilation was stopped during both captures. There is no matched unmodified-game baseline or universal hitch-free claim.

**The finer trace narrows the work.** An explicit bounded diagnostic completes 55 real card draws with no errors; the maximum synchronous draw is 6 ms. Context-menu work reaches 4 ms, state 3 ms and favorites 2 ms. Those inclusive diagnostic measurements do not explain the whole-frame stall. Earlier UI-thread CPU stacks lead into native renderer snapshot allocation/free work; exact native call counts and cost are the next test, rather than treating sample weights as allocation counts.

**Live status is lighter and measured honestly.** The visible F11 refresh reads fresh identity/household/occult metadata without full appearance, drift or library audits. Actual high-resolution owner samples average 0.29 ms and peak 0.51 ms across 24 successful calls. HTTP/queue latency remains separate and can reach 211 ms. Raw flags 65 are retained separately from all six tracker memberships (mask 126) and the one stored Human. No synthetic membership mask grants mutation authority.

**The next native build, V339, is built and not yet runtime-qualified.** All 24 native targets pass. Its retained worker notification removes the deliberate idle 120/250 ms dispatch sleep; every queue producer signals, bursts drain without lost notifications, and failure keeps a bounded fallback. Native HTTP now completes at the declared Content-Length rather than waiting for Python to close TCP. Optional renderer profiling is scope-bound, defaults uninstalled, forwards original arguments/returns/exceptions, and restores owned native entries at timeout. It does not retain/substitute pages or claim an optimization gain. V340's immutable native F11 mailbox is being developed separately.

**Another major blocker is confirmed:** five unchanged members still cost 5.54 s average to observe, 4.34 s to prepare and 12.23 s to commit, with a 13.22 s maximum commit on the game owner. Repeated complete-bank validation/storage multiplies the work. The implementation task is an owner continuation plus immutable worker I/O, retaining every CAS journal barrier, complete-field check and non-replay fence. The existing experimental Live-switch worker cannot be dropped into CAS unchanged.

**Preservation passes for this no-edit workload.** Cold load, full CAS and the category run retain 40 native appearances, 155 named looks and every compared field in 195 owners across five Sims. Normal CAS return and all five no-edit dispositions retain them again; all 21 save/backup files remain unchanged. The 12-column catalog remains compact beside the fully visible Sim; donor panels/sliders/favorites/hide and Apex column/card controls remain. No appearance edit or save was submitted. Edited-category/link-copy/MCCC/phone/F11/save/Tray/Gallery and actual-save release gates stay open.

Evidence: [V338 timing and preservation report](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_TIMING_AND_DISPLAY_V338.json). Follow [Active Player Checklist](Active-Player-Checklist) for remaining player-visible work; fixture counts and no-edit record comparisons are not release certification.
<!-- /apex-current-catalog-20261025 -->

# ◇ Dynamic CAS Companion integration

Apex now merges the owner's **actual compiled Dynamic CAS Companion**, rather than implementing only a similar toolbar. The current donor is `maru_Dynamic_CAS_Companion.package`, SHA-256 `054ca6a189a587063290df004a42072c5381e59404d33e58ddb737ab821cf9c3`. This is a different supplied revision from the older 25-resource inspection recorded here previously.

Credit: **maru**, [Dynamic CAS Columns](https://www.curseforge.com/sims4/mods/dynamic-cas-columns), [Creative Commons Attribution 4.0](https://www.curseforge.com/sims4/mods/dynamic-cas-columns/license). Integration and modifications do not imply the author's endorsement.

## What is included

The reviewed package has 66 resources: three GFX movies, eighteen localization tables, four additional UI resources and forty-one textures. Apex retains all 65 dependencies byte for byte. Its combined CAS package has 71 resources, including the additional Apex resources.

The Customizer uses the donor's compiled classes and static initialization. Of 2,650 original method bodies, **2,632 remain byte-identical**. Eighteen narrowly reviewed adapters combine Apex's native CAS work and five additional named-form context checks and the native wing-color control recovery. The latter enables only exact resolved selected palette colors; it does not recolor a Sim automatically. Actual V300 testing now opens the native wing swatch and layer picker, enables all five controls after an initially empty gray palette, and preserves a purple Fairy paint edit through two Vampire round trips with Human unchanged. Complete palette Undo and the broader donor-feature gates remain open. Build verification rejects unknown donor revisions, missing resources, unreviewed method changes and unresolved definition bindings.

The donor code retained by this process includes:

- Right-click favorites, favorite-only browsing, hiding, hidden-only browsing and recent selection history.
- Edge resizing and donor panel coverage, thumbnail scaling and saved layout preferences.
- Saved outfits, current-outfit tools, selective outfit application and category removal.
- Eye previews and favorites, swatch helpers and numeric skin adjustments.
- Background controls, saved colors and animation pause/play.

**Retained code is not the same as qualified gameplay.** V287 exercises the donor's actual favorite click handler and native Favorites/All buttons through the exact-owner CLI. Adding, removing and changing views pass, the original favorite preference is restored, and all 195 captured appearance records remain unchanged. A favorite also survives a normal unsaved restart in V288, followed by restoring its original preference. The star and hidden-item controls are visibly present above Apex's native search. Native right-click input, every saved-outfit operation, transparency, keyboard focus and all panel layouts still need qualification.

## How Apex preserves its own features

Apex continues to own its independent hybrid form graph, permanent preservation guard, category link/copy transactions, equipped-item view, search contracts, card spacing and selection effects. The integration bridges the donor's public column count, thumbnail scale and catalog width into Apex's existing geometry path. It does not install two competing Customizer overrides.

A pure UI context service identifies the selected Sim, exact named form and graph generation. Five donor helper methods use that context for cached selection, skin/eye state and outfit previews. They reject stale selection or a pending form switch. Outfit previews check the context lease again around the native outfit lookup. These checks prevent a cached Human or another occult from becoming the target simply because EA presents two physical portrait slots.

The donor's unrelated methods and preferences are retained. Existing Apex features that are independently better are not discarded merely to copy the donor implementation.

## What the test results establish

Actual full-CAS entry in V280 retained all 195 captured native/named appearance records across the five-Sim test household. The donor class was detected with `native_controls: true` and `duplicate_handlers_installed: false`. The frozen V280 Python suite passed all 2,835 checks. The next native build passes sixteen CTest targets.

Those checks do **not** establish equivalent runtime behavior for every donor feature, a performance win, or actual-save readiness. V287 closes the actual-handler CLI gap: it uses the donor's existing favorites preferences and event handlers, without adding another favorites store. Native right-click input has not been qualified. No zero-lag claim is made.

## Acceptance still open

- Native right-click input, hiding, history and the remaining saved preferences. Favorite persistence after a normal unsaved restart is qualified in V288, and the test restores the original setting.
- Column/card layout comparisons at the same viewport, UI scale and content set.
- Saved outfits, eye/skin tools and previews across independent occult owners and household members.
- Transparent CC, dialogs, keyboard shortcuts, search, recycled cards and resolution changes.
- Complete CAS/Live/MCCC/F11, save and Tray/Gallery round trips.

The merge is a **development candidate**. The [release verification page](Roadmap-and-Verification) keeps the remaining gates visible.

V307's matching sources now pass 2,912 Python tests and nineteen native targets. The literal donor adapters and existing preferences remain in the combined package. Native form controls and EA link/copy panels are checked across the V306 191-selection household repeat; all 195 complete records stay exact. V307 cold-load and normal full-CAS entry retain those records. Five actual member selections now finish the prepared catalogue and native pair panel on one frame in 737–854 ms. This still misses the responsiveness target and does not close the donor input, history, visual, edited persistence or Tray/Gallery gates above.


### V309 withdrawal and V310 native widget cache

The V309 whole-method selector experiment **crashed during full-CAS entry** before its handshake/inventory completed. It is withdrawn. The previous native handler is restored; the failed source and changed crash bytes are retained privately. All twenty save/backup files remain exact. All five captured checkpoints were archived as metadata only, with the original bank preserved. This is not a successful CAS return or save/reload result.

V310 retains EA's original handler and artwork. It reuses an existing link/copy panel only after a fresh check agrees on the exact Sim, both independent owners, selection, generation, link state, category mask and directional labels. Changing any of those refreshes the controls. The extended EA category definitions are retained within the current movie, and the permanent typed-pair observer remains active.

The matching candidate passes **2,918 Python tests**. Its cold load retains all forty native appearances and 155 named looks after Live simulation; normal full-CAS entry retains all 195 complete records. Actual native Vampire/Human/Alien clicks settle in **35–65 ms**. All five actual household-member clicks show the proper EA link/copy controls in **745–998 ms**, with **111–147 ms** measured publishing the pair controls. These samples still fail the member responsiveness target. They do not establish universal 0–1 ms operation or a comparison against an unmodified game.

The expanded run is in progress: **355 selections**, all 42 directed native pairs separately on all five members, Fairy Alternate and Human/CC Werewolf regression legs, and all twenty exposed forms per member. Keep that gate open until the complete comparison passes. Native owner/kind checks do not substitute for actual lifestate meshes, shaders or animations. Native Fairy/Dark Form interactions and a complete household return to Live follow this run; whole-household Tray/Gallery and the other open release gates remain required.
