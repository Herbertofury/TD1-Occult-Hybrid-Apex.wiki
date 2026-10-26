[← Apex](Home) · [CAS search](CAS-and-Content-Search) · [How it works](How-Apex-Works)

<!-- apex-current-catalog-20261025 -->
**Current measured build — V342, October 25: performance and release validation remain unfinished.** Cold load, full CAS, UI navigation, and the successful separate Hair return retained all 40 native appearances, 155 named looks and complete fields in all 195 compared owners. Five no-edit household transactions completed. All 21 save/backup files remain unchanged. No appearance edit or save was submitted in this pass. The disposable game remains paused in Live.

**The owner-side prepare planner is substantially smaller, but still exceeds the target.** The known dense native append is now immutable canonical bytes with its complete SHA, rather than thousands of recursively copied dictionaries. Rust reconstructs and verifies the full journal before adoption; on-disk JSON, unknown byte spans, numeric compatibility and all durable barriers remain intact. Five actual queued prepares passed: cumulative planner phases decreased from V341's 582–713 ms to 178–236 ms. Native fences still took 207–275 ms, and admission freezing 55–98 ms. These nested cumulative buckets are not exclusive CPU or maximum frame/resume times. Observe, commit, automatic-save and phone paths remain synchronous; thousand-Sim whole-file scaling is not qualified.

**The main menu stall is inside the native preview transition, not the receipt size.** Actual bounded Timer traces measured full navigation execution up to 508 ms and minimal navigation up to 409 ms. Native-info reads stayed at or below 1 ms; snapshots at or below 3 ms. A probes-off Body/Tattoo/Hair frame run still peaked at 533.71 ms, with 14 frames above 33.33 ms. The following quiet run peaked at 37.78 ms, with one above 33.33 ms. This is not a matched unmodified-game baseline and does not pass the hitch-free gate. Native tattoo-preview transitions rebuild an avatar; redundant off/on transitions between preview categories are under a narrow direct-code review.

**V343 work follows the player's latest regressions.** Keep real committed cards visible while matching replacement textures and mappings are prepared; do not hide the whole grid during scrolling. Apply the same columns and card-size preferences to Body, Face, Generic, Featured Face and Skin Tone, retaining native category-specific behavior. Add an independent right-edge width drag into unused space while retaining the native left attachment and actual button hit-area exclusions. Preserve favorites, hide, search, swatches, sliders and 2–32 requested columns. Private compiled continuation/rollback tests are passing, but these changes are not yet installed or qualified in the running game. Clothing/Tattoo retained presentation does not yet establish equivalent behavior for every other native cell type.

**Medical exit is still an open correctness gate.** The exact EA cleanup quartet passed its UI checks, but the first native Save explicitly returned false while its rebuilt avatar remained busy. That failed UUID was retained and never replayed. After a fresh Hair navigation and a complete 195-owner comparison, a separate newly validated return succeeded. The next candidate prepares once, waits on the actual native model/asset busy predicate and EA phase, and permits its original save intent exactly once; it must not bypass busy checks or rerun a rejected request. Human-paint edited isolation must be audited on the raw Live return before any restorative guard commit.

**Actual-save release still requires the complete matrix.** Visibly distinct edits across every supported category and household member, independent occult/alternate forms, link/unlink/partial copy, Human CC Werewolf anatomy, colored/animated wings and tails, slider values, CAS/Live/F11/phone/MCCC, save/cold-load and full Tray/Gallery household round trips remain tracked. The permanent preservation guard stays enabled, and normal Gallery/save browsing controls retain EA's availability rules. No fixture count, unchanged no-edit record count or Rust implementation substitutes for these player-visible checks.

Evidence: [V342 actual preparation, menu timing and retained failures](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_IMMUTABLE_APPEND_AND_MENU_V342.json), [V341 prior timing](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_ADVANCE_ASYNC_PREPARE_V341.json), [V340 native F11 transport](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/F11_NATIVE_OWNER_MAILBOX_V340.json). Follow [Active Player Checklist](Active-Player-Checklist).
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
