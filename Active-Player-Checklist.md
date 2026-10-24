# Active player checklist

Updated October 23, 2026. This is the execution checklist for the current development build. An unchecked box is unfinished; retaining code or passing fixtures alone does not close a player-visible test.

**Current execution order:** finish the Human/CC fur, animated-part and literal Companion work, then return to the reported Live interaction failure. The owner clarified that choosing **Dark Form in Live while Fairy was active** failed. Immediate CLI form selection is a different entry path and does not close that bug.

Latest evidence: V288 passes 2,848 Python tests and sixteen native targets. It retains all 40 native appearances on cold load and all 195 captured records on full-CAS entry (41.8 seconds in this session). Its actual acceptance and Live return retain all 40 native appearances before and after no-edit disposition, all 155 named looks and all twenty save/backup files. No new or changed rotated UI report appears. V287's earlier entry exceeded its timeout and remains a separate recorded failure. These are bounded observations, not a universal speed or release claim.

The donor's actual favorites handlers pass add/remove, Favorites view and All view with all 195 appearance records unchanged. A favorite survives a normal unsaved restart in V288; the original preference is then restored. Native right-click input is still unqualified. Human/CC fur off/on now passes complete scoped readbacks and visible rendering through Werewolf and Fairy round trips, retaining the chosen canine head, ears and CC and leaving the other 194 records unchanged. Existing ear/eye distortion, male defaults and Live fur rendering remain open. See [SpinningPlumbobs Collection](SpinningPlumbobs-Collection) for the supplied-file audit and animation implementation requirements.

## First: switching must work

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

Current status: **development candidate; actual-save release qualification is open.** Return to the exact Live Dark Form interaction after the current work; do not substitute a direct switch pass for that test.
