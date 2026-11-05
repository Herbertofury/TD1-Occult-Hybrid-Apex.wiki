# Garment shadow textures: CASP references and atlas composition

Public-source inspection, **5 November 2026**. This supplements [Rig, Morph and Material Reuse](Rig-Morph-and-Material-Reuse), especially its TONE/decoder notes. It addresses a `shadow-reference-unresolved` diagnostic without claiming to have reproduced or fixed a particular application's failure. No installed assets, active application, game session or project agent was accessed. The shadow map discussed here is a **CAS garment texture**, not a room mirror, floor blob shadow, mesh shadow LOD or real-time shadow-map render target.

## First inspect the reference, not the compositor

The most useful implementation chain is:

**Selected CASP → ShadowIndex → that CASP's resource-key table → exact texture key/provider → decoded pixels → shadow conversion → ordered CAS atlas.**

[CmarNYC's firsthand explanation](https://modthesims.info/showthread.php?t=541219) says recolors can share a shadow map and that the association is the CASP's indexed reference, not texture proximity or membership in the same package. Therefore a different shadow instance from the diffuse instance, a shared shadow across swatches, or an external dependency is not itself an error. This is a historical explanation corroborated by the implementations below, not a current-game compatibility claim.

### A bounded binary check

[SimRipper's CASP reader](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/CASP.cs#L622-L670) reads diffuse index, **shadow index**, composition method and region-map index as separate bytes after the variable LOD/slot sections. It later reads a byte-counted resource-key table. [TGI's IGT reader](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TGI.cs#L106-L125) establishes each CASP table entry as little-endian **uint64 instance, uint32 group, uint32 type**. This is not the OBJD model-key word ordering described in the room-reconstruction page.

The preserved [EA-authored CASP v49 template](https://github.com/SimsEdit/Sims-4-Modding-Docs/blob/1c3dfd7d038725dbe801bc89be37faaa66cd6f21/Binary%20Templates/CASPart_0x034aeecb_v49.bt#L192-L205) independently locates the table at **8 + the uint32 at byte offset 4**. Its [ResourceKey definition](https://github.com/SimsEdit/Sims-4-Modding-Docs/blob/1c3dfd7d038725dbe801bc89be37faaa66cd6f21/Binary%20Templates/CASPart_0x034aeecb_v49.bt#L12-L56) and [shadow field](https://github.com/SimsEdit/Sims-4-Modding-Docs/blob/1c3dfd7d038725dbe801bc89be37faaa66cd6f21/Binary%20Templates/CASPart_0x034aeecb_v49.bt#L417-L448) provide a useful cross-check. The template rejects versions outside 26–49; it is not sufficient alone for later CASPs.

**Recommended diagnostic:** retain the CASP version, decompressed byte length/hash, declared table offset/count, parsed ShadowIndex and full resolved key. Check `tableStart + 1 + 16 × count` against the buffer, and check the index against the count **before** indexing. Compare a version-aware sequential parser's table position with the declared table position. Do not locate ShadowIndex using one fixed file offset or assume it is the byte immediately before the key table.

[SimRipper's current repository pin](https://github.com/CmarNYC-Tools/TS4SimRipper/tree/862a32949e5156b371e2d2f83de4e37e0bb1afcc) was last committed February 8, 2026. Its [version branches](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/CASP.cs#L503-L550) include a uint16 field at v50 and a counted exclusion list at v51; v52 adds another byte before the table. The reader proceeds sequentially rather than seeking to its stored offset. These are specific implementation facts, not proof of arbitrary future-version support. Unexpected versions/layout mismatches must remain distinguishable from missing texture resources.

### Absence is a value, not a hard-coded table index

[CASP.EmptyLink](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/CASP.cs#L406-L415) searches for an **all-zero key anywhere in the table**. Do not classify ShadowIndex 0 as absent without dereferencing it, and do not replace an invalid index with zero. Conversely, a valid index pointing at an all-zero key is not an unresolved external dependency.

Keep at least these outcomes separate: no shadow referenced; malformed/out-of-bounds reference; unsupported CASP layout; nonzero key absent from the available index; resource present but unreadable/unsupported; decoded shadow ready. A decoder's null return alone cannot distinguish them.

## The shadow loader is not the diffuse fallback chain

[PreviewControl](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L581-L597) sends the diffuse key to `FetchGameTexture`, but the shadow key directly to `FetchGameImageFromRLE`. [The latter](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/GameFileHandler.cs#L849-L935):

- Returns null immediately when the **instance is zero**. This is broader than an all-zero-key check; preserve anomalous partially-zero keys for diagnosis rather than silently normalizing them.
- Selects a provider through the requested key, then searches that package for the exact type/group/instance. Its same-group/instance LRLE alternative is examined only inside that selected package, and read only when the original stream is shorter than four bytes.
- Passes the resulting stream through `RLEResource` and DDS reconstruction, then resizes a non-specular image to `currentSize`. It returns null and records an error on failure.

That is **not** a global LRLE fallback when the requested RLE key is absent. Nor does the function dispatch that alternate payload to SimRipper's separate LRLE class. Do not generalize its narrow fallback into an authoritative game resolution rule.

The [resource-type definitions](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/ResourceType.cs#L1133-L1142) identify RLE2 as **0x3453CF95** and RLES as **0xBA856C78**; [LRLE](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/ResourceType.cs#L737-L739) is **0x2BC04EDF**. Preserve the CASP's actual type and group. Do not force all garment maps through a diffuse/LRLE-only catalog filter, infer RLES merely because a texture is grayscale, or rewrite the group to zero.

[s4pi's RLE header reader](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/ImageResource/RLEResource.cs#L1693-L1720) reads a DXT5-or-L8 format field, RLE version, dimensions and mip count from the decompressed payload. [RLE version constants](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/ImageResource/RLEResource.cs#L1797-L1801) distinguish RLE2 and RLES. Keep resource type, detected payload format, native dimensions and decode result separately. EA's [CAS authoring criteria](https://media.contentapi.ea.com/content/dam/eacom/SIMS/common/create-a-sim-technical-test-criteria.pdf) require a separate shadow map and discuss RLE-compressed **TGA source exports**; that is not a specification of the packaged RLE2 codec.

## A second maintained tool confirms nonzero shadow groups

[CASTools, February 6, 2026 patch-update pin](https://github.com/CmarNYC-Tools/TS4CASTools/commit/67d00ebb9016092b8f64ef94ec7ffb5329cf3342), supplies a practical cross-check. This is a separate project with shared CmarNYC lineage, **not an independently authored implementation**.

- Its [shadow import path](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/CASTools/ClonePackProperties.cs#L924-L953) creates a new shadow as **RLE2, group 0x80000000**, with an instance generated from an `_shadow` name. Existing in-package shadow keys are retained. The nonzero group is a concrete reason not to force group zero; the naming scheme is an authoring convention, not a lookup algorithm for arbitrary files.
- Its [preview call](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/CASTools/ClonePackProperties.cs#L463-L474) dereferences ShadowIndex, then [FindCloneTextureRLE](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/CASTools/ClonePackProperties.cs#L2201-L2243) matches the exact full key, checks the clone package first and then `gamePacksOther.Union(gamePacks0)`. An all-zero key or missing resource returns null. Its `DDS` branch uses DSTResource; other inputs use RLEResource. This helper does not try alternate resource types globally. The tool's source search order is not authoritative game precedence.
- Its [link-list rebuilder](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/XmodsDataLib/CASP.cs#L1584-L1619) deliberately puts an empty key at entry 0, explaining that convention. Its [EmptyLink getter](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/XmodsDataLib/CASP.cs#L750-L759) still searches for the actual all-zero entry. Bounds checking remains the caller's responsibility.

## Composition after resolution

[SimRipper draws each available shadow before that item's diffuse](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L865-L918), into both its general and clothing canvases, after sorting by composition method descending and layer ascending. A null shadow is skipped, rather than aborting the entire composition. This is useful degraded-preview behavior to compare, **not permission to report a missing required dependency as complete**.

Its [DisplayableShadow conversion](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/PreviewControl.cs#L2176-L2216) is an empirical display transform, not a verified EA shader: for pixels whose input alpha is nonzero, it derives a clamped intensity from the average red/blue channels, converts that to at most 127 alpha and sets RGB to black. Green is not used, and positive input-alpha magnitude is not preserved. Keep raw decoded pixels separately; do not multiply this map into albedo or apply this transform twice simply because the resource is called a shadow.

## Minimal acceptance set

These are proposed checks, **not executed current-game tests**:

1. Parse a valid nonzero reference at table index 0, an all-zero reference at a nonzero index, an out-of-range index and a truncated table. Only the all-zero key is the explicit absence case.
2. Resolve two swatches sharing one shadow, two swatches using different shadows, and a texture outside the CASP's package. Verify full keys and winning providers independently of diffuse selection.
3. Exercise same-instance/different-group collisions, a valid game resource overridden by CC, and a present-but-broken winning provider. Do not substitute another provider or an unrelated texture without an explicit diagnostic policy.
4. Keep absent reference, missing resource, decompression failure and unsupported image format distinct. Decode RLE2 DXT5/L8 and RLES using self-authored/licensed fixtures, inspect raw channels, then test resampling/alpha conversion separately.
5. Compare shadow-only, diffuse-only and combined intermediate atlases before lighting. Include transparent pixels, positive-alpha values of different magnitudes, red/blue versus green variation, overlapping garments and reordered layers. Report a shadow-skipped preview as partial.
6. Have the existing coordinated game workflow perform later matched visual comparisons. A successful lookup or attractive atlas is not native CAS parity.

**Licensing:** CASTools [source headers](https://github.com/CmarNYC-Tools/TS4CASTools/blob/67d00ebb9016092b8f64ef94ec7ffb5329cf3342/src/CASTools/ClonePackProperties.cs#L1-L16) specify GPL-3.0-or-later. SimRipper's repository is [GPL-3.0](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/LICENSE); its [TGI file header](https://github.com/CmarNYC-Tools/TS4SimRipper/blob/862a32949e5156b371e2d2f83de4e37e0bb1afcc/src/TGI.cs#L1-L16) specifies GPL-3.0-or-later. [RLEResource's header](https://github.com/s4ptacle/Sims4Tools/blob/b5db166dd4b935abc9f47c4c998fce98c61bd4de/s4pi%20Wrappers/ImageResource/RLEResource.cs#L1-L27) preserves Rick's permissive three-condition notice and adaptation credits, but its s4pi dependencies are not thereby relicensed. The EA template is a preserved reference with an EA copyright header, not an established open-source grant. Review file/dependency notices before copying or porting. Code licenses do not grant redistribution rights to EA textures or creator assets.
