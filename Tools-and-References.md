[← Home](Home) · [Research proposals](Research-Proposals) · [Roadmap](Roadmap-and-Verification)

# ⌘ Tools & References
**Purpose:** one useful directory, with adoption status kept separate from inspiration. Inventory reconciled October 14, 2026 against the repository toolbox and current research. Links do not certify current compatibility or authorize redistributing third-party assets.

## What is actually in the project?
The repository describes a recovered **Python Sims backend** and **Dear ImGui / Windows native overlay**. See [Source](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/tree/main/Source), [NativeOverlay](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/tree/main/NativeOverlay), [Dear ImGui](https://github.com/ocornut/imgui) and [recovery status](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/SOURCE_RECOVERY_STATUS.md). A component in recovered source is not proof of a validated current release.

## Existing behavioral and authorized baselines
| Reference | Why it matters | Status / guardrail |
|---|---|---|
| [TD1 source lineage](https://github.com/L-P-TD1/ts4-occulthybrid) · [maintained distribution](https://www.curseforge.com/sims4/mods/occult-hybrid-unlocker-stabilizer) | Hybrid transitions, historical fixes, tuning/build structure | Baseline/reference; Apex targets its own runtime |
| [MCCC downloads](https://deaderpool-mccc.com/downloads.html) · [MC CAS](https://deaderpool-mccc.com/mccas.html) · [MC Dresser](https://deaderpool-mccc.com/mcdresser.html) | Existing CAS/edit/copy behavior and implementation baseline | Owner-reported author permission; preserve provenance; final core must not require MCCC |
| [MCCC 2026.4 changelog](https://deaderpool-mccc.com/changelogs/mccc2026_4_0.html) · [2026.5 changelog](https://deaderpool-mccc.com/changelogs/mccc2026_5_0.html) | Recorded baseline changes and regression cases | Historical version references, not automatic latest-version claims |
| [thepancake1 Color Sliders](https://www.patreon.com/thepancake1/posts/color-sliders-157258822) | Exact color state, UI resources, conversion and compatibility | Owner-reported permission; reconcile patch support and preserve attribution |
| [Crilender CASUnlocks](https://www.curseforge.com/sims4/mods/casunlocks) | Category availability | Consult current authorization record; older toolbox restrictions and later owner permission must be reconciled |
| [Loulicorn Ultimate CAS Items Unlocker](https://www.curseforge.com/sims4/mods/ultimate-cas-items-unlocker) | Hidden/debug/occult catalog behavior | Reference; do not assume permission to copy |
| [Szemoka Unlock CAS Items](https://modthesims.info/d/672037) | Game-native reward unlock behavior | Reference; verify license and patch applicability |

## Package, CAS and Tray tooling
| Tool | Useful for | Adoption status |
|---|---|---|
| [Sims 4 Studio](https://sims4studio.com/) | Resource inspection, CAS parts and asset comparison | External inspection/reference tool; integration capability must be tested |
| [Sims 4 Tray Importer](https://luniversims.fr/files/file/73-sims-4-tray-importer/) | Tray/CC browsing benchmark requested by owner | Behavioral comparator; not a declared runtime dependency |
| [sims4toolkit models](https://github.com/sims4toolkit/models) | CAS/package models | Existing toolbox candidate; recorded MIT, verify exact revision |
| [sims4toolkit extraction](https://github.com/sims4toolkit/extraction) | Game-file indexing/extraction | Existing toolbox candidate; recorded MIT |
| [LlamaLogic](https://github.com/Llama-Logic/LlamaLogic) | Package reader/writer | Existing toolbox candidate; recorded MIT |
| [ModTS4](https://github.com/PhuVinhAI/ModTS4) | Package authoring and patch-delta workflows | Existing toolbox candidate; recorded MIT |
| [Sims4Tools / s4pi](https://github.com/s4ptacle/Sims4Tools) | Resource wrappers and image/package formats | Technical reference; audit license, resource-version support and tests before reuse |
| [TS4SimRipper](https://github.com/CmarNYC-Tools/TS4SimRipper) · [releases](https://github.com/CmarNYC-Tools/TS4SimRipper/releases) | Sim appearance/morph reconstruction reference | GPL-3.0 shown by repository; review compatible licensing before copying/linking |
| [CmarNYC Tools](https://github.com/CmarNYC-Tools) | CASTools and related maintained tools | Follow the actual project/license; no automatic dependency |

## Modding and appearance research
- [XML Injector source](https://github.com/Oops19/TS4-XmlInjector): injection-pattern reference; optional interoperability is separate from a core dependency.
- [Stark DevKit](https://github.com/stark-studio-labs/sims4-stark-devkit): development-kit candidate from the existing toolbox.
- [Modifying Sim Appearances](https://thesims4moddersreference.org/tutorials/modifying-sim-appearances/): author tutorial on parts, modifiers and occult ownership. Validate patch-sensitive examples before using them.
- [TD1 historical author page](https://modthesims.info/d/643617/occult-hybrid-unlocker-amp-stabilizer.html), [IcedCream predecessor](https://modthesims.info/d/647863/all-in-one-occult-hybrid-stabilizer.html), [BearlyBearable comparator](https://modthesims.info/d/691009/occult-hybrid-mod.html): historical failure modes and regression research; do not install superseded stabilizers alongside Apex merely because they are listed here.

## Promising community work to evaluate
| Candidate | Concrete lead | Important limitation |
|---|---|---|
| [TS4MM](https://github.com/TrollingDEAD/The-Sims-4-Mod-Manager-TS4MM) | README describes separated core logic, resource/module collision checks, Tray dependencies and cached game indexing | Not tested here. Its README explicitly says Tray thumbnails are not rendered and some lot/room counts are incomplete. It is not a drop-in solution for all Apex goals |
| [sims4-mod-conflicts](https://github.com/mulieris/sims4-mod-conflicts) | Small DBPF resource-collision inspection candidate | Shared resource keys do not establish every gameplay/script conflict; parser coverage needs testing |

Prefer contributing narrowly scoped parser fixtures, thumbnail regressions or dependency-resolution fixes upstream when a project fits. No upstream contributions or integrations are claimed from this research pass. Avoid filename-age heuristics as an automatic reason to disable mods.

## Native diagnostics and performance
- [PresentMon](https://github.com/GameTechDev/PresentMon): frame/present telemetry.
- [Windows Performance Recorder / Analyzer](https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-xperf-wpa-wpr): CPU/thread/file activity investigation.
- [MinHook](https://github.com/TsudaKageyu/minhook) and [Microsoft Detours](https://github.com/microsoft/Detours): existing instrumentation candidates; use only narrowly justified hooks, not indiscriminate interception.

## Reuse checklist
1. Pin the exact version/commit and inspect actual code, tests and license.
2. Classify **use as-is / adapt / reference / reject**, with a specific reason.
3. Record owner permissions separately from the public license and preserve notices.
4. Run representative fixtures before claiming compatibility or performance.
5. Keep the integrated Apex experience; external tool references are not a requirement to launch many apps for normal use.

**Canonical records:** [Developer Toolbox](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/DEVELOPER_TOOLBOX.md) · [Third-party notices](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/THIRD_PARTY_NOTICES.md) · [Authorized strategy](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/blob/main/docs/AUTHORIZED_BASELINE_STRATEGY.md)
