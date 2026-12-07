# 2026-12-07 - Bridge: one harness lifecycle contract, failover asks prepare first; Hermes: a zero-byte db is a stub

**Harnesses:** Atharva-Kanherkar/bridge-harness, NousResearch/hermes-agent

## Bridge: lifecycle contract + HostCapabilities (closes our #434)

- Issue: https://github.com/Atharva-Kanherkar/bridge-harness/issues/434 (opened by cestercian), closed as completed 2026-12-04 by AyushRajSinghParihar.
- Shipped in #1283 (merged 2026-12-02) and #1315 (merged 2026-12-03), both by AyushRajSinghParihar. Follow-ups named on the issue: #1337 (limits reported on a completed turn), #1338 (live turns through the send stage).

### What changed (#1283)

- Every harness gets one lifecycle with five stages: `prepare`, `start`, `send`, `resolve_outcome`, `cleanup`, plus a typed `HostCapabilities` it advertises (was an untyped string list).
- `HarnessAdapter` gained the stages as default methods, so OpenCode, Cursor, Grok and Pi compile and behave as before; Codex and Claude override natively.
- All seven `AdapterRegistry` launch verbs now run `launch(prepare(...))`. `prepare` starts no process and touches no provider session, so it can be asked of a candidate that never launches.
- Only the host can build a `PreparedLaunch` and it is not `Clone`: an adapter can refuse a launch but cannot widen write mode, sandbox, briefing policy or account.
- Turn end is typed: Codex reads `codexErrorInfo` (`usageLimitExceeded`, `serverOverloaded`), Claude reads its API error code (`rate_limit`, `overloaded`). Before this, failure classes were matched on the adapter id string and limits were parsed from prose in the live-turn loop. The wire protocol is unchanged.

### What changed (#1315)

- Failover (shipped in #1276) used to pick candidates from adapter descriptors only, so a candidate the launch gates would refuse (credential policy, narrower sandbox support, the adapter's own `prepare` refusal) got selected, the model switch committed, and the next turn failed at launch.
- Now each ranked candidate must have `HostCapabilities` covering the chat's sandbox mode and must pass `AdapterRegistry::prepare` for the chat start failover would make. A refusal drops it with a reason and the next one is asked. None left: the row pauses and names each refusal. Nothing starts at selection time.

### Takeaway

- Architecture pattern for multi-harness hosts: split "could you take this?" (side-effect-free `prepare`) from "go" (`launch`), and make the host the only party that can mint the launch token. Then failover, routing and policy checks all reuse the same gates instead of re-deriving them from descriptors.
- Classify turn outcomes from each provider's typed error codes inside its adapter, not from strings in a shared loop.
- Contribution posture: a well-scoped architecture issue from us got turned into two merged PRs plus a design doc (`docs/harness-lifecycle.md`) within weeks. Writing the issue with the failover use case spelled out is what made it land.

## Hermes: zero-byte kanban.db beside board.json (#160077 follow-up)

- PR: https://github.com/NousResearch/hermes-agent/pull/160077 (ours, for #160064), still open.
- kvnloo reported 2026-12-04 a field case our first fix missed: `boards/default/kanban.db` was a 0-byte file next to `board.json`. That passes `_dir_holds_board`, the read-only open raises `no such table: tasks`, every finished-card workspace was deferred as unknown, and their workspace volume hit 95%. They posted a red/green table across main, our head and an add-on commit.
- Our push 13318ea4 (2026-12-05, Co-authored-by kvnloo): `_sibling_board_db_files` skips a zero-byte db with no WAL content; a readable SQLite file without a `tasks` table is treated as an unused stub; a non-empty db that cannot be read still fails closed. The old unreadable-db test wrote an empty file (so it pinned the bug as "defer"); it now writes non-SQLite bytes, with new zero-byte and schemaless tests.

### Takeaway

- When a fail-closed test uses an empty file as its "unreadable" fixture, it can silently encode the bug. Use genuinely corrupt bytes for "unreadable" and test "empty" separately.
- "Holds no data" (0 bytes, no WAL, no table) is a stub, not unknown. Only real-but-unreadable state should block cleanup.
