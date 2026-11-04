# Reuse candidate: versioned tuning and patch review

Checked 2026-11-04. Static source review only. This is a concrete addition to [external tooling research](External-Tooling-Research-2026%E2%80%9011), not a replacement for Foundry's existing application or proof of live-game compatibility.

## Existing work that covers much of the patch-review problem

[LlamaLogic.TuningArchive](https://github.com/Llama-Logic/LlamaLogic/tree/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive) at commit **4a3d576f0afb776aba783db561760afb5b5de8b7** (October 29, 2026) contains versioned tuning capture, semantic comparisons, three-way merge, package update analysis and SimData planning. The source project declares version **1.0.3**, with .NET 6/7/8/9 targets, SQLite and ZstdSharp dependencies. This is the inspected source version, not a claim about a downloaded binary or the user's installed package.

**Best initial role:** an isolated, read-only patch-impact analyzer for Foundry/Apex tuning resources. It could supply the missing “old EA baseline / mod changes / new EA baseline” comparison instead of rebuilding that machinery. Runtime Python, Scaleform UI, native DLLs, arbitrary CAS meshes and live Sim state remain outside this tuning-merge scope.

Sources: [project and dependencies](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/LlamaLogic.TuningArchive.csproj), [capture API](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/TuningArchiveFile.Capture.cs).

## Reusable components and important defaults

### Three-way merge already exists

[TuningMerge.cs](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/TuningMerge.cs) compares base, mod and new-game XML, records conflicting paths and supports caller-selected conflict resolution. **Its default chooses the game side when a conflict is unresolved.** List alignment uses similarity heuristics, with an allocation cap that can turn large alignments into explicit conflicts.

For a requirements-preserving Foundry review, never present that default output as an approved automatic repair. Display both sides and the original base; require an explicit recorded decision for each conflict. Keep oversized/ambiguous cases visible rather than dropping a donor feature to obtain a merge.

### Baseline inference is not historical proof

[TuningPackageUpdate.cs](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/TuningPackageUpdate.cs) can infer a likely base using semantic distance across archived versions, or accept a declared base. It exposes ambiguity, possibly-older bases and declared-base disagreement. It also distinguishes unreadable, removed, matching and conflicting overrides.

Use an exact known baseline when available. Retain inferred-base status in every report and prohibit unattended edits from an uncertain base. The writer rejects the same normalized input/output path and saves a separate package; this is useful protection, not proof against aliases, hard links, interrupted writes or every existing-output condition. Start with analyze/report only and a fresh staging destination if later testing writes.

### Folder and SimData updates are explicit scope choices

[TuningFolderUpdate.cs](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/TuningFolderUpdate.cs) filters automatic merges by conflict/base uncertainty and emits review reports. [TuningFolderUpdateOptions.cs](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive/TuningFolderUpdateOptions.cs) defaults include replacing/removing selected SimData and adding missing columns to added tuning's SimData.

Do not assume “review a patch” authorizes these transformations. Specify no-write analysis initially; any later candidate must list exact changed resources and preserve unrelated bytes, unknown resources, compression/deletion semantics and prior artifacts. Tuning XML plus syntactically valid SimData is not a gameplay test.

## Existing tests to run, then extend

The inspected [merge tests](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive.UnitTests/TuningMergeTests.cs) cover independent edits, same/different concurrent edits, list additions/removals, root attributes, conflict decisions and oversized alignment. [Package-update tests](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.TuningArchive.UnitTests/TuningPackageUpdateTests.cs) cover unreadable overrides, same-path rejection, untouched resources and missing/stale/current/unneeded/unverifiable SimData. Test source was inspected; **these suites were not executed in this research pass**.

Proposed qualification for the existing developer, without interrupting active work:

1. Pin the tool and dependency versions. Build in an isolated environment and run upstream tests unchanged; retain the exact results.
2. Capture old/new tuning from authorized local game copies with game versions and input hashes. Keep EA source and private mod assets out of public fixtures.
3. Compare a known Apex tuning change and a separately licensed non-Apex example. Verify every intended modification and explain all conflicts/unknowns.
4. Add synthetic duplicate-list, reordered-list, uncertain-base, unexpected-XML, malformed-package and oversized-input cases. Measure bounded memory and cancellation.
5. If a candidate writer is later evaluated, use a fresh disposable output. Compare resource inventories, untouched payload hashes and intended changed fields; simulate interruption and verify the original is unchanged.
6. Only the coordinated game owner can then validate actual interactions, needs, form behavior, save/reload and cross-mod compatibility. A clean merge or green parser suite cannot close those gates.

## License and adoption decision

The repository's [MIT license](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LICENSE) permits reuse under its notice requirements. Audit the exact dependency/license set as well; do not infer rights to redistribute captured EA tuning or other authors' packages. The [Packages dependency manifest](https://github.com/Llama-Logic/LlamaLogic/blob/4a3d576f0afb776aba783db561760afb5b5de8b7/LlamaLogic.Packages/LlamaLogic.Packages.csproj) is a better current dependency record than older prose alone.

**Decision:** evaluate as an offline patch-review foundation, initially read-only. No library was installed, package modified, game started, performance result claimed or runtime dependency imposed by this contribution.
