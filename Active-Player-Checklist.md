# Active player checklist

Updated October 24, 2026. This is the execution checklist for the current development build. An unchecked box is unfinished; retaining code or passing fixtures alone does not close a player-visible test.

**Current execution order:** measure the V303 member-handshake changes and form switching, qualify Fairy palette history in a fresh runtime, finish exact legacy Undo restoration, then complete the household/Tray and Companion/animated-part gates. The actual native Live Fairy/Dark Form test is qualified on one member; it does not establish every transition.

**Latest runtime:** V292 passes the actual native Fairy reveal → Vampire Dark Form → Fairy reveal sequence with correct settled world pixels and complete household native fields. The CAS matrix completes all 42 directed native pairs on one member and every exposed form on all five members (191 switches). Its final field comparison **fails**: Human inherited hair on member five is automatically replaced with its own equipped hair during view setup, without a player hair edit. No save is submitted. V295 now passes that exact inherited-hair case in the game: eight complete Human comparisons across Vampire/Alien/Fairy binds remain unchanged, with ten automatic regenerations prevented. An actual hair edit still changes its inherited hair and outfit normally and survives Vampire/Alien round trips. The matching V295 repeat now completes all 191 selections and all 195 complete appearance comparisons with no unexpected changes: the actual Human hair edit and same-shape Fairy wing-color edit remain independent, and all other owners remain exact. The actual edited CAS return and exact two-lane disposition retain all 40 native appearances and all 155 named looks; one real disposable save also retains all 40 complete appearances. Undo reveals a remaining defect: the original outfit returns, but inherited hair regenerates from 277692 to 306960. Two normal Redos recover the exact edited Human. V300 now cold-loads all 40 native appearances and 155 named looks before and after advancing Live simulation, without native appearance restoration or save-file changes. Its metadata-only compatibility adds the exact audited V295 source hash; unknown sources and separate native-recovery restrictions remain guarded. The Undo fix and broader Tray gates remain open.

Latest evidence: V288 passes 2,848 Python tests and sixteen native targets. It retains all 40 native appearances on cold load and all 195 captured records on full-CAS entry (41.8 seconds in this session). Its actual acceptance and Live return retain all 40 native appearances before and after no-edit disposition, all 155 named looks and all twenty save/backup files. No new or changed rotated UI report appears. V287's earlier entry exceeded its timeout and remains a separate recorded failure. These are bounded observations, not a universal speed or release claim.

The donor's actual favorites handlers pass add/remove, Favorites view and All view with all 195 appearance records unchanged. A favorite survives a normal unsaved restart in V288; the original preference is then restored. Native right-click input is still unqualified. Human/CC fur off/on now passes complete scoped readbacks and visible rendering through Werewolf and Fairy round trips, retaining the chosen canine head, ears and CC and leaving the other 194 records unchanged. Existing ear/eye distortion, male defaults and Live fur rendering remain open. See [SpinningPlumbobs Collection](SpinningPlumbobs-Collection) for the supplied-file audit and animation implementation requirements.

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
