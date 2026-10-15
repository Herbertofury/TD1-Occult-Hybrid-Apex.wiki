# Apex: concrete integration findings, 2026-10-15

Status: static source research. No Apex/game execution, package modification, or live-Sim writes. Public repository snapshots may lag the developer's local build.

## 1. Exact Tray dependencies require a stronger contract than candidate scanning

TS4MM's TrayCcAnalyzer scans raw little-endian IDs and varints at every byte offset, indexes by instance rather than full TGI, and omits IDs <= uint.MaxValue. It includes enabled and disabled providers. This is useful candidate discovery, but not proof that a specific Sim/form/outfit equips the resource, or which package wins. Its own format-specific parser coverage should not be confused with this heuristic.

Apex should expose separate confidence states: parsed direct reference, transitively resolved dependency, ambiguous provider, heuristic candidate, unresolved and unsupported schema. Store the exact source file/resource and field path, Sim identity, occult form, outfit category/index, and body slot alongside a match. For full-TGI resources use full keys; where a schema stores only an instance, constrain resource type from the field semantics and keep remaining ambiguity visible. Never automatically copy/delete CC based on a heuristic match.

Tests: unrelated numeric field equal to a CAS ID; identical instance across resource types/groups; disabled and enabled duplicates; missing base mesh; small numeric IDs; merged packages; same item in two forms with different swatches; incomplete Tray siblings. Unknown fields must survive supported edits. A schema mismatch must disable unsafe writes, not silently flatten the form.

Source: https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM/blob/716a38e4e2abc3ee19deafdd7dc9f2e1195f6a0c/src/Sims4ModManager.Core/Tray/TrayCcAnalyzer.cs

## 2. Use an existing translucent-thumbnail decoder, with defensive boundaries

LlamaLogic exposes DBPF resource retrieval and translucent-JPEG-to-PNG APIs, including async forms. Its image implementation handles a JPEG color image plus an ALFA PNG payload and validates matching dimensions. This is a concrete integration candidate for authentic catalog thumbnails rather than fabricated preview icons. Availability is not a guarantee that a given EA CAS part contains an embedded thumbnail; retain a separately labelled game-generated preview path and clear missing-image state.

Apex's adapter should sniff the actual encoding, bound compressed/decompressed byte and pixel counts, handle malformed segment lengths, preserve alpha/color semantics, and contain decoder errors per item. Cache decoded previews by resource identity, winning-provider fingerprint, decoder version and requested display resolution. Never rescan all Mods or upload every image when F11 opens. Keep source package images unchanged. Test transparent hair edges on light/dark backgrounds, packed JPEG without alpha, PNG, corrupt APP0/ALFA data and missing resources. Queue visible thumbnails first and bound concurrency/memory.

Sources:
- https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Packages/DataBasePackedFile.cs
- https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Packages/Formats/Ts4TranslucentJointPhotographicExpertsGroupImage.cs

## 3. Preserve the complete form/outfit tuple

The inspected Outfits protobuf schema includes aligned parts, body types, color shifts, object/layer IDs, flags and titles. Its occult schema separates membership, current/pending type and stored per-occult appearance; stored appearance includes outfits, genetics, skin tone, voice and custom tattoo/creator data. These are schema leads, not proof of the user's current game ABI.

Use a version-qualified descriptor from the actual installed game for the authoritative bridge. Copying only CAS part IDs is insufficient: preserve alignment and absent/default distinctions, retain unknown fields, and edit only the requested tuple. Include custom tattoo and creator fields in round-trip tests. Represent special role/trait states separately where they are not genuine OccultTracker forms; do not invent a bitmask entry for every special Sim type. Bind UI commands to a revision token so switching active Sim during async loading cannot apply changes to the wrong Sim.

Sources:
- https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Protobuf/Protos/Outfits.proto
- https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Protobuf/Protos/SimObjectAttributes.proto

## 4. Shared index acceptance criteria

This extends the owner's approved standalone, reusable incremental-index requirement; it is not a new competing scanner.
- One physical package-index pass serves Tray, CAS library, slider/conflict inspector and Foundry.
- Index generation is immutable to readers. Changed files are parsed into a new generation; atomically publish it after validation.
- File watchers are hints. Handle coalesced changes, overflow, rename and partial writes; reconcile only affected roots when possible. Explicit repair scans remain available.
- Resource ownership is one-to-many. A collision is not necessarily an error, and winning load order must be established rather than guessed from filename sorting.
- All performance counters must distinguish package opens, bytes read, resources decoded, cache hits and rescans. Warm reopening F11 should not repeat package enumeration or thumbnail decoding.
- For small edits, publish only affected-resource invalidations. Cancellation must release file handles and GPU previews without discarding newer requests.
- Maintain a versioned headless API/CLI with the same underlying index; avoid launching separate community GUIs for each operation.

## 5. Implementation priority

P0: truthful image provenance and exact/heuristic dependency labels; transactional per-form editing with unknown-field preservation.
P1: shared incremental index, visible-item thumbnail budget, structured slider-source/conflict graph.
P2: authentic game-generated previews and deeper special-form tooling after game-version-qualified tests.

Do not claim all community tools are integrated or F11 is CAS-equivalent yet. Public Apex documents already require canonical appearance state, safe copy/undo and no per-frame wardrobe scans; these findings refine how to satisfy that design.

Apex source baseline: https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/tree/fec52b1032ef17561f107d284a1ed180ad6671a9


---

# Real CC thumbnail evidence for Apex

2026-10-15. Reused an existing audited user-provided CC corpus inventory and read only thumbnail payload offsets from its retained nine-package subset. No full Mods rescan, source-package writes, game execution or Accelerator test restart.

## Measured static-data results

Across the existing 369-package inventory, 15,988 CASP resources span versions 42, 43, 44, 46, 49 and 50. There are 5,475 CAS-part-thumbnail resources and two body-part-thumbnail resources. These counts are not one-to-one coverage: swatches can share images and resource ownership must be resolved. Of 366 packages containing CASP resources, one lacks both of those embedded thumbnail types; this does not prove the game cannot generate its preview.

For the retained nine-package subset:
- 34 thumbnail resources, representing nine unique decoded payload hashes.
- All 34 contain ALFA PNG payloads.
- 32 are 104×148; two are 400×569.
- All stored and decoded payload hashes match the prior audit.
- All JPEG color images and PNG alpha images decoded with Pillow 12.3.0, and their dimensions agree.
- All 34 have extra bytes between an APP0 segment boundary and the next JPEG marker. A strict homemade marker walker initially rejected them; the established image decoder accepts them. Treat this as a real compatibility fixture, not a reason to delete/rewrite the images.

The diagnostic walker records these gaps; it is not proposed as a production security-hardened JPEG decoder. No claim is made that Pillow matches the game's color compositing or that the C# integration has been executed.

## Direct product implications

1. Preserve the native portrait aspect ratio. Do not stretch 104×148 thumbnails into square tiles; use correct fit/crop policy and transparent backgrounds consistent with CAS.
2. Decode the actual ALFA transparency. Opaque JPEG-only rendering loses the intended cutout. Verify against in-game CAS on light and dark backdrops before declaring visual parity.
3. Deduplicate decoded preview storage by image hash while keeping separate resource/swatch/provider mappings. The sample's 34 resources collapse to nine unique image payloads; this is a sample observation, not a universal memory or FPS percentage.
4. Cache failed-decoder outcomes by provider fingerprint and decoder version so one problematic item does not repeatedly stall F11, but invalidate after a file update or decoder repair.
5. Test every observed CASP version. A parser that understands only one header layout will silently hide or miscategorize real content.
6. Handle missing embedded previews explicitly and queue authentic game-generated previews when supported; don't claim that a random texture from the package is the CAS image.

Original analysis utility: `inspect_existing_thumbnail_samples.py`. Evidence: `retained-thumbnail-inspection.json`. Source files are retained privately; only aggregate observations are published. The inventory predates this analysis, so it is evidence about that corpus snapshot rather than the user's current entire Mods folder.


---

# Shared index: measured offline prototype

2026-10-15. Original Python/SQLite prototypes ran in the cloud workspace. No Apex integration, game execution, Accelerator executable, package mutations or user-computer activity. These are database timings, not FPS or Sims loading-time results.

## Existing audited CC metadata

The prototype imported prior JSON index metadata for 369 packages and 31,121 resource occurrences. It opened zero package payloads. The database preserves all providers for each full TGI, including five ambiguous keys; it does not guess a winning load order.

SQLite 3.53.1 in this environment:
- JSON metadata → database: 0.320 seconds.
- Database size: 1,302,528 bytes.
- 2,000 deterministic warm exact-key queries: p50 3.199 microseconds, p95 4.511 microseconds, p99 74.976 microseconds.
- 4,193 provider rows returned, illustrating that an exact-key match can have multiple providers.
- Generation snapshot and failed-write rollback probes passed.

## Synthetic scale and invalidation

A separate synthetic fixture models 100,000 files and 1,000,000 resource rows. This is generated metadata, not a scan of real files or a terabyte of CC.
- Database construction: 1.700 seconds; database size 61,648,896 bytes.
- 2,000 warm exact-key queries: p50 4.767 microseconds, p95 7.251 microseconds, p99 26.930 microseconds.
- Replacing 1,000 rows belonging to 100 changed synthetic files: 2.987 milliseconds in one transaction.
- A reader with an open snapshot continued seeing the old rows while the writer committed new rows. After starting a new read snapshot, it saw the new rows.
- An injected failed deletion rolled back and preserved the original rows.

These are single controlled runs on this cloud host. OS caches were warm; there is no cold-disk, contention, Windows-filesystem or real UI result. The different p99 values are not a meaningful cross-fixture speed comparison.

## What this supports

Apex/Foundry can share a persisted exact-resource index rather than re-open every package when a panel asks for an item. SQLite is a concrete interoperable candidate, not a mandatory replacement for an already better existing core. Preserve all TGI providers, expose generation-qualified reads and transact changed-file replacements. Route live CAS, Tray, sliders and thumbnails through the same index contract.

Do not rebuild the database at every F11 open. Do not treat these timings as initial parsing of all mod bytes. Initial discovery, package-index extraction, fingerprinting, load-order resolution, filesystem event recovery, thumbnail decoding and the native bridge still require implementation and measurement.

## Integration qualification

- Exactly one changed package should trigger exactly one package-index refresh, with explicit exceptions for dependent resources and load-order changes.
- Partial writes, renames, missing files and watcher overflow must produce bounded invalidation/reconciliation, not silent stale data.
- Long-lived readers must not indefinitely retain old WAL pages; end transactions at clear UI/request boundaries.
- Performance tests must include mixed read/write activity, cancellation, large provider chains, thumbnail misses and process restart.
- Unknown package/schema versions remain visible with a diagnostic state; never omit content to make the index appear fast.

Original reproducible utilities: `probe_shared_index.py`, `probe_incremental_index.py`. Results: `shared-index-probe.json`, `synthetic-index-probe.json`. The database files are research artifacts and are not production package manifests.

References: https://sqlite.org/wal.html and https://sqlite.org/isolation.html


---

# F11 slider inspector: schema details to preserve

2026-10-15. Static schema research, not an Apex runtime test.

EA's historical developer explanation identifies sculpt IDs and modifier key/amount pairs in facial customization data. The inspected newer LlamaLogic PersistenceBlobs schema also includes separate aged-face and aged-body modifier lists. Reading only the two lists shown in the old forum example can therefore miss data in a newer schema. Qualify the schema against the actual game build before applying this model to live Sims.

## Proposed inspector contract

- Display raw modifier IDs, float values, source list and selected Sim/form revision even when a friendly slider name cannot be resolved.
- Distinguish face, body, aged-face and aged-body data; don't merge equal IDs from separate semantic lists without an explicit rule.
- Link a friendly control to its HOTC/SMOD/morph dependency graph when supported. One control may use several modifiers; a raw coefficient is not automatically a single UI slider position.
- Show source providers, authoritative winner if established, overrides and ambiguity. An equal resource key is a conflict candidate, not proof of visible breakage.
- Preserve float representation and all unedited/unknown fields on round trips. Do not clamp every coefficient to a guessed universal range or discard zero/negative values as invalid.
- Keep inherited/genetic appearance and current active appearance separate unless the action explicitly requests both.
- Refresh the selected Sim/form after a version-qualified change notification; no periodic full-world scans. Use request/revision IDs so late replies cannot overwrite a newly selected Sim.

## Targeted regression fixtures

1. A synthetic document with distinct coefficients in each supported list, including equal IDs in different lists.
2. A version with additional unknown fields; change one known value and prove the unrelated serialized data survives.
3. Missing/disabled provider with a still-stored coefficient: show unresolved provenance without silently resetting the Sim.
4. An age transition and occult-form switch followed by save/reload; compare semantic snapshots.
5. A control whose positive and negative directions use different modifier resources, plus a preset that changes several values at once.

This extends the existing missing-slider/conflict requirement. It does not establish that the current Apex bridge reads these lists or that every special occult state uses the same appearance storage.

## Community renderer qualification

A July 2026 SimRipper issue reports an array-bounds failure with a particular custom hair in build 3.14.2.11. Treat it as a fixture lead, not an independently reproduced current defect or a reason to reject the project. Any adopted rendering/parser subsystem should isolate failures per item, validate layer/index bounds, retain the original appearance and show a diagnostic instead of crashing the entire F11 session. Reusing community work should include its tests, format-version checks and license requirements, not just the happy-path renderer.

Sources:
- https://forums.ea.com/discussions/the-sims-4-mods-and-custom-content-en/accessing-cas-modifiers-from-script/1651115
- https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Protobuf/Protos/PersistenceBlobs.proto
- https://github.com/CmarNYC-Tools/TS4SimRipper/issues/108


# Ghost CAS support: build on current game capability

2026-10-15. Documentation research; no live-game operations.

EA's current Ghost guide documents creating ghosts in CAS, choosing cause of death, and toggling the ghost overlay to preview living versus spectral appearance. It also states that all occult types can become ghosts. Some options depend on installed packs, and Life & Death adds ghost-specific outfits and color controls. Therefore Apex should not be designed around an assumption that current CAS only offers vampire/alien-related appearance controls.

Source: https://help.ea.com/en/articles/the-sims/the-sims-4/sims-4-ghost-guide/

## Implications for Apex

- Reuse the existing version-qualified CAS ghost-preview and appearance capabilities where available. A preview overlay toggle must not accidentally invoke death, resurrection or household transfer.
- Preserve ghost state alongside the underlying occult combination. Do not implement one mutually exclusive selector that erases vampire/alien/werewolf/etc. membership when Ghost is selected.
- Keep appearance copy, death/cause changes, powers/progression and household/lifecycle actions as separate scopes with explicit diffs.
- Validate ownership and relationships of associated gameplay objects when a true lifecycle operation is intentionally requested. An ordinary outfit/skin edit must not rewrite them.
- Feature detection should distinguish base-game functionality from installed-pack enhancements, with truthful unavailable states. Additional Apex-supported capabilities can be developed explicitly rather than falsely reported as native.

## Regression scenarios

1. Hybrid ghost: edit one outfit, switch its underlying occult presentation, save/reload; membership and unrelated forms remain intact.
2. Living/spectral preview toggle: no unintended change to live/dead state, household membership, powers or progression.
3. Copy appearance from a ghost to a living Sim with appearance-only scope: recipient remains living and its unrelated state is unchanged.
4. CAS cancel versus commit while ghost overlay is active.
5. Pack absent/present, including a saved reference to content from a missing pack; retain data and report the missing dependency.

Scarecrow, Grim Reaper roles, PlantSim and other special states still need their own current-game capability inventory. This source does not establish that they share the ghost API or can safely be represented by arbitrary occult flags.


# Conflict inspector: distinguish tooling metadata from gameplay overrides

2026-10-15. Read-only reanalysis of the existing 369-package audit, without reopening package payloads or running the game.

The five repeated full TGI keys in this corpus are not five proven gameplay conflicts:

| Resource type | Providers | Distinct decoded hashes | Interpretation |
|---|---:|---:|---|
| 3453CF95 (RLE2 image) | 4 | 1 | Identical decoded content; preserve all provenance, avoid alarming duplicate warnings |
| 00B2D882 (image) | 4 | 2 | Differing payload candidate; actual references and load precedence still needed |
| BA856C78 (RLES image) | 2 | 2 | Differing payload candidate; not automatically a visible defect |
| 7FB6AD8A (S4S merged-package manifest) | 147 | 147 | Tooling metadata, not 147 competing CAS items |
| 0166038C (Name Map) | 2 | 2 | Name metadata; do not label as broken slider/mesh without dependency evidence |

All five keys have group and instance zero in this audited sample. Do not globally discard zero IDs: retain the full key, type semantics and source. Conversely, don't feed package-local tooling metadata into an undifferentiated global gameplay-winner warning.

The source ResourceType enum explicitly marks S4sMergedPackageManifest with ResourceToolingMetadata. This explains the largest collision group and is a concrete reason to make the inspector type-aware.

## Required F11 behavior

- Separate identical-content duplicates, differing runtime-resource candidates, tooling metadata, unknown semantics and actual dependency breakage.
- Keep package-local manifests available to explain merged-package provenance. They should not count toward a scary gameplay-conflict total by default.
- Compare decoded-content hashes when available; compressed bytes can differ without changing resource content. The observed identical image also has identical stored bytes, so this dataset does not itself test alternate compression encodings.
- Resolve only proven referenced resources using the actual game-qualified load-order rules. No winner was established in this research because the original Resource.cfg/load order was unavailable.
- Never delete or disable packages solely because of these counts. A package contains many independent resources, and an intentional override can be correct.
- For unknown types, report uncertainty rather than assigning a guessed semantic category.

This refines the earlier index prototype's term "five ambiguous keys": those are five multi-provider keys in the raw index, not five confirmed runtime conflicts. Preserve the raw index while applying semantic classification in the shared core/UI.

Source: https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Packages/ResourceType.cs

Private evidence: the pre-existing cross-package audit's decoded SHA-256 values. No creator files or source package names are published here.


# Preserve appearance data across the F11/Rust boundary

2026-10-15. Synthetic serializer experiment plus primary documentation. This does not establish which serializer Apex currently uses or qualify the live game bridge.

## Concrete experiment

An original proto2 fixture has known fields, a maximum unsigned 64-bit ID, explicitly present zero, a float coefficient, and future fields both at the outer level and in a nested message. An older descriptor does not know the future fields. With official Python protobuf 7.36.2 in this cloud workspace:

- Editing one known coefficient on the decoded binary message preserves both unknown payloads.
- CopyFrom also preserves them.
- Converting through ProtoJSON and back loses both unknown payloads.
- Reconstructing a new message from only known fields also loses them.
- The maximum uint64 survives; standard ProtoJSON exposes it as a string.
- Explicit zero presence survives the tested binary edit.

The probe includes original/mutated wire bytes and assertions. This is an actual synthetic test, not execution of Sims, Apex or Rust. Python's behavior does not certify a different runtime.

## Recommended UI contract

Keep the original version-qualified binary appearance snapshot in the trusted core. Send the UI a readable projection plus snapshot revision, selected Sim/form/outfit identity and capability metadata. Return an explicit narrow edit command (field path, intended operation and value), rather than treating a UI JSON object as the complete replacement appearance document.

The core checks identity/revision, clones with an unknown-preserving mechanism, applies the intended change, validates invariants and records undo data. If the selected Sim or form changed while the panel was loading, reject/rebase visibly rather than applying to a different target. Store 64-bit identifiers as exact strings across JavaScript/JSON; ordinary JS Number cannot represent every such ID.

Unknown-field preservation is necessary but not sufficient: a future schema can add semantics that make an otherwise narrow write unsafe. Unsupported game builds remain read-only where compatibility has not been established. Do not promise arbitrary future-write compatibility merely because bytes survive.

## Rust implementation choice needs a qualification gate

Prost's statement about preserving unknown enum values is not a guarantee that arbitrary unknown message fields survive. Its unknown-field support PR 1340 was still open/unmerged when checked through GitHub's API on this research date. Do not silently route save/appearance documents through generated structs that drop future fields.

prost-reflect's DynamicMessage documentation explicitly promises unknown-field preservation for binary decode/re-encode, making it a candidate for a versioned descriptor-driven editor. Test the exact pinned crate and descriptor set before adoption. Keep binary messages authoritative; dynamic reflection does not rescue unknown data after a lossy JSON round trip.

## Acceptance additions

Nested unknown fields, proto2 extensions, unknown enum numbers, absent versus explicit-default fields, repeated ordering, high uint64 IDs, negative/zero floats, malformed lengths, cancellation and stale revisions. Check semantic equality of unrelated fields and retention of unknown payloads. Binary serialization order is not generally a canonical identity, so do not require all valid serializers to reproduce byte-for-byte ordering unless the operation specifically uses a lossless wire-preserving representation.

Sources:
- https://protobuf.dev/programming-guides/proto3/#unknowns
- https://protobuf.dev/programming-guides/json/
- https://github.com/tokio-rs/prost
- https://github.com/tokio-rs/prost/pull/1340
- https://docs.rs/prost-reflect/0.16.5/prost_reflect/struct.DynamicMessage.html

Original reproducible script: probe_proto_roundtrip.py; evidence: protobuf-roundtrip-probe.json. Install the pinned official protobuf 7.36.2 dependency into an isolated environment to reproduce. No game assets are required.


# Actual supplied game scripts: CAS thumbnails and occult-switch side effects

2026-10-15. Static inspection of three modules from the previously supplied simulation.zip. Used the existing xdis 6.3.0 analyzer; no game module was imported/executed, no package was changed, and no paused local test task resumed. This identifies contracts in that supplied snapshot, not a guarantee that the user's current installation is identical.

## Native CAS catalog thumbnails have a concrete existing UI route

CASCatalogPicker.picker_rows_gen calls cas.get_catalog_casparts_by_bodytype with the preview participant's native Sim information plus tag/body-type/variant/reward inputs. It builds ObjectPickerRow entries with ordinary catalog-product thumbnails disabled and CAS catalog-product thumbnails enabled. The row carries CAS gender and owner/target Sim identity. ObjectPickerRow.populate_protocol_buffer writes the CAS-specific flag and associated metadata into its client message.

This is materially better evidence than assuming an embedded package image is the only authentic preview source. Apex should investigate reusing this actual client catalog-thumbnail path when running in game, especially for EA content without an embedded image in the inspected package. It also establishes that Sim-dependent context belongs in the preview request/cache key.

Limits: these Python modules do not expose the client renderer implementation or prove that an external F11 renderer can directly obtain the resulting pixels. It is not a turnkey image-export API. Trace the supported client-side consumer/texture ownership before integrating. Preserve offline embedded-preview fallback with truthful provenance. This reward/catalog picker is not proof of exhaustive catalog enumeration; category filters, variants, locks and installed packs still require qualification.

## Switching occult presentation is more than swapping a part list

The inspected OccultTracker._switch_to_occult_type_internal saves the current form's outfits, selects the destination stored Sim information, copies physical/shared appearance and loads destination outfits. It handles current-outfit fallback, evaluates appearance modifiers, notifies an instantiated Sim of outfit changes, and resends physical/outfit/suntan state. The same function has conditional jewelry, tattoo and hair-growth updates and a pending-update flush.

Apex must not bypass these contracts by writing an occult enum or a few CAS part IDs and assuming the rendered Sim is synchronized. Conversely, a read-only F11 preview should not invoke the live switch function merely to fetch a thumbnail: it has genuine gameplay/distribution side effects. The inspected get_occult_sim_info accessor reads the stored form map, providing a narrower starting point for a version-qualified read path.

For actual edits, use the smallest supported appearance operation and its required notifications. Avoid replaying every expensive switch-side effect for every slider mouse movement. Coalesce draft edits in an isolated preview, then commit a validated change at the correct game-thread boundary, retaining undo and selected-Sim revision checks. Which hooks are necessary depends on the operation; this research does not authorize omitting them without tests.

## Acceptance tests derived from actual contracts

- EA and CC CAS catalog entries, multiple swatches/body categories, different preview Sims, locked/reward entries and absent packs.
- Compare real game catalog image versus embedded preview and F11 display; label each image's origin.
- Rapidly switch selected Sim/form while thumbnails load; stale completion must not replace the new selection.
- Change one form, switch away/back, save/reload; preserve other forms, base appearance and optional modifiers.
- Jewelry/tattoo/suntan/hair-growth state across a legitimate form switch; no repeated notifications on an unchanged draft.
- Preview/cancel causes no live occult switch, outfit notification or progression mutation.
- Non-instantiated Sim and missing outfit fallback, with current-build validation before writes.

## Reproducible sparse evidence

Original utility inspect_game_ui_contracts.py checks 29 sparse symbol anchors across three modules. game-ui-contract-anchors.json records module SHA-256, Python bytecode version and instruction offsets. Full vendor disassemblies and archive contents remain private and are excluded from the handoff.

Module SHA-256:
- CAS catalog picker: 4dc0aba6547a883db66dad8a08c5113117ef97bffa916abc1c55cb2b9cdb900c
- UI picker: 49994b5e98537cda545bfb626e449522512fba8d4fc82bfc4f67b84f76715efb
- Occult tracker: a38dc8ff1f162db4f11b7acad2c5a9e2d58705b4c2eb682765db9a9c4df99131

These findings refine the existing F11/CAS-image and all-occult editing goals. They are not a claim that Apex has implemented or passed them.


# F11 category coverage and catalog-message defaults

2026-10-15. Follow-up to actual supplied-game script inspection; no game execution.

The supplied BodyType class references 119 enum symbols including NONE/UNUSED sentinels. Selected coverage checks include eyelashes, skin overlay, body hair, occult birthmarks, head tattoos, wings, head decorations, skin specularity and base layer, in addition to ordinary clothing/skin details. Animal/equipment-specific entries also exist. This count is not 119 universally editable human CAS categories.

Apex should derive its inventory from a version-qualified schema and resource metadata, then apply species, age, body/frame, pack and actual edit-capability constraints. Preserve unfamiliar numeric IDs as visible unsupported entries rather than dropping them. Separately show equipped state, catalog availability, hidden/locked status and whether a supported editor exists. Do not mistake a component slot for an independent user-facing clothing panel.

The community Dialog.proto corroborates the thumbnail flag contract found in supplied game scripts: ObjectPickerRowData's ordinary product-thumbnail flag defaults true, while its CAS product-thumbnail flag defaults false. A caller that merely supplies a CAS part ID without selecting the CAS-specific route may therefore ask for the wrong preview kind. That is an integration hypothesis for Apex, not a proven diagnosis of its current UI implementation.

Qualify the actual client schema before using numeric field tags. Preserve CAS gender and target/owner Sim context; distinguish display projection from authoritative save state. Preview-specific IDs must remain exact across the JavaScript boundary.

Tests: each supported body-slot family; equipped item with no embedded thumbnail; multiple swatches; newer unknown slot; species-inapplicable slot; locked/reward content; missing pack; transparent layered items; hair/body/occult-form changes while a preview is pending. The correct outcome for an unsupported edit is a truthful read-only diagnostic, not silent omission or fabricated success.

Evidence: bodytype-coverage-anchors.json pins the supplied module hash and selected symbols. This is static enum coverage, not a full native CAS API map.

Community schema reference:
https://github.com/Llama-Logic/LlamaLogic/blob/9b179d53b9c9f31f4d2a54265076adfdc681bcb1/LlamaLogic.Protobuf/Protos/Dialog.proto


# Community regression deltas for Apex qualification

Checked 2026-10-15. These are author-reported behaviors and fixture leads, not reproduced Apex bugs. Keep the different mods and dates separate.

## Occult Hybrid Mod: reconcile the current page with cached history

The main author page now shows September 14, 2026 updates, newer than the cached July page initially returned by the direct subdomain. Current reported limitations distinguish transient black/custom-texture or fur/outfit rendering problems from actual lost data. The author reports an alien-birth compatibility fix and an earlier correction limiting outfit synchronization to its intended scope.

Older July wing-age and Library/CAS conversion sequences remain historical fixture leads, not established current defects. The October 14 Apex research already covered the newer author status; this follow-up must not downgrade that evidence.

Source: https://modthesims.info/d/691009/occult-hybrid-mod.html

## TD1/IcedCream lineage

The inspected MTS page presents a 1.13.6 changelog, including secondary-form animation/wing-removal handling. It also lists historical shared-paint/pelt and eye-color problems. This page is not proof of the full 1.13.7 FIXE distribution that Apex's existing reference matrix separately identifies. Preserve that distinction rather than downgrading or relabeling the baseline.

Source: https://modthesims.info/d/643617/occult-hybrid-unlocker-amp-stabilizer.html

## Apex-specific acceptance additions

- Distinguish transient rendering/residency failures from corrupted serialized appearance before choosing any repair. Do not regenerate valid paint/pelt data merely because it renders black.
- Track wing attachment objects as lifecycle resources, separately from outfit part IDs and custom paint payloads. Verify creation, detachment, reattachment and cleanup across CAS, aging and form transitions.
- Preserve independent per-form texture/pelt ownership. A successful CAS edit must not leave another form pointing to the wrong-sized or transient texture.
- Test Library export/import after intentional occult removal; distinguish retained dormant appearance from active membership. Never "repair" an intentional removal by restoring the old type automatically.
- Separate appearance edits from commands that intentionally change membership, progression or roles. Use explicit intent/revision metadata so delayed recovery cannot overwrite the user's newer decision.
- Confirm initial load, CAS cancel, failed commit and save/reload in disposable fixtures before claiming parity. Do not require users to remove wings or repeatedly save each form as the final product solution.

These extend existing Apex R002/R005/R007 requirements. They do not justify installing competing stabilizers together, destructive Sim reconstruction, automatic randomization or repeated global scans.


# Legacy native helper contracts: preserve intent and unknown data

2026-10-15. Audited the small public Source/TD1OccultNativeBridge.c at commit fec52b1032ef17561f107d284a1ed180ad6671a9. It identifies itself as the May 2026 v6 helper. The public recovery notes say the larger recovered Python/C++ implementation is not mirrored in this tree. Therefore these results do not establish that the user's current local Apex invokes these helpers or suffers these behaviors.

## Actual isolated host probe

Compiled only this inspected pure C helper for Linux with Windows export/calling-convention decorations removed; GCC 14.2.0, no game libraries, game process, overlay or install operation. Called four deterministic functions through ctypes:

- ChooseSafeForm(available=6,current=2,requested=0) returns 2.
- RepairMask(flags=(1<<40)|2,traits=0,supported=6) returns 2, removing the unknown bit.
- NormalizeCurrent(available=6,current=6) returns the multibit value 6.
- SimIdLooksValid receives the high-bit uint64 pattern through its signed i64 parameter and rejects it.

All four observations matched the inspected source. These are contract probes, not assertions that the functions violate their original intended contract.

## Integration implications

1. Explicit "switch to human" and "no preference/fallback" must be different requests. If zero means human in a caller, passing it to the legacy safe-form selector does not guarantee human output. Model command intent explicitly and test the bridge call site.
2. A supported-mask projection is useful for capability displays, but must not overwrite authoritative membership merely because an unknown future bit is unsupported. Preserve the original state and surface unsupported data; intentional removal is a separate operation.
3. NormalizeCurrent and ClampCurrent have different behavior. Don't substitute one for the other or assume "normalize" produces a single active form. Validate the exact caller's invariant.
4. Define the Sim-ID ABI from the actual game contract. If unsigned 64-bit IDs are supported, signed-positive validation is insufficient. The probe does not show that a real current Sim has such a high ID.
5. The helper's named FNV-1a seed differs from the standard 64-bit offset basis. It may be a legacy protocol convention. Do not blindly change persisted/protocol hashes to match another library without versioning/migration. Hashes alone are not collision-proof command identities or exact appearance equality.

The useful next step is call-site tracing against the real recovered/current implementation, not rewriting an old helper and declaring Apex fixed. Keep the canonical state, explicit edit scope, revision checks and safe unknown-field policy consistent across Python, native code and Rust consumers.

Source: https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/fec52b1032ef17561f107d284a1ed180ad6671a9/Source/TD1OccultNativeBridge.c

Source SHA-256: 4ad9d5b4ce4bf57b0a6543f2e0d8cb2e14a7465e56b9163468317c2838bd0b4e. Evidence: legacy-helper-contract-probe.json. The host-built .so is a private disposable research artifact and is not a production DLL or part of the handoff download.


# Native/Rust acceleration: choose the boundary at useful work granularity

2026-10-15. Actual host-only experiment with the already reviewed legacy pure C helper. This is not an in-game, Windows, Rust or current Apex benchmark.

The same 4096 uint64 input pairs produced identical results for a Python helper performing bitwise OR and TD1OccultMaskAdd called through ctypes. After 8192 warm-up calls per implementation, seven alternating-order rounds of 102400 calls each measured median cost including the common loop/checksum:

- Python helper: 93.28 ns per call.
- ctypes-to-C helper: 482.08 ns per call.

Host: Python 3.12.14, GCC 14.2.0 host shared library using default compilation settings, Linux. These timings are specific to this environment and this trivial operation; Python 3.7 inside Sims can differ. They include language-boundary overhead and are not an isolated native instruction timing. No current game bottleneck was established.

## Design consequence

Moving a tiny operation into a compiled language is not automatically an acceleration. Don't create a separate Python-to-Rust/C call for every mask bit, CAS field or individual pixel solely because native code sounds faster.

Prefer a meaningful operation boundary: parsing a package index, resolving a batch of resource keys, decoding a bounded set of previews, or validating/applying an explicit appearance diff. Reuse contiguous buffers and the shared index where appropriate, and measure allocation/marshalling costs as well as compute time. Batching can still lose if building/converting its input costs more than the original work.

The game-facing bridge should preserve thread ownership and lifecycle contracts. A standalone core can own indexing/decoding and expose versioned operations without moving live Sim mutation to an unsafe worker thread. Retain the simpler implementation if matched end-to-end measurement shows no improvement.

This supports selecting a coarse native boundary; it does not prove that C or Rust is generally slower, that all ctypes usage should be removed, or that these mask calls currently affect FPS.

Original probe: probe_ffi_granularity.py. Full per-round measurements: ffi-granularity-probe.json. Source identity is checked before loading the disposable helper. No game files or compiled library are shipped in the handoff.


Runtime boundary: the isolated protobuf 7.36.2 research dependency is not for installation into EA's Python 3.7 runtime. Qualify the actual game runtime separately.

---

# Upstream 1.13.7: save exception safety and targeted CAS restoration

Research date: 2026-10-15. Static analysis only. These are findings in a recovered upstream reference, not a claim that current Apex contains these defects.

## Provenance

The owner's downloaded Occult Hybrid Unlocker Stabilizer 1.13.7 archive contains TwelfthDoctor1_OccultHybridHandler.ts4script. Its SHA-256 is `3bad5aa906ab6395609c2e1e5f722765c4deff283858d6e1ca614ceeddbd826c`, matching the reference recorded in Apex's RECOVERED_BINARY_ARTIFACTS.md. The outer ZIP SHA-256 is `012e1a04eeaf15c3a6bd78bd05171724a0514ae369c7a3fd32bc114d7e1a9124`.

35 Python 3.7 compiled modules were parsed with xdis; no target code was imported or executed. One additional plaintext module was inspected. Vendor files and disassemblies remain private and are not redistributed in this research handoff. Sparse hash/offset evidence is in upstream-reference-evidence.json.

## 1. Save-time projection must restore live fields on failure

In IC_Hybrid/_occult_tracker.pyc, the 68-byte save wrapper captures occult_types and _occult_form_available, applies a temporary serialization projection, recalculates form availability, invokes the original save, then restores the two fields. The restoration is normal-flow code; there is no exception handler or finally guard in this wrapper. A failure in recalculation or the original save can bypass restoration.

Apex acceptance requirement:
- Prefer a detached serialization projection when the game contract permits it.
- Otherwise use an exception-safe, narrowly scoped projection that restores both values on success and failure, including a recalculation failure before the save call.
- Preserve the original exception; never turn failure into an apparently successful save.
- Verify nested/reentrant saves and all additional mutated state before claiming transactional safety. Restoring two attributes does not roll back arbitrary side effects inside the original save.
- Validate the actual installed Apex implementation before changing it; this upstream reference is not proof of a current Apex bug.

An original host-only failure-injection model passes success, recalculation-failure, and save-failure restoration checks. It does not run the game, the mod, or the real serializer, and does not establish save-file integrity.

## 2. CAS restoration can be driven by pending IDs rather than a world scan

Modules/occult_cas_restore.pyc injects SimInfoManager.on_loading_screen_animation_finished. When post_cas_occult_autoadd is enabled, it enumerates sim_info_manager().get_all() and processes only Sims whose IDs occur in occult_map_cache. This is a loading-screen completion path, not evidence of a per-frame scan.

For Apex, consider a pending-restoration worklist keyed by save/session, Sim ID, CAS transaction ID and source revision. Resolve only those IDs through the manager, after validating the manager lookup contract. Snapshot the worklist before processing so callbacks cannot invalidate iteration. Remove entries only after verified success; retain bounded, diagnosable retry state for failures. Discard stale entries on save/session changes and handle deleted or not-yet-loaded Sims explicitly.

This changes the selection cost from visiting all N Sims toward visiting K pending IDs; K may be much smaller. No timing or FPS gain is measured here. Hook ordering and restoration equivalence take priority over reducing traversal.

## 3. Validate restoration inputs before modifying traits

The reference process_sim path removes a memory trait and adds an occult trait before indexing the old cache for the corresponding form. A missing cached form can therefore raise after trait mutations have begun. This is a failure-ordering concern, not proof that ordinary play reaches a missing-cache case.

Apex should validate all required form records, tuning availability and identity/revision preconditions before committing trait or form changes. Exercise missing forms, missing packs, expired sessions, cancellation, CAS success, CAS failure and one malformed Sim among several pending Sims. Isolate independent Sim failures without hiding diagnostics. Retrying must not duplicate traits or overwrite newer user edits.

The upstream command path takes a shallow copy of the form map. That alone is not an immutable appearance snapshot: mutable values can still alias. Apex's preservation tests should deliberately mutate a nested form after capture and verify the intended snapshot semantics.

## Findings deliberately NOT claimed

- No measured memory leak: seeing cached maps without a nearby pop is insufficient to prove lifecycle leakage.
- No always-running secondary-form fixer: the inspected plaintext StabilizeFix module has RUN_SECONDARY_FORM_FIX=False and describes the old fix as no longer required.
- No missing-logger defect: the appearance tracker creates its ordinary logger after optional logger handling.
- No demonstrated current Apex save corruption, FPS regression, or runtime compatibility result.

## Ready-to-implement regression checklist

1. Save success and every injected failure restore exact pre-call live state.
2. Original exceptions and save return values retain their semantics.
3. Missing cached forms cause no partial trait or form mutation.
4. CAS cancel and successful commit are distinguishable, revision-checked transitions.
5. Loading-screen completion with no pending work performs no full-world scan.
6. Multiple pending Sims: one invalid record cannot silently prevent valid independent records from being handled.
7. Save switch and Sim deletion invalidate stale work without dropping recoverable data from the current session.
8. Measure restoration selection cost separately from actual restoration and game loading before claiming acceleration.


---

# Apex performance contract: keep configuration IO out of repeated UI calculations

2026-10-15. Static inspection of the hash-matched upstream 1.13.7 reference, not current Apex runtime. Nested ts4script SHA-256: 3bad5aa906ab6395609c2e1e5f722765c4deff283858d6e1ca614ceeddbd826c. No mod or game code was executed.

## Verified call chain

get_option_value calls ConfigJSON.getConfigData before retrieving the requested key. getConfigData invokes JSONHandler.formulate_json, which opens the configuration file, reads it and parses JSON into json_data. Thus every execution of that option helper follows a file-read/parse path, rather than just reading an already loaded option.

send_commodity_list_msg queries override_motive_panel when its override feature gate is enabled. get_commodity_list contains eleven static call sites for debug_log_commodity. Those debug-option checks are guarded by optional logger conditions, and some sit in loops: eleven call sites is NOT eleven guaranteed reads per invocation. Additional callers occur in settings UI, genetics, occult removal and loading-screen restoration. Actual runtime frequency and frame impact remain unmeasured.

The commodity helper also constructs formatted strings before ordinary logger calls. Disabling a logger does not by itself avoid an already-evaluated argument's formatting cost. Sparse bytecode evidence is in upstream-config-io-evidence.json; no full upstream bodies are redistributed.

## Proposed Apex contract

- Load and validate a typed immutable configuration snapshot once, then serve ordinary option reads from memory.
- Publish a new generation after an explicit UI change, reload command or coalesced external-file notification; do not stat or reparse the file for each option getter.
- Preserve unknown settings, validate exact types, and reject partial/corrupt updates while retaining the last known-good snapshot and a visible diagnostic.
- Persist user changes atomically where supported. Clarify whether external edits update automatically or need a reload action, rather than silently removing a supported workflow.
- At an operation boundary, capture one snapshot so one motive calculation cannot mix settings from two generations.
- Guard expensive diagnostic formatting using the actual logging/configuration condition before building strings. Keep error diagnostics; avoid per-Sim/per-frame log spam.
- Cache immutable tuning-derived tables separately from dynamic Sim state. Invalidate by tuning/configuration generation; do not freeze live traits, needs or current occult form.

## Actual host model

An original snapshot model passes 100,000 in-memory option checks with zero parses during those reads, rejects three invalid updates without replacing the old snapshot, and preserves an unknown future option on valid refresh. No disk watcher, game thread integration or runtime speedup was tested. These are behavior checks, not FPS measurements.

## Qualification

Trace current Apex first: it may already have solved this reference behavior. Instrument file opens, JSON parses, option reads, formatting and motive-message invocations separately. Verify live setting changes, external partial writes, missing files, reload cancellation and unknown keys. Compare output motive order/content and all per-form behavior before measuring matched CPU time and frame-time tails. No production code was changed and no zero-overhead claim is made.


---

# CASP schema coverage: don't promote catalog heuristics to authoritative editing

2026-10-15. Community source inspection only; neither C# parser was executed. Existing real CC corpus observations remain versions 42/43/44/46/49/50, not evidence of testing newer versions.

## Useful maintained source

CmarNYC-Tools/TS4SimRipper at commit 862a32949e5156b371e2d2f83de4e37e0bb1afcc has a detailed CASP reader/writer. Its version gates cover a layer field at 50, a counted exclusion-flag list at 51, and another reserved byte at 52. It also models opacity/hue/saturation/brightness settings and version-dependent resource indices. This is a community implementation to qualify against actual resources, not an official EA format specification. Source: https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/CASP.cs . Repository licensing is GPL-3.0; check compatibility before integrating code, and contribute fixes upstream rather than silently stripping attribution.

These part-level color/opacity controls are distinct from a live Sim's face/body modifier coefficients and from slider-mod tuning or bone/morph resources. F11 should label the source and scope of a value, not call every number a live slider.

## Concrete limitation in the catalog shortcut

The previously inspected TS4MM CasPartReader reads only enough header information for catalog display. It uses a fixed 40-byte flag block for versions 51/52. In the SimRipper layout, that prefix consists of parameter flags (2), layer (2), list count (4), N 64-bit exclusion entries (8N), and modifier-region flags (8): 16 + 8N bytes. Forty matches N=3; it is not a general parser for another list length. No claim is made that the current EA writer emits other lengths or that a retained user package triggers this mismatch.

For unknown versions, TS4MM searches nearby bytes for a plausible tag list and then checks broad body/age ranges. That is a useful recovery heuristic for browsing, but plausibility checks cannot establish an exact schema. A wrong alignment can still contain plausible numeric values. Its own comment about graceful failure should not become a guarantee that all future formats either parse correctly or return no details.

Source: https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM/blob/716a38e4e2abc3ee19deafdd7dc9f2e1195f6a0c/src/Sims4ModManager.Core/Catalog/CasPartReader.cs .

## Apex/Foundry integration rules

- Use explicit supported-version decoders and counted-field bounds checks. Preserve raw resource bytes and unknown fields for unsupported versions.
- Distinguish verified schema metadata from heuristic catalog metadata. Only verified metadata should drive edits, dependency deletion or compatibility repair.
- Resolve textures through actual resource-key tables and the shared full-TGI provider index. A diffuse texture is not automatically the CAS thumbnail.
- Preserve form-specific identifiers, swatch/color settings, layer fields and future exclusion data. Never upgrade a CASP just by changing its version number.
- Test a field edit with a no-op byte-preserving round trip first. A community writer's ability to emit data is not proof that arbitrary newer fields survive.
- Keep exact CASP provenance visible in F11 diagnostics: resource version, parser/version, confidence, source package, resource key and any unsupported fields.

## Qualification cases

All observed corpus versions; counted exclusion lists with bounds/overflow checks; truncated name and tag data; missing/invalid resource indices; unsupported new versions; absent thumbnail; and part-level color/opacity settings versus live modifier values. Synthetic counts outside currently observed EA output are defensive parser tests, not allegations of real broken content.

No new scans, package modifications, game tests or production integrations were performed for this source review.


---

# Outfit previews have a separate game message contract

2026-10-15. Read-only inspection of the same supplied ui/ui_dialog_picker.pyc used in the existing CAS contract evidence; no game execution.

OutfitPickerRow serializes outfit_sim_id, outfit_category and outfit_index, separately from ordinary picker base data. UiOutfitPicker adds category filters and a thumbnail-type selector; the inspected enum distinguishes SIM_INFO (1) and MANNEQUIN (2). This is a useful version-qualified route to investigate for full-outfit previews rather than treating every preview as an individual CAS catalog part.

There is no explicit occult-form field in the inspected OutfitPickerRow constructor/serialization. Do not assume that passing the live Sim's ID automatically renders an arbitrary stored occult form. Apex must retain its own form/appearance revision and establish how the actual client resolves the preview Sim/outfit. Any mannequin or preview-actor solution must avoid mutating the live Sim just to browse.

The message schema is not proof that an external F11 HTML/native overlay can directly receive the generated image. Verify the actual transport, ownership, image retrieval and cancellation path. Preserve the complete preview key: game/schema version, Sim or isolated preview identity, form revision, category/index, thumbnail kind and resource generation. Rapid selection changes must discard stale results.

Original source remains private. The observed UI module SHA-256 is 49994b5e98537cda545bfb626e449522512fba8d4fc82bfc4f67b84f76715efb. Sparse field offsets in OutfitPickerRow.populate_protocol_buffer: outfit_sim_id STORE_ATTR 20, outfit_category 28, outfit_index 36. This extends the existing exact-image research; no Apex feature completion is claimed.


# Shared index: recover missed changes without repeated F11 scans

Research addition, 2026-10-15. Design requirements for Apex/Foundry's shared CAS, Tray and slider catalog. This is not a claim that an unseen current implementation has these bugs, nor a Windows runtime test.

## One writer, many UI clients

Use one catalog owner to discover/parse changed packages and publish transactional generations. CAS, Tray, conflicts and slider panels subscribe to the same published generation instead of starting separate watchers or whole-library scans. Keep resource identities as full TGI plus provider and provenance. A filesystem event invalidates evidence; it does not establish game load order or prove that a resource is equipped.

Open F11 against the last committed catalog immediately, with a visible refresh state when reconciliation is pending. Never block the simulation/render thread on disk discovery, package decompression, hashing, database locks or thumbnail decoding. Background work also needs bounded concurrency and IO budgets to avoid stealing all CPU/disk bandwidth from the game.

## A watcher is a hint stream, not a perfect history

Microsoft documents successful directory-change completion with zero bytes after buffer overflow, as well as ERROR_NOTIFY_ENUM_DIR. Treat both as a reconciliation requirement; don't interpret success alone as a complete event stream. Watch the appropriate parent when the watched root itself may be renamed/replaced. Network watching has distinct buffer constraints.

Source: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-readdirectorychangesw

Proposed state machine: HEALTHY -> DIRTY -> RECONCILING -> HEALTHY. Coalesce paths during ordinary bursts. For overflow/gaps, reconcile the affected watch scope, falling back to the root only when narrower scope cannot be trusted. Enumerating metadata is different from reparsing or hashing every package. Preserve existing catalog rows until replacement evidence is complete; an interrupted scan must not publish a wave of false deletions.

Start observation before baseline enumeration and retain events across it. Replay/coalesce changes that arrived during the baseline, then publish a complete generation. If the event queue itself overflows, restart reconciliation rather than declaring the catalog fresh. Renames may arrive in partial sequences; cross-volume moves and root replacement need identity checks. Case-only renames must not duplicate entries on ordinary case-insensitive Windows volumes.

For partial downloads/writes, debounce and validate package structure before commit. A before/after size/mtime check is useful but not a proof against all concurrent writers. Use an appropriate stable-file/handle strategy, retry changed inputs and retain last-good metadata with a stale/failed state. Do not silently treat corrupt or inaccessible packages as deleted.

## Optional journal acceleration, with a safe fallback

If supported and accessible, an NTFS USN cursor can help catch up after process downtime. Persist volume identity, journal ID and cursor together. A changed journal ID or a cursor older than retained records requires reconciliation. Do not change/create/delete the system journal or require administrator access just to open F11. Unsupported filesystems, network shares and inaccessible journals need a normal watcher plus metadata-reconciliation route.

Sources: https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-read_usn_journal_data_v1 and https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/ns-ntifs-read_usn_journal_data_v0

## Avoid turning an open F11 panel into an ever-growing WAL

SQLite WAL supports concurrent readers and a writer, but a long-lived read transaction can prevent checkpoint progress. Don't hold a database cursor/transaction open for the entire lifetime of the CAS/Tray browser. Materialize a bounded page of results, release the read transaction, and use catalog generation tokens to refresh or consistently paginate. The UI can retain immutable result objects without retaining a database transaction.

Use one serialized writer queue, short atomic batches and background checkpoint scheduling. Keep SQLite on a local supported filesystem; do not place its live WAL database inside a synced or network folder and assume ordinary multi-process semantics. Persisted thumbnails need explicit disk budgets and eviction; generated caches must not become another unbounded backup collection. Never delete SQLite WAL/SHM files manually while connections are active.

Sources: https://www.sqlite.org/wal.html and https://www.sqlite.org/c3ref/wal_checkpoint_v2.html

## Acceptance cases

- Open/close F11 100 times: no full scans caused by panel opening and no retained reader transaction after close.
- CAS, Tray and slider panels open together: one package parse per changed generation, shared results.
- Rename, same-path replacement, write-in-progress, permission failure, directory removal, watched-root replacement and restart during indexing: no false completed state or silent loss of last-good evidence.
- Inject overflow and journal rollover: correct scoped reconciliation, with an explicit stale state until complete.
- Long thumbnail session plus continuous catalog updates: bounded WAL/cache memory, responsive UI, no checkpoint waits on the game thread.
- Compare game frame-time tails with indexing off/on under realistic disk contention. No game-performance claim until measured.
