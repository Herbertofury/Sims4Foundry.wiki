# External tooling research — November 2026

Research inventory for a **standalone Sims4Foundry** tool that can support testing other mods, not a required Apex runtime. These are candidate references and existing tools, not recommendations to replace current code. A target-specific, requirements-preserving comparison is required before adoption. Check each component's exact license, dependencies and current game-version support.

## In-game tests and integration

- [Sims 4 Community Library](https://github.com/DeviantGameMods/Sims4CommunityLibrary) documents in-game test classes, result logs, events and interaction APIs. Its repository states CC BY 4.0 and asks creators not to bundle duplicate installations. Evaluate test discovery, owner-thread behavior, packaging, overhead and dependency implications against Foundry's standalone requirement; the library is not a complete CAS/Live/Build controller.
- [PlumbBuddy](https://github.com/Llama-Logic/PlumbBuddy) is an MIT-licensed desktop mod assistant with runtime integration. Its [UI Bridge documentation](https://github.com/Llama-Logic/PlumbBuddy/wiki/UI-Bridge) describes player-authorized, sandboxed web UIs and communication with installed script mods. Study its consent boundary and lifecycle as a design reference; it does not itself demonstrate all Foundry game-control operations. Do not silently grant new persistent access or assume bridge consent.
- [TS4 Remote REPL](https://codebleu.itch.io/ts4-remote-repl) is described by its creator as a PlumbBuddy UI Bridge mod for interactive Python in the running game. This is a research and debugging reference, not a proposed unrestricted automation endpoint. Verify its source, license, trust boundary and game compatibility independently before any use.
- [TS4 modding workspace](https://github.com/azigler/ts4-modding-workspace) documents a script-mod development workspace and packaging workflow. Check its exact license, game Python version and deterministic build behavior before copying or replacing Foundry's builder.

## Asset and package references

- [Sims 4 Toolkit](https://sims4toolkit.com/) provides open-source package, tuning and binary-resource models. Compare full resource identity, compression handling, round-trip fidelity, corruption behavior, memory and performance against Foundry's current parser; no winner is established here.
- [LlamaLogic Packages](https://llama-logic.github.io/LlamaLogic/packages/LlamaLogic.Packages.html) documents DBPF package models. The current [NuGet package](https://www.nuget.org/packages/LlamaLogic.Packages/) notes third-party components and attribution; review exact versions and their licenses before reuse. Compare complete durable writes and recovery, not only parse throughput.
- [TS4 SimRipper](https://github.com/technificentConsulting/TS4-SimRipper) reads saves and constructs morphed, textured meshes; its repository is GPL-3.0. It is an asset/appearance comparison source, not a complete live-game automation backend. Confirm licensing and fixture rights before reuse.
- [TS4 Animation Browser](https://github.com/Demeterio/TS4-Animation-Browser) documents rigged animation previews, timeline controls and experimental VFX. Its stated copyright does not grant code reuse; treat it as a functional comparison and inspect permissions separately.
- [EA CAS technical test criteria](https://media.contentapi.ea.com/content/dam/eacom/SIMS/common/create-a-sim-technical-test-criteria.pdf) describes visual checks for CAS assets. It supplements, rather than replaces, automated and in-game testing.

## Qualification matrix

Record actual game build, exact artifacts, explicit owner/session and mode. Separately test launch and normal exit, CAS readiness and acknowledged actions, Live interactions, Build/Buy operations, screenshots, interruption/restart, saves and restoration. Distinguish synthetic tests, real in-game observations and independently reproducible results. Protect unrelated saves and avoid treating a missing window or acknowledgment as proof of completion.

Research checked 2026-11-04. No comparison above establishes a speedup, compatibility or full Foundry integration. Private saves, game assets and account data are not publication fixtures.


## Verifying game-script research

- [Motherlode](https://github.com/BigBadBleuCheese/Motherlode) is an MIT-licensed Python 3.7 decompiler whose author describes recompiling output with CPython 3.7 at -OO and checking each code object. Its report separates exact matches, normalized equivalent control flow and unverified results. The author reports 3,323 files and 72,954 code objects verified on their game installation; that is the creator’s result, not a Foundry or current-build validation. Engine-native modules are represented by stubs, and comments, docstrings and erased code cannot be recovered.
- Evaluation case: on an authorized local game installation, record game version and input archive hashes; retain the tool version, Python build, exact/equivalent/unverified counts and report. Compare representative CAS, Live and Build symbols with the existing source/reference workflow and separately validate any proposed calls in-game. Do not publish EA game source or private mod data. Review equivalence normalization, source, dependencies and license before use. The launcher may download Python and overwrites prior output directories holding its reports, so isolate outputs and inspect the flow first. No speed, correctness or compatibility improvement over Foundry has been established.


## Versioned tuning and patch review

[LlamaLogic TuningArchive reuse research](Tuning-Patch-Reuse-Research) maps an existing source-backed versioned capture, three-way merge, package analysis and SimData workflow to Foundry. Start with read-only analysis: baseline inference, default conflict resolution and update options need explicit qualification before any write.
