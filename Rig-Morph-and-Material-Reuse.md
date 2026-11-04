# External CAS: rig, morph and material implementation leads

Checked 2026-11-04. Extends the [external CAS reuse map](External-CAS-Reuse-Map) with source-level entry points. These are inspected implementations and proposed comparisons, not executed integration tests or current-game compatibility claims. Keep the recovered renderer and coordinated game-testing session intact.

## First slice to evaluate

Use the maintained CmarNYC-Tools SimRipper source as an **appearance reconstruction reference**, and MorphMaker as a **controlled morph fixture generator**. Compare intermediate geometry, skeleton and texture outputs before replacing any renderer code. Keep input TGI/provider identity, GEOM vertex IDs, bone hashes, age/frame/form, outfit and source revisions in the comparison record. GPU vertex reordering must not silently change morph correspondence.

The licensed candidates below carry GPL obligations; they are not permissively licensed drop-ins. The exact component and intended distribution must be compatible before copying or porting. Reference-only projects are separately identified. Neither a repository's code license nor a successful export establishes permission to redistribute EA meshes, rigs, textures or third-party CC.

## SimRipper: follow the existing reconstruction stages

Pin [862a32949e5156b371e2d2f83de4e37e0bb1afcc](https://github.com/CmarNYC-Tools/TS4SimRipper/tree/862a32949e5156b371e2d2f83de4e37e0bb1afcc), rather than assuming a release binary and the source tree are identical. Relevant source headers grant GPL version 3 or later; retain file notices and audit dependency/asset terms.

Start at [Form1.DisplaySim](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/Form1.cs#L484-L1010): it selects form-specific appearance and resolves modifiers with tuning-adjusted weights. An occult rig plus the base human appearance is not equivalent. The February 8 source includes a [CASP-v51 completion fix](https://github.com/CmarNYC-Tools/TS4SimRipper/commit/7d5dede0d4e943c97321227f6bd5f0c26c33f4d8) newer than the [February 5 release 3.14.2.11](https://github.com/CmarNYC-Tools/TS4SimRipper/releases/tag/3.14.2.11). This establishes maintenance history, not November-patch compatibility.

| Need | Concrete entry point | What the adapter must preserve |
|---|---|---|
| Morph application order | [PreviewControl.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs), `GetCurrentModel`, `LoadBGEOMorph`, `LoadDMapMorph`, `LoadBONDMorph` | BGEO, frame changes, regional deformer maps, bone deltas, seam matching and pregnancy are distinct stages. A generic list of position deltas is insufficient. Separate body/glass groups must not apply the same rig update twice. |
| Bone identity and transforms | [RIG.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/RIG.cs), `GetBone`, `BoneMorpher`, bone local/global rotation and world position; [GEOM.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/GEOM.cs), `BoneMorpher` | Map hashes to the correct rig, preserve hierarchy and distinguish local transforms, world-space vertex deformation and the morphed bind skeleton. Missing bones must remain visible diagnostics. |
| Rigged interchange | [ColladaDAE.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/ColladaDAE.cs), `DAE(GEOM[], …, RIG, …)`, `Write`, `WriteSkeletonJoint` | Compare bone assignments, inverse bind transforms, coordinate conversion and hierarchy separately from pixels. Do not run an already converted mesh through a second axis conversion. |
| Appearance versus preview shading | [SkinBlender.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/SkinBlender.cs), [PeltBlender.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PeltBlender.cs), and [MorphPreview.xaml.cs](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/MorphPreview.xaml.cs) | Preserve composed texture outputs as evidence. The WPF preview's diffuse/specular shading is not a reference implementation of the game's complete material pipeline. A matching preview does not establish normal/emission/alpha parity. |

Four non-obvious details deserve explicit fixtures:
- [DMAP application](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L204-L289) uses UV1/stitch UVs, cropped half-pixel coordinates, original positions for mirroring and tag-dependent skin/robe blending. Sampling the visible UV0 atlas will not reproduce it. Retain each modifier's shape/normal association when one resource is missing.
- [Quaternion weighting and matrix construction](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/Geometry.cs#L961-L1094) are not conventional slerp and R*S. The source's half-weight 90-degree rotation evaluates to about 53.1301 degrees, not 45. Reproduce pinned-source behavior separately from judging game correctness; do not silently substitute standard math and call the result equivalent.
- [UpdateSlotTargets](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L1280-L1419) calculates attachment positions from barycentric coordinates on final morphed triangles and converts them through a parent inverse transform. Include accessories and slot-position errors in acceptance, not only the neutral body mesh.
- [Texture composition](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L865-L1246) distinguishes composition mode, layer order, tone-dependent makeup opacity, color shifts, body/glass/wing stacks and premultiplied versus straight alpha. Compare intermediate outputs before lighting. Its WPF preview does not bind the composed bump/emission outputs.

**Build correction:** the tree has both the older [.NET Framework project](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TS4SimRipper.csproj) and a [.NET project targeting net6.0-windows/net8.0-windows](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TS4SimRipper.NET.csproj). Both retain Windows x64/WPF/WinForms and s4pi dependencies. This is not a cross-platform renderer library without adaptation.

## MorphMaker: generate known inputs rather than guessing morph semantics

[CmarNYC-Tools/TS4MorphMaker](https://github.com/CmarNYC-Tools/TS4MorphMaker/tree/a229c8a01bcd5fea2dae54a9b8cfca2b41a948d3) includes September 2025 GEOM v15 and fairy-type updates. Its [MakeBGEO.cs](https://github.com/CmarNYC-Tools/TS4MorphMaker/blob/a229c8a01bcd5fea2dae54a9b8cfca2b41a948d3/src/MakeBGEO.cs), [MakeDMAP.cs](https://github.com/CmarNYC-Tools/TS4MorphMaker/blob/a229c8a01bcd5fea2dae54a9b8cfca2b41a948d3/src/MakeDMAP.cs) and [bone-delta preview](https://github.com/CmarNYC-Tools/TS4MorphMaker/blob/a229c8a01bcd5fea2dae54a9b8cfca2b41a948d3/src/MakeBoneDeltaPreviewControl.cs) have GPL-3.0-or-later headers.

- `BGEOgo_button_Click` compares base/morphed meshes, checks group/vertex counts and uses vertex IDs when available. Use a deliberately changed vertex and a separately changed normal to test the two delta paths. A matching vertex count alone does not establish matching order.
- `MakeMap`/`GetDeltas` generate position/normal maps from UV1 and distinguish skin and robe channels, including copied/dropped robe modes. Compare edge/seam samples and both channel choices, not just a central body vertex.
- Use self-authored or otherwise authorized fixtures. Exporting game meshes does not make them redistributable test assets. No MorphMaker binary or fixture-generation flow was run here.

## S4AnimTools: useful pose workflow, source reuse not yet cleared

[thepancake1/_s4animtools](https://github.com/thepancake1/_s4animtools/tree/05a378c7ff3806137c17507daaca6929543b8482) received a February 2026 change. Its documented workflow handles Blender-authored multi-actor clips and body-shape-aware IK baking, complementing Sims 4 Studio.

The inspected [rig importer](https://github.com/thepancake1/_s4animtools/blob/05a378c7ff3806137c17507daaca6929543b8482/rig/create_rig.py) exposes parent-relative transforms, quaternion component reordering and an armature object rotation. [Animation export](https://github.com/thepancake1/_s4animtools/blob/05a378c7ff3806137c17507daaca6929543b8482/animation_exporter/animation.py) separates translation, rotation, scale and IK channels. This is a concrete authoring/comparison workflow, **not evidence of a complete arbitrary game-clip importer**. The pinned `clip_processing/clip_importer.py` is empty.

No reuse license was found in the pinned repository tree, README or inspected modules. The existing Color Sliders permission record does not by itself establish permission for this separate project. Keep this reference-only unless an applicable license or author grant covers the intended files. Independently validate version/bounds, parent order and scale; the observed rig-import construction assumes prior parent bones and does not apply its parsed scale to the constructed matrix.

## Blender GEOM Tools: useful limited comparison, misleading rig claims

[blancodagoat/blender-sims4-geom](https://github.com/blancodagoat/blender-sims4-geom/tree/551b560e9e3929a9f840f787be3cfba91da149d7) has GPL-3.0-or-later headers in the inspected import modules and a [GPL license](https://github.com/blancodagoat/blender-sims4-geom/blob/551b560e9e3929a9f840f787be3cfba91da149d7/io_simgeom/LICENSE). However, the [February 3, 2026 commit removes rigging functionality](https://github.com/blancodagoat/blender-sims4-geom/commit/551b560e9e3929a9f840f787be3cfba91da149d7), including the rig importer and bundled rigs, while the README still advertises it. Do not select it as the rig foundation based on the feature list.

- [geom_load.py](https://github.com/blancodagoat/blender-sims4-geom/blob/551b560e9e3929a9f840f787be3cfba91da149d7/io_simgeom/io/geom_load.py), `GeomLoader.readGeomFromBytes`, is a separate GEOM parsing comparison.
- [geom_import.py](https://github.com/blancodagoat/blender-sims4-geom/blob/551b560e9e3929a9f840f787be3cfba91da149d7/io_simgeom/io/geom_import.py) and [morph_import.py](https://github.com/blancodagoat/blender-sims4-geom/blob/551b560e9e3929a9f840f787be3cfba91da149d7/io_simgeom/io/morph_import.py) expose coordinate/UV conversion, bone weights and same-index morph offsets. The latter creates linked mesh objects, not the entire TS4 BGEO/DMAP/BOND appearance pipeline.
- [package_import.py](https://github.com/blancodagoat/blender-sims4-geom/blob/551b560e9e3929a9f840f787be3cfba91da149d7/io_simgeom/io/package_import.py), `_create_materials`, enumerates package textures and shares the first RLES image across diffuse materials. Treat that as a browsing convenience, not verified per-CASP resource resolution or game shader reconstruction. Multi-swatch/multi-material fixtures should catch a visually plausible wrong texture assignment.

## Primary references and a bounded acceptance set

The [community-authored RIG format reference](https://modthesims.info/wiki.php?title=Sims_4:0x8EAF13DE) records hierarchy, bone hashes, transforms and version-dependent IK sections. It dates to 2014 and marks some fields uncertain: corroborate it against exact current resources and implementation behavior.

For a GLB output boundary, use the [Khronos glTF specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html): TRS order, XYZW quaternions, matching joint/inverse-bind order and morph-before-skinning are explicit contracts. Color textures and data textures have different transfer functions; normal maps, metallic/roughness and Sims specular channels are not interchangeable. [Khronos glTF-Validator](https://github.com/KhronosGroup/glTF-Validator) ([Apache-2.0](https://github.com/KhronosGroup/glTF-Validator/blob/main/LICENSE)) supplies local structural/accessor/animation validation and JSON reports. Passing it cannot establish Sims appearance parity.

Proposed first comparison set, **not executed**:
1. Identity bind pose, one translated bone, one rotated bone, nonuniform scale and a parent/child chain. Compare bone matrices and selected vertex coordinates before screenshots.
2. One BGEO, one skin/robe DMAP, one BOND, then their ordered combination. Repeat with split body/glass geometry to catch duplicate rig updates; inspect neck/wrist seams and normals.
3. One base skin plus detail/overlay, pelt/paint, alpha hair and a multi-swatch package. Retain decoded and composited pixels separately from lit renders. Test absent/unsupported resources without substituting another swatch.
4. A licensed/self-authored pose with root motion and an IK contact, followed by age/frame/form variants required by the project. Check joint-name/hash mapping and contact drift, not merely whether an animation plays.

Record input hashes, exact tool/source versions, stage outputs, numerical tolerances and independent visual evidence. Only the existing coordinated game owner should perform the later matched in-game checks. This research neither changes active tasks nor starts another game controller.
