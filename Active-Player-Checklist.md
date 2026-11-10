# Active player checklist

## Owner priority update: hitch-free CAS and instant UI QoL

Recorded 2026-11-10. **Eliminating hitching and freezing completely remains the primary objective.** The UI fixes below should proceed in parallel without adding duplicate work or new stalls. Aim for a polished, modern, intuitive interface that just works.

[Milestone 1: Hitch-free CAS and instant UI QoL](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/milestone/1)

- [ ] **Primary: eliminate hitching/freezing completely** and prove the actual-game result with valid matched measurements and visible interaction evidence. [#10](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/10)
- [ ] Fix broken search and show results instantly as the user types, edits and clears the query. [#11](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/11)
- [ ] Restore the broken **Current Outfit** view for the actual current Sim/form/outfit. [#12](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/12)
- [ ] Restore **All CAS** so it shows every equipped CAS item as before, across applicable EA/CC categories. [#13](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/13)
- [ ] Add excellent **in-game hover tooltips** integrated with search. **By default show package name, containing folder and author**, clearly marking unavailable metadata. **Field visibility is global across all packages**: show all fields or select which fields appear. **Content editing is per package**: fully edit names and field values and add custom fields/notes. Retain tooltip disabling, including per-package disabling. Preserve global visibility preferences separately from per-package content. Reuse shared search metadata/indexing rather than duplicate expensive work; no typing or hover hitching/freezing. [#14](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/14)
- [ ] Add **Go to selected** for long category/CC lists: scroll to the original selected card, visibly pulse it, then return to the pre-jump scroll position through another click or a clear return control. [#15](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/15)

These are open to-dos, not completed fixes. The linked issues hold the focused acceptance checks; the existing appearance, fidelity, compatibility and release gates below remain intact. Continue from existing work and coordinate testing without interrupting an active session.

<!-- apex-nov09-v122-latency -->
## Latest actual latency evidence — November 9, 2026

**Performance and actual-save readiness remain open.** The latest V122
disposable latency trial uses game 1.129.39.1030 and 1,232 CC packages
(17.2 GB), including 897 slider/preset packages. Its single Human Sim is a
latency fixture; it does not qualify hybrid households, preservation or Tray.

Native Present recordings still show a **1,107.5 ms** spike expanding Tops
from 6 to 32 columns, **453.5 ms** on the first Bottoms opening, **187.7 ms**
returning to Tops, and **156.3 ms** on a later visually verified Tops → Bottoms
switch. A separate verified switch traced **152.4 ms**, with 144 UI-thread
samples and zero lost trace events/buffers. CPU-side timeline traversal and
catalogue gather remain active costs; render-lock wait does not explain the
pause. These are failures, not a broad improvement or hitch-free pass.

V120/V121 were rejected after native crashes on first clothing opening.
V122 keeps Main/assets and every class definition exact V119; its first
clothing opening succeeds, but still spikes at 237.8 ms. Its 96,774 serialized
host cases do not establish Flash rendering, scrolling or release readiness.
The lower result from a click that did not visibly change category is excluded.
Settled captures contain cards; transient blank-free scrolling remains unproved.

Search diagnosis now identifies its dependence on an armed hybrid-editing
channel, even for ordinary read-only catalogue browsing. Equipped-item work
identifies donor-category enumeration and unresolved/menu-state row dropping.
The tooltip formatter is host foundation only; the in-game editor, hover
adapter and navigation jump/return still require integration and actual QA.
All six milestone checkboxes above remain open.

[Detailed current evidence, exclusions and remaining gates in #10](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues/10).
Local traces/screenshots are retained; they have not been published as a release.

<!-- apex-v355-actual -->
**Historical measured build — V355; its release gates remain open.** The clean exact
source passes4,170 cases with no failures/errors and411 explicit skip entries.
Compiled, source, actual Python3.7 receiver and all three library-cache checks
pass. Cold load retains40 native appearances and155 named looks; full CAS
entry retains all195 records.

The first Body navigation visibly selects Bodies but its original ACK remains
unobserved. Native status proves a pipe generation2→3 restart within the same
CAS episode; the precise lost-receipt stage remains unknown. The intent was
never replayed, and no guard was bypassed. Width zero-work, row/EOF, all59,
video and FPS have no V355 runtime pass.

Raw native Cancel preserves all195 records before restoration. Five original-only
commits and normal unsaved exit pass; all21 save/backup hashes stay unchanged.
The next protocol retains exact immutable original receipts across restarts,
without repeating actions or inferring completion from a new snapshot.
[Detailed V355 evidence and retained failure](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_RECEIPT_AND_WIDTH_VALIDATION_V355.json).

<!-- apex-v354-actual -->
**Previous measured build — V354 (historical evidence).** Body
renders 12 columns at 35% card size. Dragging the edge 200px outward and back,
nine actual native button exclusions, and overflow navigation pass. Widening
still rebuilds a valid completed card bank: width alone changes while card
geometry, owner, outfit and feed revision remain unchanged. A geometry-only
transfer is being built under those exact checks.

The first Head Decorations Home key was sent while cards were allocating.
The key was not consumed, but its incomplete error response left the CLI request
pending and blocked the next read. The original UUID and error remain intact;
no request-slot bypass or input replay was used. The padded EOF scroll,
large-to-small row test, all59 sweep and video therefore have **no V354 pass**.
The next build adds a distinct authenticated unconsumed-key failure, preserving
the existing timeout and identity checks.

The clean exact source passes 4,112 cases with zero failures/errors and 396
explicit skip entries. Cold load retains all 40 native appearances and 155
named looks. Native Cancel returns all 195 records exactly before restoration;
five original-only commits and normal unsaved exit pass, with all 21 save/backup
files unchanged. These results do not establish instant response, blank-free
scrolling, displayed FPS or actual-save readiness.
[Detailed V354 evidence and retained failures](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_SCROLL_AND_WIDTH_VALIDATION_V354.json).

<!-- apex-v353-partial -->
**Previous measured build — V353 (historical evidence).** Search and category
tabs now compose one native list layout. Head Decorations publishes its current
240-card page, and the idle samples show zero native work-counter changes over
105 observed UI callback frames. Body honors 12 columns and 35% size. Real
200px edge growth/shrinkage, nine measured native button exclusions, and Body
overflow navigation pass.

**Scrolling is not finished.** A large-to-small category transition leaves
hidden surplus in the active vector, preventing six-card row reuse. The final
page also falls back to a full rebuild when it contains empty EOF slots. Both
failures are retained and have separate fixes undergoing executing, bytecode
and rollback checks. A frame-only API will remove redundant status allocations;
it does not establish instant response. The 809ms traced navigation cost belongs
to the CLI's duplicate native routes, rather than proving an ordinary EA click
cost. A strict four-pixel rail-background/mask bounds overlap remains unqualified.

**Evidence stays separate from readiness.** The clean exact source passes
3,991 cases with zero failures/errors and 367 explicit optional skips. All
59 planned geometry cases now pass: 56 nonempty and three genuine empty states,
including the four separate Skin families. Mouth required original-ID ACK
recovery before its completed geometry was qualified. All 195 records stay
exact on raw native Cancel before restoration preparation; five original-only
commits and normal unsaved exit complete, with all 21 save/backup files unchanged.
The video is timing-invalid: all 3,893 decoded frames were audited
separately without dropping or retiming frames; no whole-field wipe candidate
was found, but this is not an instant/current-page or blank-free proof. A
separate quiet API-cadence sample is not displayed FPS or a matched no-mod test.
[Detailed V353 evidence and open gates](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_SHARED_LAYOUT_AND_SCROLL_VALIDATION_V353.json).

**Next checks:** qualify conditional forms/species and Styled Looks; verify surplus,
EOF and frame-budget fixes in game; repeat rendered scrolling and cadence;
then finish independent edits, link/copy/unlink, household, phone/MCCC/F11,
save/cold-load and Tray/Gallery round trips. The permanent guard stays enabled.
This candidate is not qualified for the owner's actual save.

<!-- apex-current-catalog-20261025 -->
**Earlier measured build — V352.** The complete native PositionCells interception fixes the Bracelets reproduction: 16 cards publish with no extra readiness poll. Seven category surfaces now pass 12-column/35% geometry. Head decorations then fails to settle; its data revision stays zero while position/scroll events recur. Executing the unchanged rail and Search methods reproduces two competing height writers every frame. The new shared-layout fix will retain both features, give them one authoritative native baseline, and prevent their controls from overlapping. It is still undergoing compiled checks; runtime recovery is not yet claimed.

V352 also repeats the original one-row scroll, Body sizing, width drag and overflow passes. All 195 appearance records remain exact after the failure and raw native Cancel; five original-only transactions and normal unsaved exit complete, with all 21 save/backup files unchanged. Exact clean Source `a7407b84` passes 3,950 cases with zero failures/errors and 341 explicit skip entries. [V352 native-layout and merge-feedback report](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_NATIVE_LAYOUT_AND_MERGE_FEEDBACK_V352.json). Actual-save readiness, the remaining category sweep, small-card latency and the full form/household/save/Tray matrix remain open.

**Preceding measured build — V351.** The original six-column Hair PageDown failure is corrected. A real one-row return redraws, binds and selects six entering cards, reuses the other 42, and constructs none. Body honors 12 columns and 35% requested size. A real +200/−200px right-edge drag preserves the native left attachment and all nine measured native navigation button exclusions. Body overflow PageDown, End, PageUp and Home also pass. These are functional results, not a universal instant/FPS claim.

**The broader sweep found a remaining category defect.** Base-layer cards publish, but Bracelets repeatedly replans without publishing its own current category. A real screenshot retains a short row of previous tops below the Bracelets tabs. The native generation reaches 1,234 with 2,468 revisions while Main records only 26 layout changes. Zero authenticated current cards does not mean every visible pixel was blank. The remaining 57 planned geometry surfaces are unqualified; the sweep stops at this failure.

**Small-card scrolling still takes too long.** At 12 columns and 35% size, an original Hair PageDown exceeds the ten-second native deadline. Source records a complete same-scope failure; the UUID is not replayed. A separate direct-D3D11/NVENC window recording decodes all 1,387 frames across 29.967 seconds. Ten evenly spaced samples retain the old ready artwork until a late changed page. This is useful failure evidence, not an all-frame blank-free or displayed-FPS pass. A recorded 138ms publication and the full-bank construction work remain open costs. Widening a panel also rebuilds 180 slots even when their item mapping and card transforms stay the same; that unnecessary work needs removal.

**The next fix changes the native callback boundary.** The native selectable grid calls its parent PositionCells, then unconditionally refreshes selection. Suppressing only the parent's geometry leaves that tail active. The next candidate gates the complete native override while retaining direct feed/add/sort/selection routes. It also exports fixed, saturating event-kind counters without handles, timers or a hidden service. Compiled bytecode rollback and independent adversaries pass. Whether this is the sole Bracelets cause still requires the next real game test; no completed-fix claim is made for that category.

**Preservation stays mandatory.** The five-member household cold-loads 40 native appearances and 155 named looks. All 195 captured ownership records remain exact at full CAS entry, after these failures and on raw return from native EA Cancel before restoration preparation. All five original-only transactions complete, normal unsaved exit succeeds, and all 21 save/backup files stay unchanged. The protected original is not written. These are preservation records, not 195 distinct playable forms. The permanent guard remains enabled; general save/Gallery locks are unacceptable.

**Build checks and player readiness stay separate.** Archive c013d2b6… passes independent Rust verification of 277 resources in seven packages, with 73 UI resources, 135 UI input pins and 114 Python 3.7 modules. Exact clean Source successor 371982bf passes 3,927 cases: 3,601 successful methods, zero failures/errors, and 335 explicit skip entries (326 methods plus nine classes). Eight historical cache/AST harnesses were extended through the new terminal without dropping cases or changing compiled adversaries. The original red and intermediate runs remain recorded. Source success does not make the failed game cases pass.

**Product requirements remain intact.** Keep the donor favorites/hide/right-click actions, sliders and panels, Apex 2–32 requested columns, 20–160% card size, compact placement, readable content metadata and search. Styled Looks is its genuine separate preview/page/variant widget; numbered pagination is not a thumbnail grid. Private Rust Live-storage experiments are not installed: lifetime-generation admission, named-owner coverage and compact save-index handoff remain required before shipping that path.

**Still required:** resolve the current-category replan loop; eliminate the measured small-card/full-bank and width-only delays; finish every applicable category and rendered-transition/cadence check; resolve Human-paint/Medical return and `match_hair_style`; verify independent edits, link/unlink/copy, other household members, CC Werewolf anatomy, colored/animated wings/tails and sliders; then finish CAS/Live/F11/phone/MCCC and household save/cold-load/Tray/Gallery round trips.

Evidence: [V351 scroll, category, video and household report](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_CARD_SCROLL_AND_CATEGORY_VALIDATION_V351.json), [V350 error attribution](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/apex/recover-and-harden/Reports/CAS_SCROLL_ROOT_CAUSE_V350.json). Follow [Active Player Checklist](Active-Player-Checklist).
<!-- /apex-current-catalog-20261025 -->

Updated October 24, 2026. This is the execution checklist for the current development build. An unchecked box is unfinished; retaining code or passing fixtures alone does not close a player-visible test.

**Current execution order:** remove the measured merge-induced CPU/UI stalls first, with visual-control polish in parallel. Preserve the literal donor favorites/hide/panels/sliders and Apex's 2–32 column controls. Qualify the quiet actual-game result, then finish real category copying/Undo, independent form editing and household save/Tray/Gallery gates. Permanent appearance protection and complete comparisons remain active.

**Current performance finding · V322:** Native engine measurements isolate UI binding rather than catalog enumeration: 50 selected-ID queries total**0.094 ms** while Current Outfit publication costs**885 ms combined / 98 ms maximum**. Body→Tattoo’s native catalog call costs about **5 ms**, versus **66 ms binding only six entries**. A reviewed, explicit, at-most-30-second diagnostic window forwards EA parameters and results unchanged; no background service is installed. Detailed Draw/thumbnail/super phase tracing is being built next. All 40 native appearances / 155 named looks survive cold load, and all 195 complete CAS records remain exact after the diagnostic hooks and Body → Tattoo → Hair navigation. The performance gate still fails; no actual-save release is claimed.

**Prior persistence baseline:** V292 passes the actual native Fairy reveal → Vampire Dark Form → Fairy reveal sequence with correct settled world pixels and complete household native fields. The CAS matrix completes all 42 directed native pairs on one member and every exposed form on all five members (191 switches). Its final field comparison **fails**: Human inherited hair on member five is automatically replaced with its own equipped hair during view setup, without a player hair edit. No save is submitted. V295 now passes that exact inherited-hair case in the game: eight complete Human comparisons across Vampire/Alien/Fairy binds remain unchanged, with ten automatic regenerations prevented. An actual hair edit still changes its inherited hair and outfit normally and survives Vampire/Alien round trips. The matching V295 repeat now completes all 191 selections and all 195 complete appearance comparisons with no unexpected changes: the actual Human hair edit and same-shape Fairy wing-color edit remain independent, and all other owners remain exact. The actual edited CAS return and exact two-lane disposition retain all 40 native appearances and all 155 named looks; one real disposable save also retains all 40 complete appearances. Undo reveals a remaining defect: the original outfit returns, but inherited hair regenerates from 277692 to 306960. Two normal Redos recover the exact edited Human. V300 now cold-loads all 40 native appearances and 155 named looks before and after advancing Live simulation, without native appearance restoration or save-file changes. Its metadata-only compatibility adds the exact audited V295 source hash; unknown sources and separate native-recovery restrictions remain guarded. The Undo fix and broader Tray gates remain open.

Latest evidence: V288 passes 2,848 Python tests and sixteen native targets. It retains all 40 native appearances on cold load and all 195 captured records on full-CAS entry (41.8 seconds in this session). Its actual acceptance and Live return retain all 40 native appearances before and after no-edit disposition, all 155 named looks and all twenty save/backup files. No new or changed rotated UI report appears. V287's earlier entry exceeded its timeout and remains a separate recorded failure. These are bounded observations, not a universal speed or release claim.

The donor's actual favorites handlers pass add/remove, Favorites view and All view with all 195 appearance records unchanged. A favorite survives a normal unsaved restart in V288; the original preference is then restored. Native right-click input is still unqualified. Human/CC fur off/on now passes complete scoped readbacks and visible rendering through Werewolf and Fairy round trips, retaining the chosen canine head, ears and CC and leaving the other 194 records unchanged. Existing ear/eye distortion, male defaults and Live fur rendering remain open. See [SpinningPlumbobs Collection](SpinningPlumbobs-Collection) for the supplied-file audit and animation implementation requirements.

## October 24: normal controls, persistence and the catalog regression

**The preservation contract applies everywhere:** Save, SaveAs, household loading/travel, CAS acceptance/cancel, phone/MCCC, individual Sim and household imports/exports, local Tray and Gallery. Normal controls retain EA's availability rules. Apex's permanent guard checks authenticated data at serialization; a blanket manual-review UI lock is not the solution.

**Actual persistence evidence:** V325's ordinary EA SaveAs creates a new disposable save after all five accepted household transactions settle automatically. All40 complete native appearances and 155 named looks remain exact. V327 cold-loads that save, advances Live simulation and enters fullCAS with all 195 complete records unchanged. This is a scoped five-Sim result; it does not certify every edited route, Gallery upload or fresh-ID Tray import.

**Performance/layout failure remains open:** V327 renders32 columns, but the native pool expands48 → 640 cards for 436 items and one layout takes 23,454 ms. A 12-column release also fails its old acknowledgement check because the thumb is one twip from the ideal coordinate; the exact request is retained without replay. The owner reports the wide catalog covering the Sim. The next candidate restores a compact width independent of column count, fits more cards inside it and removes repeated scale-only resets. These source fixes still require matching runtime measurements. No hitch-free or actual-save-ready claim is made.

Four additional import/export fixes reject malformed members, recheck the complete save/household after capture, prevent unloaded-Sim ID collisions and preserve recoverable WAL state if preimage capture fails. Native Gallery writer atomicity and complete native/named round trips remain separate release gates.

**V328 actual result:** the 12-column catalog now renders beside the Sim within a 706-unit compact footprint. A 6 → 12 change still takes 3,955 ms: setup 3,212 ms, binding 742 ms, positioning 1 ms, resize 0 ms. Initial controlled Hair navigation binds 436 items in 3,214 ms. A real search test finds an unresolved native ScrollerEvent class and pauses catalog updates; the class/import and compiler gate are corrected for the next candidate, but filtering is not yet qualified. All195 complete appearance records and all 21 save/backup files remain unchanged after these UI tests. The responsiveness gate stays open.

## First: switching must work

The CLI now invokes the actual EA Fairy/Dark Form test-and-queue path without scene clicks or a direct occult setter. V291 clears the stale native Fairy back-carry owner, but a later observation reaches Human: an intermediate Vampire flag is **not** a stable pass. V292 moves cleanup after the original transformation pipeline exits, so it does not interrupt remaining loot/animation cleanup. V292 now passes the actual Fairy reveal → Vampire Dark Form → Fairy reveal sequence on one household member. Both 8-second and 24-second observations retain the correct form; settled world pixels agree and the complete household native appearance fields remain unchanged. This does not qualify every transition or member. The permanent appearance guard is retained.

Profiling found repeated full-bank reads from the opt-in hair hook. Its stable read index now supplies only the enabled bit; enabled repairs retain their fresh authority checks. Small immutable byte projections have bounded hot caches without skipping native reads or full appearance comparisons. One actual Fairy → Vampire strip click measures 31 ms from queued gesture to bound owner, including 16.9 ms in the native view bind. That is a scoped measured sample, not a universal 0–1 ms claim. V292 CI passes at 5122969. The matching V295 CAS repeat now passes all 42 directed native pairs on one member and all twenty exposed forms on each of five members, with all 195 complete appearance records matching the two authorized edits. This does not qualify every Live transition, rendered mesh, or universal latency.

- [ ] Reproduce and fix Fairy → Vampire and Fairy → every other owned form in native CAS and Live. Confirm the model, selected portrait, controls and actual owner all agree.
- [ ] Exercise every directed transition, including repeated rapid selections, on several household members. Preserve each form's distinct appearance and the other members.
- [ ] Make Mermaid transformation usable in water, with Mermaid swimming and the correct tail; verify leaving water and returning to the prior form.
- [ ] Allow explicit Werewolf transformation at any time without applying Werewolf CAS idles or appearance to other forms.
- [ ] Retest Alien → Vampire → Alien, CAS acceptance/reentry, MCCC/phone CAS, save/cold-load and whole-household Tray/Gallery export/import. Keep the permanent preservation guard active.

## Human/CC Werewolf: keep the player's choices

- [ ] Repair ear/head compatibility and investigate protruding eyes using the actual selected EA/CC components. Do not remove canine components or reset the entire appearance to hide a defect.
- [ ] Validate the explicit **Human skin / no fur** and **Use Werewolf fur** choices visually. Preserve chosen head, ears, tail, claws, clothing, presets and unrelated slider values.
- [ ] Expose appropriate head, ears, fur/paint and tail selectors on Human/CC as well as the actual Werewolf form. Verify edits persist after switching.

## Animated parts and SpinningPlumbobs compatibility

Scope: only the mods supplied in the owner's SpinningPlumbobs folder. Read original archives without modifying them; record versions, dependencies, optional files and conflicts before installing a test combination.

- [x] Inventory every supplied archive and its package/script identities. Organize a readable collection manifest and link primary release information; never describe a filename date as proof of the latest release.
- [ ] Audit Animated Tails and Animated Wings, including the supplied add-on sets. Make supported animated parts selectable for Human and every occult with explicit compatibility diagnostics.
- [ ] Expose EA tails alongside supported animated tails. Verify the actual animation in CAS, F11 and Live; a still mesh or thumbnail is not animation proof.
- [ ] Qualify native CAS wing swatches and painted colors across switches and saves. A real purple/teal Fairy setup visibly retains its five color layers in Live; other gray test forms have empty saved palettes. Do not recolor existing player paint automatically.
- [ ] Check Expanded Mermaids, Fairies VS Witches, Expanded PlantSims, Divine Ascension, Underwater Diving, Occult Preferences, Unicorn Mod and the other supplied packages against Apex's form ownership and gameplay hooks.
- [ ] Fix demonstrated integration defects narrowly, preserve author functionality and document incompatible/untested combinations instead of silently overriding them.

## Literal Dynamic CAS Companion integration

- [x] Compare the supplied folder's donor with the previously reviewed Downloads package; record exact identities.
- [ ] Make the donor's actual favorites/right-click UI visible and functional alongside Apex search, columns, spacing and selection effects. Test adding/removing favorites and persistence after restart.
- [ ] Qualify the donor's hiding, saved outfits, history, background and skin/eye controls individually. Verify their data belongs to the exact Sim and form.
- [ ] Check input ownership and remove duplicate handlers. Retained donor method counts do not establish UI functionality.

## Release gates

- [ ] Native EA category Link/Unlink and directional Copy work for every pair, including tattoos and skin details, without merging identities. One shared Human per Sim.
- [ ] All household members retain category, preset, slider, paint and color edits across actual form changes, CAS exit, save/reload and Tray import.
- [ ] Measure CAS selection/category switching and Live pie-menu responsiveness with and without Apex; fix regressions and publish measured values. Do not promise impossible universal latency.
- [ ] Complete the existing [Roadmap & Verification](Roadmap-and-Verification) and [open issues](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/issues), with concrete evidence for each closed gate.

Current status: **development candidate; actual-save release qualification is open.** The exact native Live Dark Form case now passes in both directions on one member; retain every broader release gate until its own evidence passes.


### October 24: pointer timing, palette controls and the open Undo gate

Six actual CAS strip selections (Human, Alien, Vampire, Fairy and Fairy Alternate) settle on their exact owners in 31–56 ms with native link/copy panels visible. Queue handlers alone measure 0 ms at 1 ms clock resolution. A member change still measures 1,624 ms / 44 frames; no universal 0–1 ms or completed performance claim is made.

The native wing swatch and layer picker work after an empty gray palette: selecting a valid swatch enables all five layer controls, and a real purple layer edit survives two Vampire round trips while Human stays exact. The complete palette Undo gate remains open. V302 also cold-loads all 40 native appearances and 155 named looks and retains all 195 complete records on automatic full-CAS entry.

The native pre-action genotype correction is partial. A deliberately mismatched inherited/equipped Human hair test still fails exact Undo restoration. Its first original Undo has no complete native field effect and is retained unresolved by the CLI; it is not replayed. Two separately recorded native Undo button operations also fail to restore the exact starting state. All regression edits are discarded without saving before the next performance build.

V303 removes avoidable ACK/reset waits from the bounded member bootstrap and disables batching on its dedicated loopback streams. The Timer still owns command execution and readback, and idle CAS gains no frame polling. Actual measurements are required before this box can be checked.


### V303 matching repeat and the next native-menu build

The matching V303 repeat passes 191 selections: all 42 directed native pairs on one member and all twenty exposed forms on every one of five members. All 195 complete appearance records remain exact, with no save-file changes. Three actual strip clicks settle in **45–69 ms**, including **26.77–31.94 ms** in the native bind. Their input queue handlers alone measure 0 ms at 1 ms resolution. This does not establish every Live transition or rendered mesh.

Member setup still fails its speed target: five actual portrait clicks measure **1,621–2,001 ms**. Removing connection errors did not solve that delay. The next build pre-stages each exact member’s read-only menu against its captured native graph, allowing UI-thread presentation while the separate CLI handshake finishes. It retains one shared Human, exact owner/token checks and the permanent preservation guard. This architecture is implemented and being qualified; it is not yet a measured performance win.

The purple Fairy layer survives two Vampire round trips without changing Human. The CLI Undo readback still fails because it assumed numeric selected colors; EA actually returns swatch-ID strings and resolves them through its palette. That projection is now corrected in the next build, which still needs actual Undo qualification. The original unresolved Undo is never replayed. The V303 test edits are discarded without saving; all twenty save/backup files remain unchanged.

### V306/V307: full household repeat and measured local presentation

V306 repeats **191 actual full-CAS selections**, all 42 directed native pairs on the fifth member, and all twenty exposed forms on every one of five household members. All **195 complete appearance records** and all twenty save/backup files remain exact. Actual Vampire/Human/Alien pointer clicks take **31–38 ms**. Member presentation still takes **1,405–3,556 ms**, so that build does not qualify the speed target.

V307 builds the prepared form catalogue and EA link/copy panel from the exact opened native lease before the separate Source handshake. It retains one shared Human, independent native owners, native group/member/scope/model checks, claimed-command isolation and the permanent preservation guard. All five actual member clicks now finish on one frame in **737–854 ms**. Actual Vampire/Human/Alien form clicks take **31–43 ms**; queue handlers alone measure 0 ms at 1 ms resolution. **The member speed target remains open.** The next step is to measure the delay before the first frame and the local menu, pair and icon publication costs.

The matching sources pass **2,912 Python tests and nineteen native targets**. Cold reload retains all forty complete native appearances and 155 named looks, including after Live simulation advances. Automatic full-CAS entry retains all 195 records. Native kind/owner checks do not substitute for every special-form mesh, shader or animation test.

The actual native wing UI applies green swatches and a purple layer; the complete Fairy edit survives two Vampire round trips and Human stays exact. Correctly resolving EA swatch IDs acknowledges the first color Undo. The second Undo has no verified appearance change, remains unresolved, and is not replayed. An existing empty palette still starts gray; default-color repair and complete paint history remain open. The V306 edits were discarded without saving.

- [ ] Meet the member-switch speed target with measured actual clicks, including the delay before the first frame.
- [ ] Restore the exact legacy inherited/equipped hair state through Undo.
- [ ] Complete actual paint history and initial empty/gray wing defaults without silently rewriting saved edits during navigation.
- [ ] Complete edited MCCC/phone/F11 and native whole-household Tray/Gallery round trips.
- [ ] Finish special-form meshes, head/ear/fur/tail behavior, every preset/slider and the installed SpinningPlumbobs animations.
- [ ] Measure Live interaction/pie-menu and large-CAS-category responsiveness against the matching game baseline.

Current status: **development candidate; actual-save release qualification remains open.**

### V308: profile the real member delay

The complete V307 repeat passes all 191 selections, all five members and all 195 complete records, with all twenty save files unchanged. V308 cold load and normal full-CAS entry also retain the forty native appearances, 155 named looks and all 195 records.

V308 passes **2,915 Python tests**, including all 73 EA permission tests. Its bounded counters show **700–1,504 ms before the first frame** in four member samples and **205–319 ms publishing the native pair panel**. Icons and drawing cost only 0–2 ms. The fifth member misses the bounded local bootstrap again. Regression tests were running concurrently, and this does **not** qualify the speed target. Direct Vampire/Human/Alien clicks take 28–57 ms.

Next: retain complete actual hybrid portrait rows before EA filters them; keep the permanent observer; avoid rebuilding unchanged EA copy/link filter definitions; repeat real pointer timings and appearance comparisons. Counts and native kind checks still do not qualify every special-form mesh or shader.

EA's exact UIA permission control now revalidates the current Sims handoff in a read-only child immediately before Invoke. This handles the blank Qt capture case without automating Windows UAC or requesting foreground activation. The actual V308 launch succeeds on its first attempt.


### V309 withdrawal and V310 native widget cache

The V309 whole-method selector experiment **crashed during full-CAS entry** before its handshake/inventory completed. It is withdrawn. The previous native handler is restored; the failed source and changed crash bytes are retained privately. All twenty save/backup files remain exact. All five captured checkpoints were archived as metadata only, with the original bank preserved. This is not a successful CAS return or save/reload result.

V310 retains EA's original handler and artwork. It reuses an existing link/copy panel only after a fresh check agrees on the exact Sim, both independent owners, selection, generation, link state, category mask and directional labels. Changing any of those refreshes the controls. The extended EA category definitions are retained within the current movie, and the permanent typed-pair observer remains active.

The matching candidate passes **2,918 Python tests**. Its cold load retains all forty native appearances and 155 named looks after Live simulation; normal full-CAS entry retains all 195 complete records. Actual native Vampire/Human/Alien clicks settle in **35–65 ms**. All five actual household-member clicks show the proper EA link/copy controls in **745–998 ms**, with **111–147 ms** measured publishing the pair controls. These samples still fail the member responsiveness target. They do not establish universal 0–1 ms operation or a comparison against an unmodified game.

The expanded run is in progress: **355 selections**, all 42 directed native pairs separately on all five members, Fairy Alternate and Human/CC Werewolf regression legs, and all twenty exposed forms per member. Keep that gate open until the complete comparison passes. Native owner/kind checks do not substitute for actual lifestate meshes, shaders or animations. Native Fairy/Dark Form interactions and a complete household return to Live follow this run; whole-household Tray/Gallery and the other open release gates remain required.


### V310 completed switching run and V311 performance failure

The V310 matrix completed **355 CAS selections across all five members**, including every directed native pair, actual alternate-owner regression legs and all twenty exposed choices per member. All 195 complete captured records remained exact. CAS acceptance retained all forty native appearances before the guard disposition, and all 155 named looks remained exact. A separate explicit Apex Live run completed **45 selections** across the household. Every existing appearance field and outfit row remained unchanged; EA appended one runtime Spellcaster outfit, so whole-record equality is not claimed for that run. The native Fairy interaction was refused by EA's swim-posture test before enqueue; that native interaction is still unqualified.

V311 passes **2,926 Python tests**. Its native EA pair-widget update takes **0–1 ms** once the member event reaches the panel, but actual member clicks still take **605–1,023 ms**. Explicit Live switches take **4,075–4,146 ms**. These are failures of the responsiveness goal, not instant switching. The actual category-link test passes Alien, Vampire and Mermaid, then rejects Spellcaster tattoo-link → hair-unlink because EA's detached importer reorders unrelated outfits. The complete comparator blocks publication; it has not been relaxed. Normal CAS cancellation retains all forty complete native appearances. The session closes without saving; all twenty save/backup files remain exact.

V312 is built to avoid re-encoding unchanged historical receipts, reuse exact whole-file lock decisions, and archive inactive diagnostic history through verified content-addressed storage. A private-copy check reduces this bank from **12,979,465 to 3,094,726 bytes**, with current named looks and recovery records unchanged. Its no-change category path deep-copies the destination rather than invoking EA's unrelated outfit importer; changed copies still require the full strict readback. All **19 native tests** pass. Actual-game performance and the original Spellcaster case must pass before calling these fixes qualified. Keep actual-save, category-edit, special-form visual and Tray/Gallery gates open.


### V312 completed Live matrix; V315 verification pending

V312 completes **230 Live selections**: every directed native pair separately on all five Sims, followed by extra Fairy → Vampire → Fairy return legs. Every existing appearance field and outfit row remains exact, as do all 155 named looks. Native category-9 outfit additions are retained and separately classified; this is not a claim of complete original-byte equality. Full CAS then retains all 195 captured records. Actual member clicks measure **631–749 ms** in this pass; the pair-panel update itself measures **1–2 ms**. The initial uncontended Live measurements improve to **1.47–2.04 seconds**, which still fails the speed goal.

The original Spellcaster tattoo-link → hair-unlink case fails again: the no-change deep copy itself changes category traversal. Publication remains blocked. Normal CAS cancellation retains all forty complete appearances, and all twenty disk save files remain exact. The process is later observed absent before another exit-confirmation input; the exit cause is unqualified, and no input is replayed. Captured metadata is archived with the original bank preserved.

V313's archive-directory batching passes **2,935 tests**; V314's complete-byte write acknowledgment and exact-type checks pass **2,942 tests**. These are combined in V315. The new native path preserves the destination's independent category-chain order after EA's head-insert copy/import, with every outfit payload unchanged. It validates the full map before linking any detached node, rejects source aliases/cycles/foreign categories and handles immutable empty buckets without writes. The original strict appearance comparator remains. All **19 native targets**, **26 seal tests** and **26 upgrade tests** pass. The next actual-game run must verify both the original failed pair operation and switching speed. Actual-save readiness and the other release gates remain open.


### V319: performance-first merge, with parallel visual QA

Apex retains the donor panels, favorites/hide controls and sliders. Apex owns the clothing geometry and its dedicated **2–12 column slider**. Eight narrow donor adapters preserve their original fallback bodies while routing active clothing-layout controls into one geometry owner. Current Outfit refreshes coalesce, run in bounded UI slices and verify the exact current Sim/form/outfit before publishing. Stale or partially published cards are masked rather than becoming actionable for another form.

The DLL now includes an **edition-2024 / Rust 1.99** appearance worker using a bounded Rayon pool: **one or two threads, four in-flight snapshots maximum**, copied immutable bytes, no game pointers, game API calls, rendering or disk access on those workers. All **33 Rust tests** and **20 native test targets** pass. Sixty-four generated complete packets match the independent existing C++ canonicalizer; malformed, foreign, replaced and excessive requests are tested. A synthetic 4 MiB test reduced caller work from 5.20 ms synchronously to 0.62 ms submitting, with 3.08 ms on a worker. That fixture exceeds the current native capture limit and is **not a game-FPS claim**.

Actual V318 cold load retains all **40 native appearances and 155 named looks**, and full CAS retains all **195 complete records**. Its real 17,733-byte snapshot takes **0.636 ms to capture/submit and 0.067 ms to normalize/hash off-thread**. The initial Current Outfit pass also records a **682 ms work slice / 2,048 ms total refresh**, while native GPU tests were running concurrently. That spike is retained as a failed responsiveness observation; it cannot identify the engine call or qualify uncontended FPS. V319 adds separate per-job/lifetime timing for selected-ID queries, product lookup, category filtering, eye color, feed publication, cell positioning and final layout.

Preview HLSL now compiles during the build into embedded DXBC. Switching scenes on the same GPU device reuses immutable vertex/pixel shaders and input layout. GPU skinning and render-state isolation remain; readback tests produce identical pixels after reuse. Actual preview speed remains a separate runtime gate.

V315's eight native pair-setting checks passed, but its real selected-category copy still refused because a unique detached destination record was absent; **no appearance was published**. Real copy/Undo/linked edits and the broader edited-household/save/Tray/Gallery gates remain open. This is a development candidate, **not an actual-save release or a zero-hitch claim**.

**Current order:** finish quiet per-phase profiling and remove the remaining atomic stalls; run visual-control QA alongside that work; retain all appearance guards; then finish the remaining persistence and compatibility gates. CPU/GPU utilization alone is not success.


### V321/V322: measured native engine path and exact ownership

V320’s quiet repeat still fails:588 ms maximum feed publication and872 ms maximum frame interval. V321 reuses card control trees and publishes one full product per turn. Its first Current Outfit pass lowers the maximum slice to117 ms, but total refresh takes 2,366 ms. An actual second-member portrait click reuses 19 cards; its subsequent refresh takes 1,231 ms with 126 ms maximum slice. The entire capture contains a 3,855.9 ms frame interval and a 3,041 ms member-notification-to-first-frame delay. That remains a failure, not an instant-switching result. All 195 complete appearance records remain exact after the member change.

V322 adds explicitly scoped, patch-pinned native service timing. Actual Current Outfit enumeration is fast:50 selected queries total 0.0938 ms, color families 0.0955 ms and color-list 0.0935 ms. Publishing 19 cards still costs 885 ms / max 98 ms. Body→Tattoo catalog calls total 5.1536 ms, while six tattoo cards require 66 ms UI binding; a 176-row Body catalog requires 226 ms binding. The next intervention targets retained native card Draw/thumbnail/super work. Suitable copied-byte CPU work already runs on bounded Rust workers; GPU preview shaders compile offline. Increasing utilization without removing the measured blocking span would not establish a win.

The parallel correctness pass fixes queued Saved Outfit/Remove consumers to await an exact fresh Sim/form/outfit view, cancel stale context/dialog intent, and guard the one physical persistence sink shared by named and anonymous handlers. Toolbar capture prevents donor popup teardown from intercepting owned controls. Column/thumbnail geometry changes no longer invalidate appearance products. Offline/serialized fixtures pass; actual Save/remove UI remains unqualified.

V322’s cold load retains all 40 native appearances and 155 named looks. Normal full-CAS entry and a later complete 195-record comparison after the engine timing hooks and Body → Tattoo → Hair navigation pass; all 20 save/backup files remain unchanged. These are preservation observations without an appearance edit or save. Full independent edits, real changed-category copy/Undo and whole-household save/Tray/Gallery remain open. Every Sim keeps its own native and named owners; no test-household appearance or identity is a runtime rule.


### V323 diagnostic regression withdrawn; V324 requires actual qualification

The full V323 offline suite passes 2,990 tests, but the actual diagnostic build produces null-object card Draw errors and zero usable samples. It is withdrawn. The bytecode reassembler omitted unconditional-jump relocation, and its original verifier repeated that mistake. V324 independently checks every jump/conditional destination and marker value stack, preserves the native scope prologue and inspected Function receiver, and makes callback disposal owner-specific. New serialized corruption/ABI fixtures pass; this does not close the actual UI gate.

All 195 complete appearance records remain exact after the errors, and all 40 native appearances remain exact after actual CAS cancellation. Every one of the 20 save/backup files stays unchanged; no appearance edit or save is submitted. The next run must demonstrate callback_active, nonzero actual Draw samples, no new UI exceptions and complete ownership retention before phase timings are usable. Native Save/remove, real changed-category copy/Undo, persistence and Tray/Gallery remain open.
