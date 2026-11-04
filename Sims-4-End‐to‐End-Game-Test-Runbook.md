# Sims 4 end-to-end game test runbook

Read this before testing Apex or another mod. **Status, November 4, 2026:** the historical Modernize/Apex route has limited real-game evidence. The independent Foundry route is fixture-tested, not yet live-qualified. Follow the [owner checklist](Owner-Requirements-Checklist), [Apex checklist](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/Apex-Owner-Requirements-Checklist), and [external CAS checklist](https://github.com/Herbertofury/TD1-Occult-Hybrid-Apex/wiki/External-CAS-Owner-Checklist).

## 1. Establish the starting state

1. Read current task instructions and identify the one owner of the game and profile. Do not overwrite another worker's session or assume a closed chat means its process stopped.
2. Identify the current game, selected Sim and scenario using the available test method. Record the game build, mod version and evidence needed for that specific test. Gather profile, save and process details when the chosen action actually requires them; do not make a match to an unrelated older session a prerequisite for an ordinary current-session test. Keep private identifiers and user data off the public wiki.
3. Check for a pending launch, dialog, CAS accept, save, exit, profile move or restoration. Reconcile receipts and observe before acting. Never repeat an uncertain mutation or reuse an old journal with a different marker, process lifetime, profile or save.
4. A different current session does not by itself block testing. Where the existing method supports the current authorized game, establish fresh current-session context and run the requested test without forcing a profile swap. Use a disposable profile or save copy when the specific test or its tools require one, or when needed to protect data. Keep historical restoration records separate: never apply an old restore to a different profile or overwrite newer data. Use fresh run IDs and output files.
5. Choose the route: [historical Modernize/Apex instructions](https://github.com/Herbertofury/Sims4Foundry/blob/ff89a735d932542a5647ce19352ec0404fb693d9/tooling/game-cli/docs/CONSUMER_HANDOFF.md#reuse-modernizes-existing-game-methods) describe an Apex-dependent route. The [independent Foundry launcher](https://github.com/Herbertofury/Sims4Foundry/blob/70a6bee0208307666727c93f72509ee4c0c75637/tooling/game-cli/docs/TEST_PROFILE_AND_LAUNCH.md) is a separate fixture-tested implementation; it is not yet a qualified replacement.

## 2. Launch and verify readiness

1. Check the current Modernize launcher and state. Its historical one-shot invocation was:
   
       python tools/apex_cli.py launch --state STATE --game-root GAME_ROOT --execute --elevate-permission-once

   It used Windows UI Automation to invoke the exact EA permission dialog, not general Computer Use. Windows UAC and access approvals are separate; do not bypass a denied permission or act on a mismatched dialog.
2. Dispatch once and retain the handoff, process identity, dialog outcome and capture. If the response is lost or launch uncertain, observe and reconcile rather than dispatching again. If EA runs elevated and cannot be reached, establish the actual process and verified recovery outcome before any new launch.
3. Wait for the correct process and menu, then verify selected profile, save and household. A visible process or window is not proof of a loaded household or CAS. Use pinned background WGC/FFmpeg capture, retaining the capture identity and loss counters.
4. For independent Foundry, the linked test-profile/launcher guide lists required executable and launcher hashes, EA log, activation session, one-shot handoff, observe, guarded consent, and proven-not-dispatched recovery. A successful or uncertain handoff currently blocks restoration until independently reconciled. This route is not yet real-game qualified.

## 3. Enter the game and run each test

The historical [command reference](https://github.com/Herbertofury/Sims4Foundry/blob/ff89a735d932542a5647ce19352ec0404fb693d9/tooling/game-cli/docs/CONSUMER_HANDOFF.md#reuse-modernizes-existing-game-methods) includes wait, probe, game resume, game cas, cas status, cas panel, cas outfit, cas result, game shutdown and game exit. Use exact verified current state, selected Sim and fresh outputs. Background input and semantic CAS use the Apex bridge/UI owner; these are not neutral Foundry APIs. Do not install competing CAS UI overrides.

- CAS: verify selected Sim/form and catalog; choose item and swatch, change category/outfit, test drag, scroll, text, favorites, size/column sliders, accept and cancel. Read back actual UI/state and separately reopen and reload. For Apex test each named occult and form, powers, needs, fairy/werewolf paint, mermaid tail, deleted dark form, updated Dynamic CAS features, history, recovery and unrelated Sim preservation in the owner checklist.
- Live: enter the intended household; identify the exact actor and interaction occurrence; start and cancel interactions separately, verify outcomes and effects, then test autonomy, time, pause/resume, travel, transitions and save/reload. A queue receipt or tuning ID alone is not proof of completion. Neutral Live control remains uninstalled source/fixture work.
- Build/Buy: verify mode and lot; purchase and place a catalog object, move, rotate, change swatch, undo/redo, sell/delete, and read back funds and object identity after reload. Include invalid placement, cancel and interruption. Direct create/destroy fixtures do not prove purchase/sale or undo.
- External CAS and Tray: open an authorized real Sim with morphs, skin, hair, clothing and CC; compare the same Sim against the game and installed manager/Tray Importer; play a real pose, edit the intended form, accept/cancel, save and reload. Verify missing or ambiguous assets, thumbnails, favorites, outfits and round trips. Do not publish private saves or creator/game assets.
- Apex performance: match game build, hardware, settings, save copy and scenario. Capture base game and current Apex, reintroduce one component at a time, and retain complete frametime, input/scroll latency, load, CPU/GPU, memory and correctness evidence. Repeat cold/warm and stress cases. Repair or roll back each reproducible regression before adding another. Dropped/incomplete captures are invalid.

### Historical command sequence (Apex-dependent)

These are source-backed templates, not automatically safe commands. Bind CURRENT_VERIFIED_STATE to the current owned session, EXACT_SIM_ID to the selected Sim, and every NEW_* output to a fresh file. Check each result and receipt before the next step. Do not run against the unresolved 2026-11-04 session until its launch/recovery outcome is established.

```text
python tools/apex_cli.py wait --state "CURRENT_VERIFIED_STATE" --seconds 30
python tools/apex_cli.py probe --state "CURRENT_VERIFIED_STATE" --output "NEW_EXTERNAL_PROOF.json"
python tools/apex_cli.py game resume --state "CURRENT_VERIFIED_STATE" --background --output "NEW_RESUME_PROOF.json"
python tools/apex_cli.py game cas --state "CURRENT_VERIFIED_STATE" --sim-id "EXACT_SIM_ID" --value full --seconds 45 --output "NEW_ENTRY_PROOF.json"
python -X utf8 tools/apex_cli.py cas status --state "CURRENT_VERIFIED_STATE" --sim-id "EXACT_SIM_ID" --output "NEW_CAS_STATUS.json"
python -X utf8 tools/apex_cli.py cas panel --panel skin_details --state "CURRENT_VERIFIED_STATE" --sim-id "EXACT_SIM_ID"
python -X utf8 tools/apex_cli.py cas outfit --category 0 --index 1 --state "CURRENT_VERIFIED_STATE" --sim-id "EXACT_SIM_ID"
python -X utf8 tools/apex_cli.py cas result --request-id "RETURNED_REQUEST_ID" --state "CURRENT_VERIFIED_STATE" --sim-id "EXACT_SIM_ID" --output "NEW_RESULT.json"
```

A panel or outfit request is not itself proof of a visible change; verify later readback. Choose exactly one intended exit policy, after completing the applicable test and reconciliation:

```text
python tools/apex_cli.py game shutdown --state "CURRENT_VERIFIED_STATE" --background --output "NEW_SAVE_EXIT_PROOF.json"
python tools/apex_cli.py game exit --state "CURRENT_VERIFIED_STATE" --background --sim-id "EXACT_SIM_ID" --household-id "EXACT_HOUSEHOLD_ID" --save-guid "EXACT_SAVE_GUID" --output "NEW_UNSAVED_EXIT_PROOF.json"
```

The first is save-and-exit; the second is unsaved exit with exact household/save binding. Neither proves reload by itself. Independent Foundry commands and their current incomplete live qualification are documented in the linked profile/launch guide, not interchangeable with these templates.

## 4. Exit, restore, repeat

1. Explicitly select save-and-exit or unsaved exit. In the historical route, game shutdown is save-and-exit; game exit is a distinct unsaved path requiring exact Sim, household and save GUID. A game quit request only opens a menu. See the command reference above.
2. Verify the chosen confirmation, expected save outcome and termination of the exact process lifetime. Reopen the exact save to confirm persistence, or confirm discard left it unchanged. A save write or disappearing window is not enough.
3. Retire test artifacts and restore the original profile only when exact session and receipts establish safety. See [test-mod retirement and recovery](https://github.com/Herbertofury/Sims4Foundry/blob/259df99cf006fd9d4aba85e77c08cccac99ca9c1/tooling/game-cli/docs/TEST_MODS.md) and the profile/launch guide. Preserve evidence and test profile; do not replay uncertain actions.
4. Start the next run with a fresh run ID, outputs, checked build/mod hashes and valid session evidence. Repeat the same scenario with one controlled change and link public-safe evidence to the appropriate unchecked checklist item.

## 5. Coverage and completion

For every operation record: not implemented, fixture-tested, observed in game, or independently reverified; include the exact game and artifact versions, result, failures and evidence. Finish launch, entry, CAS, Live, Build, save, discard, reload, normal exit, interruption recovery and mod-update workflows in the actual game before calling Foundry complete. Independent startup/admission, game-facing ownership and outcome verification, full mode actions and successful-handoff recovery still need qualification. The historical evidence includes a Human CAS handshake, a scoped Fairy edit/return, and normal exits; it does not establish every control or the present installation.
