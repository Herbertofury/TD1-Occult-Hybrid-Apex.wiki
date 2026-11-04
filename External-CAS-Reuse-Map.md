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
