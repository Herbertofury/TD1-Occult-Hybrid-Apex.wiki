# External CAS: concrete reuse and comparison map

Checked 2026-11-04. This supplements the [existing research inventory](External-Sims-4-Research-%E2%80%90-2026%E2%80%9011) and [owner checklist](External-CAS-Owner-Checklist). It does not replace recovered code or declare a feature complete. Sources were inspected; none of these applications was run in the user's game session during this pass.

## What to build on first

1. **GameTimeDev Mod Manager: compare the working product and documented workflows.** It already covers external CAS item preview, swatches, save/Tray inspection and a live-game companion. Source reuse rights were not verified. Use it as a matched behavioral baseline, not as an assumed open-source renderer or API.
2. **CmarNYC-Tools SimRipper: evaluate existing appearance reconstruction code.** This is a much closer source foundation for a dressed, morphed Sim than a generic object-to-GLB converter. Pin the revision and review GPL/dependency obligations before copying or porting. Preserve the project's existing working renderer while testing a separate adapter.
3. **Tray Importer: retain an independent interoperability check.** Compare the same household, Sim, outfit and dependencies against the creator's tool. Do not equate a successful thumbnail or export with a verified save writer.
4. **Existing Apex/Foundry transport and shared catalog stay authoritative.** External reference tools are not a reason to install another bridge, create a second favorites database or interrupt active game testing.

## GameTimeDev: specific capabilities and gaps

### External CAS room

The creator's [Create a Sim manual](https://wiki.gametimedev.de/s4mm/how-to-use/tools/fun-cas), updated October 6, documents a game-folder-backed 3D Sim, grouped swatches, category navigation, equipped-item view, skin/eye selection, CAS pose and focus controls. Equipping a part replaces the existing part in that body slot. **The manual explicitly limits this tool to adult items and warns that recolors, skin details and makeup may differ from the game.**

**Comparison to run later:** same authorized adult Sim/CC samples, then non-adult and occult cases the external CAS must support. Record item/swatches, skin overlays, geometry, alpha, camera and load behavior. An adult preview pass cannot close the full age/form catalog requirement. No implication that the documented CAS pose switch is a general animation browser.

### Thumbnail lifecycle worth reproducing independently

[Alpha 2.2.8](https://wiki.gametimedev.de/s4mm/changelogs/alpha-2-2-8) documents background CAS/object thumbnail rendering, skipping previously failed files until they change, and replacing generated images when the game's cached image becomes available. This supplies a concrete workflow, not source code or evidence of our performance.

**Proposed external-CAS contract:** label each image's origin; include resource/provider identity and generation in its cache key; retain failed-item diagnostics; retry after relevant changes; prioritize visible items; discard stale asynchronous results. Compare generated and game images without presenting them as interchangeable. Keep decoding/rendering off the game thread and measure contention separately.

The [creator's alpha instructions](https://www.patreon.com/gametimedev/posts/looking-for-172279860) warn that the direct alpha installer replaces the current installation and a normal update can return it to the stable channel. Record the exact installed version/channel before comparison. This research does not switch channels or enable recurring alpha updates.

### Save and Tray dependency browsing

The [Save Games manual](https://wiki.gametimedev.de/s4mm/how-to-use/tools/adv-save-game) describes per-Sim/per-outfit CC, household browsing and 3D outfit views. It labels results experimental. “Unknown” can mean missing CC **or** game files that have not been indexed; scripts, traits and wall/floor patterns are outside that scan's stated detection coverage. Cached save pictures may be stale.

The [Tray manual](https://wiki.gametimedev.de/s4mm/how-to-use/tools/tray-files) describes household/lot/room grouping, constituent files, per-Sim outfit dependencies and 3D views. It similarly labels results experimental and distinguishes room wall/floor coverage from lot coverage. Read-only scanning and deletion are separate operations.

**Proposed contract:** keep missing, not-indexed, unsupported and failed-to-parse distinct; preserve full resource and file identity; expose coverage per item; never use an incomplete scan to declare a package unused or safe to remove. Keep household membership, outfit and form identity separate. Compare imports/exports with [Deevo's Sims 4 Tray Importer](https://luniversims.fr/files/file/73-sims-4-tray-importer/), whose creator lists library browsing, CC/pack identification and import/export. No public application-source reuse license was established for either product.

### Live companion: useful design reference, not a replacement controller

The [Game Link manual](https://wiki.gametimedev.de/s4mm/how-to-use/tools/game-link) describes an optional script mod, local server on 127.0.0.1:34500, events plus periodic household snapshots, and commands for selected Sim, camera, speed and cheats. It is off by default and data flows only with a lot loaded. Installation requires a user click according to the documentation.

**Foundry comparison:** state freshness, exact selected-Sim identity, lot transitions, reconnect and command outcome are concrete cases to study. The documented feature list does not establish full CAS/Build operation, an available public API or safe automatic command replay. Do not install/enable it alongside an owned game session merely to investigate. Keep local-only transport, explicit activation and stale-state detection in the independent design.

## SimRipper: source entry points, not another blank renderer

Pinned maintained-source snapshot: [862a32949e5156b371e2d2f83de4e37e0bb1afcc](https://github.com/CmarNYC-Tools/TS4SimRipper/tree/862a32949e5156b371e2d2f83de4e37e0bb1afcc). This differs from the older technificentConsulting fork already listed in the inventory.

**Rig, pose and morph follow-through:** [Rig, morph and material reuse research](Rig-Morph-and-Material-Reuse) identifies exact reconstruction stages, nonstandard transform math, attachment updates, MorphMaker fixtures and additional rig/pose tool limitations.

| Needed subsystem | Existing implementation to inspect | Qualification before reuse |
|---|---|---|
| Resource and texture resolution | [GameFileHandler.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/GameFileHandler.cs): CASP/GEOM/region-map/morph/rig fetches; LRLE, RLE2, DST and optional DDS texture paths | Compare provider precedence and full TGI with Apex's shared index. Separate raw decoded pixels from resized/composited outputs. |
| LRLE codec | [LRLE.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/LRLE.cs): readers for two version values, pixel decoding and writer | Verify exact pixels/alpha/dimensions with owned real examples, then truncated tables, short reads, invalid color indices and oversized counts. The constructor assumes nine mip slices and indexes offsets 1–8: validate the declared count and bounds before adapting it. This is a source assumption, not a reproduced current-game failure. |
| Skin composition | [SkinBlender.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/SkinBlender.cs): tone, physique/detail overlays and skin-state inputs | Compare actual skin, tattoos/details and outfit layers separately. The inspected code maps infants to a temporary detail-table slot; do not infer all-age visual parity from reader availability. |
| Runtime/build boundary | [TS4SimRipper.csproj](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TS4SimRipper.csproj) and [TS4SimRipper.NET.csproj](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TS4SimRipper.NET.csproj) | The tree includes .NET Framework 4.8 and .NET 6/8 Windows targets, all retaining Windows x64, WinForms/WPF and s4pi/image dependencies. This is not a drop-in Rust crate. Benchmark an isolated reference/adapter before deciding on a port. |

The [repository license](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/LICENSE) is GPL-3.0. Audit individual files, linked libraries and distributed assets; top-level code licensing does not establish rights to redistribute EA/creator resources. A rewrite or language port is not a reason to remove attribution or ignore license obligations. No source, game files or creator assets were copied into the project in this documentation pass.

## Hybrid regression leads: preserve latest and historical evidence separately

[BearlyBearable's current creator page](https://modthesims.info/d/691009/occult-hybrid-mod.html) distinguishes a temporary black werewolf/fairy texture after Memory Boost from lost texture data. Its older July 2025 notes describe separate first-paint/save risks. Do not collapse those into one confirmed defect or apply an old workaround as a current universal requirement. The page also warns against concurrent hybrid stabilizers. Source-reuse rights remain unverified; this is a behavioral reference.

**Proposed isolated tests, not executed here:**
- Create/edit each required form, change form order, cancel and accept CAS, then save/reload; confirm unrelated forms/outfits remain intact.
- Paint distinct fairy and werewolf designs; separately test first save, repeated switching, travel and a later inactive-form reload. Capture displayed pixels **and** stored resource identity so a rendering miss is not mistaken for data loss.
- Compare a full save with an autosave restore and a Sim absent from the active lot; retain before/after data and avoid destructive texture-reset shortcuts.
- Test child-to-teen form/outfit generation for duplicates, missing tails, invalid accessories and loss of intentional appearance.

All current-game results remain open. Run comparisons only through the existing coordinated game-testing workflow. No speedup, feature parity, safe save-writing or completed integration is claimed.


## CAS room camera, lighting and world resources

**Public-source research, 4 November 2026.** Treat the room, camera, Sim lighting and rendered background as separate inputs. The sources below provide concrete lookup/parser routes, not a verified reconstruction of the current installation. No installed assets were read, mods installed or running game tasks changed.

### Start with the right containers and identities

[Kallixer and NerdyDoll's World List](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-List) explicitly identifies **CAS_GCW.world** as the world loaded for Create-A-Sim; base-game worlds are under the game's Data folder. Their [.world reference](https://github.com/Kallixer/Ts4-World-Documentation/wiki/.World-File) identifies the container as DBPF. This supplies an inventory target, not evidence that a particular room mesh or camera has already been resolved.

[LlamaLogic's type definitions](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/ResourceType.cs#L280-L290), pinned to its October 29 snapshot, distinguish:
- CAS camera tuning category: **0x255ADEE2**.
- CAS lighting tuning category: **0x800A3690**.
- Also inspect generic tuning XML **0x03B33DDF**, combined tuning **0x62E94D38**, and binary SimData **0x545AC67A**. The first two category IDs are not exclusive package filters.

The [combined-tuning type mapping](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/Models/CombinedTuning/CombinedTuningModelTuning.cs#L14-L56) derives category IDs from names such as `cascameratuning` and `caslighting`. Preserve original package TGI separately from the logical category of an unpacked tuning document.

### Camera: a real override and a public binary fixture

[ChaosGames/HelenTheHunter's CAS Camera Zoom Toddlekind](https://www.curseforge.com/sims4/mods/cas-camera-zoom-toddlekind) documents these XML overrides **and matching SimData**:
- `Client_CASCameraTuning_Toddler`: `03B33DDF-00000000-D791FF1564E1F949`.
- `Client_CASCameraTuning_Child`: `03B33DDF-00000000-97DB8CC3F7BA8BEB`.

The author distinguishes default framing from face/nail camera states and warns that displaced toddler poses do not match the camera. [File 6302507](https://www.curseforge.com/sims4/mods/cas-camera-zoom-toddlekind/files/6302507), uploaded March 14, 2025, lists 1.126.58 and 1.113.291; current-game compatibility is not established. Its listing is **All Rights Reserved**, so use the identifiers/behavior as a reference, not permission to redistribute its package.

[S4TK's SimData group enum](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/enums/simdata-groups.ts#L34-L40) names camera group **0x005ADEC7**, lighting **0x000A3610**, and a separate thumbnail-camera group **0x00496642**. Do not assume a SimData partner uses XML group zero.

There is an existing [CAS camera binary fixture](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/test/data/simdatas/binary/cas_camera.simdata) and [specific parser test](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/test/lib/resources/simdata/simdata-resource.test.ts#L550-L567): `Client_CASCameraTuning_AdultCat`, schema `0x38540732`, 15 columns, and 14 objects in its Cameras vector. This is a bounded legacy fixture, not an all-age/current-build schema promise. [SimDataResource.from](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/simdata/simdata-resource.ts#L83-L104) expects **decompressed** bytes; [read-simdata.ts](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/src/lib/resources/simdata/serialization/read-simdata.ts#L60-L125) follows schema, vector and signed relative-offset references. S4TK's [MIT license](https://github.com/sims4toolkit/models/blob/4345132fab79a92516095d22d9458b0db334dce5/LICENSE) covers its code; independently review fixture provenance before redistributing game-derived data. No parser tests were executed in this pass.

### Lighting: interpret named controls rather than inventing a rig

[vyxated's original visual guide](https://www.patreon.com/vyxated/posts/cas-lighting-mod-94454603) documents KeyLight0/1, RimLight0/1 and AmbientLight with Height, Angle, Color, Intensity, SpecularIntensity, Falloff and ambient minimum/maximum controls. It includes controlled parameter screenshots and a sample package. The author observes effects on CAS and generated Sim thumbnails, separately from live-game Sim lighting. This is visual behavior evidence, not EA shader source or a complete rendering equation.

[SimplyAnjuta's tutorial](https://simplyanjuta.tumblr.com/post/666858241878261760/would-you-ever-consider-making-more-variants-of) supplies the practical route: inspect the lighting package in Sims 4 Studio and edit named fields; RGB display values are normalized by dividing by 255. It warns about decimal-saving language settings and permits sharing small variants with requested attribution/link-back. Do not treat that limited permission, or vyxated's downloadable examples, as a blanket software/asset redistribution license.

**Proposed comparison:** isolate each light, then vary one parameter at a time on diffuse-only and specular-bearing materials. Preserve the raw values and explicitly determine angle convention, coordinate conversion, color space and exposure. Do not silently clamp a creator's HDR-like color values to 0–1 or substitute a generic three-point rig and call it EA parity.

### Background geometry and mirrors are not merely a screenshot

[LIJOUE's original template tutorial](https://www.patreon.com/LIJOUE/posts/tutorial-how-to-93530938) demonstrates a flat background plus a separate floating mirror, importing PNG/DDS through Sims 4 Studio. Its mirror reuses the drop-shadow instance, explaining the documented conflict with CAS blob-remover overrides. Moving the mirror requires updating Mirror Plane Normal/Offset in Warehouse. These are concrete checks for dependency selection and material behavior, not evidence that every CAS background uses this layout.

LIJOUE allows template modifications for CAS creations with credit and a Patreon link, but prohibits reuploading the original files and claiming authorship. [LittleDica's original room/recolor-kit post](https://www.patreon.com/littledica/posts/old-school-cas-4-34746257) expressly permits personal recolors. Do not infer general bundling rights from other creators having used that room. Link to creator files instead of copying them into this repository.

For an actual mesh parser, inspect s4pi's [RCOL type map](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/GenericRCOLResource/RCOLResources.txt#L6-L27): MODL **0x01661233**, MLOD **0x01D10F34**, MATD **0x01D0E75D**, plus vertex/index/format chunks. [GenericRCOLResource.Parse](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/GenericRCOLResource/GenericRCOLResource.cs#L61-L98) resolves chunk keys and external references; [MLOD mesh parsing](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/MeshChunks/MLOD.cs#L335-L380) reads material/buffer references and a version-dependent MirrorPlane. This **GPL-3.0-or-later** implementation is a separate dependency/licensing choice, not an MIT drop-in. A body GEOM reader is not a substitute for this object-resource graph.

### Read-only extraction route and unresolved world semantics

LlamaLogic provides an [MIT-licensed](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LICENSE) implementation: [FromPathAsync](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/DataBasePackedFile.cs#L145-L163) defaults to read-only; enumerate `Keys`, use `GetXml` for XML and `GetSimData` for DATA. For merged tuning use [CombinedTuningModel.Decode and GetTunings](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/Models/CombinedTuning/CombinedTuningModel.cs#L3-L147), which handle binary DATA/XML and shared-node expansion. Do not feed merged binary tuning directly to an XML parser.

Keep world resources distinct: [World Camera Info](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Camera-Info) is **0x892C4B8A**, but its published fields remain F1/F2/F3/Version, not established CAS FOV/orbit semantics. [World Lights Info](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info), **0x18F3C673**, describes world-object placement/orientation, not the CAS key/rim/ambient rig. The documentation is a linked community reference; redistribution rights were not established.

**Bounded next check:** inventory CAS_GCW.world and the selected room package through the coordinated asset workflow; retain provider precedence/full TGIs, raw bytes, tuning/SimData pairing and all referenced materials/textures. Compare full-body, face and detail views across ages/species, viewport sizes, displaced poses, mirrors and reflection settings. Label unsupported fields and synthetic fallback lighting explicitly. This research does not establish a complete external world renderer or current-game visual parity.

**Object-definition follow-through, 5 November 2026:** [Resolve CAS room placements to renderable resources](CAS-Room-Object-Graph-Research) adds the maintained WorldObjectData entry point, an executed OBJD fixture check, exact model/material-variant links, Rust decoder limitations and provider/reference qualification tests. This is source/fixture evidence, not a completed installed-room reconstruction.
