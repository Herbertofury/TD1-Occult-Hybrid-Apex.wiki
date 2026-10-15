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
