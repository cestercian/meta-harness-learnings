# 2026-12-22 - OpenCode: undo pending prompts at the TUI boundary, and wait after interrupt before staging revert

**Harness:** anomalyco/opencode
**Issue:** https://github.com/anomalyco/opencode/issues/39736 (tui: undo fails for admitted message after interrupt), closed 2026-12-21 as completed in v2.6.6
**Our closed PR:** https://github.com/anomalyco/opencode/pull/49636 (fix(core): undo admitted messages after interrupt), closed 2026-10-10
**Upstream fix:** https://github.com/anomalyco/opencode/pull/47343 (commit `b78c2ea7b4`, merged 2026-09-04 to `v2`)

## What happened

On 2026-12-21, `neriousy` closed `#39736` as completed in `v2.6.6`, pointing to `b78c2ea7b4` (`fix(tui): undo pending prompts and active sessions (#47343)`).
Earlier, `kitlangton` had rejected `#39743` because handling admitted-but-unpromoted undo in the server broadened the event and API surface more than they wanted.
Our own `#49636` (claimed 2026-09-17) also went down the core revert-planner path and was later closed after the V2 promote.

What actually shipped in `b78c2ea7b4` is a 15-line change in `packages/tui/src/routes/session/index.tsx` with zero core or API changes:

- If `pendingDeliveries().has(message.id)`, call `mutatePending("cancel", message.id)` to cancel the undelivered inbox item without interrupting the active response and without calling `session.revert.stage`.
- Otherwise (already promoted into session history), call `session.interrupt`, await `session.wait`, and only then call `session.revert.stage`.
- Capture `target = prompt()` up front and restore the composer text only after the cancel or revert resolves.

## Takeaway

- **Split pending vs. committed undo at the UI boundary.** When a TUI displays an optimistic/admitted prompt alongside committed history, don't expand the server's revert planner or event schema to undo pre-history items. Branch at the action handler: pending item -> cancel via the inbox API; committed item -> revert history.
- **Interrupt ack is not idle.** Calling `revert.stage` right after `interrupt` races with in-flight cleanup; await `session.wait()` between `interrupt` and `revert.stage`.
- **Check recent commits on the target file before claiming older issues.** `#47343` merged on 2026-09-04 — almost two weeks before our 2026-09-17 claim on `#39736` — without closing the issue, which is also why `opencodejr[bot]` couldn't reproduce it on 2026-10-28.
