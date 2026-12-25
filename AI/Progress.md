# Shared handoff

Initial state — design docs available. No implementation or device test claimed. Start T00.

| ID | Scope | Engineering | Desktop | PC VR |
|---|---|---|---|---|
| T00 | Boot | TODO | Pending | Pending |
| T01 | Interaction | TODO | Pending | Pending |
| T02 | Size puzzle | TODO | Pending | Pending |
| T03 | Snake and defeat | TODO | Pending | Pending |
| T04 | Mission | TODO | Pending | Pending |
| T05 | Save | TODO | Pending | Pending |
| T06 | Polish | TODO | Pending | Pending |

Engineering states — TODO, IN PROGRESS, BLOCKED, IMPLEMENTED, VERIFIED. VERIFIED requires relevant build and automated checks. Device states — Pending, Pass, Fail. A task is complete when engineering is VERIFIED and both device tests pass. Preserve previous results in the log when changes invalidate them.

## Append one entry per work session

- Task ID, date, tested revision or working tree, files changed
- Decisions and dependencies resolved
- Build command, automated tests, actual results and errors
- Human evidence by device, if supplied
- Remaining blockers, next runnable action and owner action if necessary

When the owner sends feedback, AI transcribes it here, adds a regression case and links the fix. Keep separate entries for untested and failed runs.
