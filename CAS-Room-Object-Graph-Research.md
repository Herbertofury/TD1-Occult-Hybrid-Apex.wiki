# Resolve CAS room placements to renderable resources

**Public-source and bounded fixture research, 5 November 2026.** Follow-on to [External CAS reuse map](External-CAS-Reuse-Map#cas-room-camera-lighting-and-world-resources). The existing Apex wiki and current public repository handoff were checked first. This fills in the object-definition edge; it does not replace the team's installed-asset investigation. No installed game assets, saves, running game session or active desktop task were accessed. No room reconstruction, runtime parity or performance result is claimed.

## 1. Start from the definition ID, not the placed-object ID

A maintained read-only implementation already exists in **LlamaLogic**, snapshot [4a3d576f, 29 October 2026](https://github.com/Llama-Logic/LlamaLogic/tree/4a3d576f0afb776aba783db561760afb5b5de8b7):

- [WorldObjectDataModel.Decode](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/Models/World/WorldObjectDataModel.cs#L27-L63) reads resource **0xFCB1A1E4**, versions **7–10**, including ordinary objects, footprint objects, Sim locators and version-dependent stair locators. It rejects unsupported versions and trailing/truncated data. This is a model for one resource inside the DBPF world, not a parser for every world resource.
- [WorldObjectDataLocator](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/Models/World/WorldObjectDataLocator.cs#L8-L16) reads footprint TGI, position, quaternion, scale and **ObjectDefinitionId**. [WorldObjectDataObject](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/Models/World/WorldObjectDataObject.cs#L10-L27) separately reads **ObjectId**, parent ID and slot hash. Those are different identities.
- [GetWorldObjectData / GetWorldObjectDataAsync](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/DataBasePackedFile.cs#L1438-L1448) connects the DBPF reader directly to this model. [Upstream synthetic tests](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages.UnitTests/WorldObjectDataModelTests.cs) exercise versions, field identity, malformed data and DBPF integration. These .NET tests were inspected, not executed in this pass.

**Proposed next step:** take the team's already extracted CAS placement's definition ID and look for resource type **OBJD 0xC0DB5AE7**, preserving every candidate group/provider. Do not search for the placed ObjectId, footprint instance or XML tuning ID instead. A definition-only reference does not itself prove the group or winning package.

[Plasticbox's first-hand object resource notes](https://db.modthesims.info/showthread.php?t=551120) describe **COBJ 0x319E4F1D** and OBJD as sharing the instance ID: COBJ describes catalog presentation, while OBJD points to model/rig/footprint resources. Use COBJ for corroborating catalog metadata when present, not as a mandatory prerequisite for resolving a non-catalog room prop. The last point is a resolver design recommendation, not proof that the particular CAS prop lacks COBJ.

## 2. Reuse an OBJD reader before writing another binary parser

**Sims 4 Toolkit models**, [4345132f, 10 March 2024](https://github.com/sims4toolkit/models/tree/4345132fab79a92516095d22d9458b0db334dce5), provides a small TypeScript reader with public fixtures. This is an older reference snapshot, not a claim of recent maintenance or current-game coverage.

[ObjectDefinitionResource.from](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/object-definition/object-definition-resource.ts#L73-L101) takes **decompressed** bytes. Its [reader](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/object-definition/serialization/read-objdef.ts#L17-L44) reads a uint16 version, uint32 property-table offset, uint16 entry count and property-ID/absolute-offset pairs. Version 2 is accepted normally; recovery mode is not evidence that another version is understood.

The [property definitions](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/object-definition/types.ts#L16-L41) identify:

| Property | ID | Preserve |
|---|---|---|
| Models | 0x8D20ACC6 | Full model-key list, not just one guessed instance |
| MaterialVariant | 0xECD5A95F | Original variant string |
| Rigs / Slots / Footprints | 0xE206AE4F / 0x8A85AFF3 / 0x6C737AD8 | Independent referenced keys |
| TuningId | 0xB994039B | Distinct gameplay tuning identity |

**Easy-to-miss byte order:** the [key-list reader](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/object-definition/serialization/read-objdef.ts#L65-L79) divides the stored signed word count by four. Each key is four little-endian uint32 values: **instance high, instance low, type, group**. Combine the first two as `(high << 32) | low`, using an exact 64-bit integer. Reading them as a normal little-endian uint64 swaps the instance halves. Do not apply this OBJD-specific encoding blindly to world, DBPF or RCOL keys.

**Executed evidence:** built this pinned upstream source and ran its isolated [ObjectDefinitionResource suite](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/test/lib/resources/obj-definitions/obj-definition.test.ts): **107 tests passed**. The public `TartosianoTextbook.binary` fixture resolves model `01661233:00000000:5CCFAD78FE4212BE` and material variant `Set1-materialVariant`; a naive uint64 read yields incorrect instance `FE4212BE5CCFAD78`. Fixture SHA-256: `6823d3d63e67fce1d8be1a26a8800465ff979d1b3ae024fc61f7a68ec9cd2422`. Reproduction: install the pinned lockfile with `npm ci --ignore-scripts`, run `npm run build`, then `./node_modules/.bin/mocha -r ts-node/register 'test/lib/resources/obj-definitions/obj-definition.test.ts'`. These are upstream fixture results, not CAS-room results or a full application test.

Before adapting: validate table and property offsets, nonnegative/divisible key counts, overflow and remaining bytes. Preserve unknown properties/raw bytes separately. The upstream reader records unknown IDs, not an implementation of their payload semantics; it is not a lossless editor for unknown data.

## 3. Resolve the actual MODL/MLOD/material graph

The existing [s4pi snapshot b5db166d](https://github.com/s4ptacle/Sims4Tools/tree/b5db166dd4b935abc9f47c4c998fce98c61bd4de) is a **legacy cross-check**, not current-game validation:

1. [MODL.LODEntry](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/MeshChunks/MODL.cs#L86-L158) contains the MLOD chunk reference, LOD ID/flags and distance bounds. Follow that reference; do not assume MODL and MLOD have the same instance or select whichever mesh is largest. Keep visible and shadow LODs distinct.
2. [MLOD.Mesh parsing](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/MeshChunks/MLOD.cs#L335-L380) supplies material, vertex-format/buffer, index-buffer, offset/count, skin and geometry-state references. Meshes can share buffers; retain their separate slices and bounds.
3. [MTST](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/s4piRCOLChunks/MTST.cs#L64-L83) has version-dependent entries; its [Type300Entry](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/s4piRCOLChunks/MTST.cs#L118-L155) separates material index, state and variant hash. Plasticbox's linked notes identify FNV-32 of the OBJD MaterialVariant as the variant lookup. Preserve and compare the actual state/variant table rather than treating every MATD as a selectable recolor or choosing the first entry.
4. [MATD parsing](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/s4piRCOLChunks/MATD.cs#L104-L127) retains shader and version-dependent parameter data. Resolve texture keys with their full type/group/instance and retain non-texture parameters, mirror data and unsupported shader identifiers. A diffuse texture alone is not material parity.

### Rust base worth reusing, with specific limitations

[sims-package2glb 907c3d4c, 27 August 2026](https://github.com/infinition/sims-package2glb/tree/907c3d4c2cabac133e00520eb9a78a2516beca23) offers concrete Rust RCOL/buffer/texture code. It remains useful for an isolated decoder adapter, but its current object-preview selection must not become the room's authoritative resolver:

- [best_models and decoded_images](https://github.com/infinition/sims-package2glb/blob/907c3d4c2cabac133e00520eb9a78a2516beca23/src-tauri/src/extract.rs#L119-L168) key by **instance only** and select geometry by vertex count. [choices](https://github.com/infinition/sims-package2glb/blob/907c3d4c2cabac133e00520eb9a78a2516beca23/src-tauri/src/extract.rs#L170-L195) can offer large in-package textures when the declared ones are absent. Those are preview heuristics, not dependency proof.
- [Rcol::parse / chunk_ref](https://github.com/infinition/sims-package2glb/blob/907c3d4c2cabac133e00520eb9a78a2516beca23/src-tauri/src/rcol.rs#L38-L90) do not expose a full external-resource resolver. [material_textures](https://github.com/infinition/sims-package2glb/blob/907c3d4c2cabac133e00520eb9a78a2516beca23/src-tauri/src/rcol.rs#L277-L312) returns parameter/instance pairs, discarding the remaining inline key identity.
- **Unresolved reference-rule disagreement:** its private reference resolves as `holding_chunk_index + low28`. s4pi's [GetKey/GetBlock](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/GenericRCOLResource/GenericRCOLResource.cs#L561-L602) and [TGIBlockIndex](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/GenericRCOLResource/GenericRCOLResource.cs#L638-L644) use the public/private/delayed tables and a one-based low field. The formulas can coincide in simple layouts. Qualify them using a resource with multiple referring chunks and known target tags; do not accept a convincing mesh as proof. This is a source disagreement, not a reproduced defect on the installed CAS room.

## 4. Provider precedence is an input to every edge

Keep all providers and choose by the project's game-qualified resolver, independently for OBJD, MODL/MLOD, MATD and textures. A model and its override texture need not come from the same package.

Two existing implementations are useful comparisons, not universal load-order specifications:

- [SimRipper's package setup](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/GameFileHandler.cs#L224-L264) sorts CC paths and keeps the first matching key, then adds SDX and EA packages. That does not prove arbitrary `Resource.cfg` priority/tie behavior or world-local lookup semantics.
- [S4TK extraction d5c51253](https://github.com/sims4toolkit/extraction/blob/d5c51253779665e4e1a2f7583ec81b29a8e570ad/src/lib/index-packages.ts#L19-L62) processes source then delta packages and removes deleted tuning/SimData entries. It is a simulation extractor, not a complete room-asset index. The useful design requirement is to preserve deletion/tombstone semantics rather than silently resurrect a lower provider.

A [preserved November 2015 Maxis discussion](https://github.com/SimsEdit/Sims-4-Modding-Docs/blob/1c3dfd7d038725dbe801bc89be37faaa66cd6f21/Discussions/World%20Resources.txt) says world resources were not overridden through Mods. Treat this as a **historical warning to distinguish mounted-world resources from globally referenced assets**, not a verified rule for every resource in the current game. Do not edit game installation files to test it during an owned session.

## 5. Bounded acceptance sequence for the existing team

- Use one already inventoried CAS placement. Record world/resource identity, list/record index, raw definition ID, placed ID, transform and parent/slot independently.
- Resolve OBJD through full candidate provenance. Record its exact Models list and MaterialVariant. Show absent, unsupported, deleted and ambiguous states separately.
- Walk each selected model edge through public/private/delayed RCOL references. Record parent resource, raw reference, target key/chunk tag and provider at each step. Bound cycles, counts, bytes and depth.
- Verify the selected variant/state and mesh buffer slices before rendering. Test two material variants sharing geometry, an external texture override, same-instance/different-group resources and an absent external dependency. Never replace a missing dependency with an unrelated large texture without an explicit diagnostic label.
- Add a multi-chunk RCOL case that distinguishes the two private-reference formulas; cross-check expected target types and independent tool readback. Keep failed/unknown graph edges visible.
- Only then compare the reconstructed room with the coordinated native-CAS reference. Keep coordinate conversion, mirror/shader behavior and current-game provider order as explicit unresolved items until measured or independently read back.

## Licensing and provenance

[LlamaLogic](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LICENSE), [S4TK models](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/LICENSE) and [sims-package2glb](https://github.com/infinition/sims-package2glb/blob/907c3d4c2cabac133e00520eb9a78a2516beca23/LICENSE) declare MIT licenses. Preserve notices and audit dependencies and the exact files being adapted. The linked s4pi files carry **GPL-3.0-or-later** headers; SimRipper declares GPL-3.0. Do not silently copy a GPL implementation into an MIT-only component. Format facts, code licenses, fixture provenance and game/creator asset redistribution rights are separate questions. Public fixture availability does not itself establish permission to bundle its assets. No upstream code or game/creator binaries are included in this wiki addition.
