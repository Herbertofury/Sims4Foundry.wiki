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
