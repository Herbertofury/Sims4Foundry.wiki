# Sims4Foundry — owner requirements and completion checklist

**Read before finishing a pass or declaring completion.** Foundry must be a standalone tool usable for Apex and other Sims 4 mods, not dependent on Apex. Unchecked means end-to-end fulfillment has not been established; individual prototypes and tests can exist. Reconcile active work and the latest user instructions before editing or publishing.

## Standalone game automation

- [ ] Reuse and adapt already-discovered Modernize methods rather than starting over, while removing any required Apex runtime dependency. Preserve exact attribution and applicable rights.
- [ ] Provide reliable non-Computer-Use workflows for detecting the correct game, launching through the legitimate launcher, observing readiness, entering and exiting the game and confirming actual process termination. Handle ordinary dialogs using established supported methods; never claim success from a click or missing window alone.
- [ ] Support full CAS interaction: readiness and owner identification, categories, items, swatches, sliders and appearance readback; capture screenshots and verify acknowledged results. Cover edits, cancel, save and exit, including failure/restart handling.
- [ ] Support Live-mode interaction and observation across relevant UI, Sim, household and game states, with correctly scoped owner and action identity.
- [ ] Support Build/Buy interaction and observation, including navigation, selection and placement/editing workflows as applicable. Do not label a partial read-only route complete.
- [ ] Give callers usable commands/API, help, examples, diagnostics and explicit unsupported/error states. Test real game behavior; fixture or fake-window tests alone are not game qualification.

## Mod development and maintenance

- [ ] Restore and verify the complete Foundry application/source and its documented creator-tool features, not only the CLI. Preserve existing capabilities and current owner changes.
- [ ] Support discovering, inspecting, building, validating, packaging, updating and testing multiple Sims 4 mods and their dependencies; preserve complete resources, identity, metadata and compatibility.
- [ ] Provide reliable reusable testing and evidence capture for Apex, external CAS and future mods: exact game/build versions and artifact hashes, actual action receipts, images/video where needed, failure logs and reproducible scenarios.
- [ ] Research and compare existing tools and implementations before replacing them. Use [External Tooling Research](External-Tooling-Research-2026%E2%80%9011) as an inventory, not proof that an untested candidate is superior.

## Safety, performance and delivery

- [ ] Preserve user saves, profiles, installed mods and unrelated data. Support explicit, reversible changes, conflict detection, backups and recovery; never blindly replay an uncertain action.
- [ ] Test interrupted sessions, restarts, process identity, denied/failed actions and lost acknowledgments. Record whether each operation really ran and preserve last-good state.
- [ ] Measure input/scroll responsiveness, game overhead, startup, memory and long-running stability with representative workloads. Fix real bottlenecks without losing features.
- [ ] Publish conflict-aware source checkpoints, exact artifacts, tests and instructions; verify remote content and CI. Keep work progressing at closeout until all requirements are met, while coordinating shared game/project state.

Related: [Apex active checklist](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/Active-Player-Checklist), [external CAS checklist](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/External-CAS-Owner-Checklist), [draft CLI work](https://github.com/Herbertofury/Sims4Foundry/pull/6). Last reconciled 2026-11-04; link exact evidence before checking an item.

## Concrete acceptance cases

These cases make the owner's broad requirements testable. They are proposed verification details, not a claim that the current CLI implements them. Record exact game build, commit/artifact hashes, profile, preconditions, request ID, before/after observations and failure evidence for each.

### Standalone launch, save and exit
- [ ] Build and run with no Apex checkout, Apex script, bridge or DLL installed; then test Apex separately as one consumer and at least one non-Apex mod as another. Record any runtime dependency.
- [ ] Detect the intended game installation and launcher; reject ambiguous paths or multiple matching sessions. Launch once, bind the resulting process lifetime and window, and independently verify main-menu readiness. Test already-running game, unknown dialog, denied launch and delayed readiness.
- [ ] On a disposable profile, load the exact household and save slot, make a known change, save and reload it. Separately test return-to-menu, discard-and-exit and save-and-exit. Confirm the original process terminates; a missing window or accepted request is not proof of exit or saving.

### CAS
- [ ] Identify the exact CAS session, selected Sim, form, outfit category and slot; navigate categories and search, select a known EA item and authorized CC item, select swatches and adjust a slider. Capture the actual screen and read back the selected identities and values.
- [ ] Make a scoped edit, undo and redo it; cancel CAS and prove the original remains. In a separate run accept the edit, verify return to Live, then explicitly save/reload and verify persistence. CAS cancel, canceling an accept-continuation, returning to Live and saving to disk are separate outcomes.
- [ ] Repeat with a multi-Sim household and representative supported occult forms; verify unrelated Sims, forms, outfits and gameplay state do not change. Show missing resources and unsupported surfaces explicitly.

### Live mode
- [ ] Select the exact Sim and household, read queued and running interactions separately, change game speed, issue a chosen interaction and verify its actual result rather than only enqueue acknowledgment.
- [ ] Queue two occurrences of the same interaction tuning, cancel only the selected occurrence and prove the other survives. A tuning ID is not sufficient proof of a unique occurrence. Test travel and household changes for each claimed supported action.

### Build/Buy
- [ ] Enter Build, search/select a specific catalog object, place it, identify the resulting object instance, move and rotate it, change its swatch, undo/redo, delete it and exit Build. Verify lot, floor, mode, object identity and before/after state at each step.
- [ ] Declare and test supported room, surface and object operations individually; a mode flag or object-reader seam is not a placement/editing pass.

### Mod workflow, recovery and delivery
- [ ] Demonstrate discovery, dependency/resource inspection, build, validation, deterministic packaging, version comparison, reviewed install to a closed disposable profile, gameplay regression and rollback for at least two mods, including a non-Apex project. Test missing dependencies, collisions, corrupt archives and unsupported formats; preserve unknown resources.
- [ ] Inventory the original Foundry application features and source bundle, verify hashes/completeness, build the actual application, exercise each recovered feature and list unresolved gaps. The CLI alone does not prove the application restored.
- [ ] Test lost acknowledgments, duplicate requests, restart, PID/window reuse, changed owner, failed writes and partial updates. Inspect uncertain outcomes before retry; preserve the last-good state.
- [ ] Record launch time, input/scroll latency, frame-time impact, memory and sustained-session behavior for named workloads against retained baselines. Publish exact source/artifact hashes, CI, supported and unsupported operations, installation and recovery instructions.

Detailed existing gates: [qualification](https://github.com/Herbertofury/Sims4Foundry/blob/c8df9eb972f8f092be9018d5f58eb7ccacd7e260/tooling/game-cli/docs/QUALIFICATION.md), [CAS/Build provider boundary](https://github.com/Herbertofury/Sims4Foundry/blob/c8df9eb972f8f092be9018d5f58eb7ccacd7e260/tooling/game-cli/docs/UI_ADAPTER.md), and [consumer handoff](https://github.com/Herbertofury/Sims4Foundry/blob/c8df9eb972f8f092be9018d5f58eb7ccacd7e260/tooling/game-cli/docs/CONSUMER_HANDOFF.md). Reconcile newer commits before acting.
