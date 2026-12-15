# 2026-12-15 - Hermes: teknium1 salvages contributor PRs into his own PR, keeping our commit and authorship

**Harness:** NousResearch/hermes-agent
**Our PR:** https://github.com/NousResearch/hermes-agent/pull/160689 (fix(gateway): keep built-in toolsets that share an MCP server key), opened 2026-11-27 07:27Z
**Salvage PR:** https://github.com/NousResearch/hermes-agent/pull/160876 by teknium1, opened 2026-11-27 19:14Z, open at time of writing (fixes #160675)

## What happened

About 12 hours after our PR went up, teknium1 opened #160876 as a "salvage" of #160689.
He kept our commit `9b79bda4` as-is (author still cestercian), added one commit of his own (`chore: map contributor email for Cestercian`), rewrote the PR body around user-visible outcome, and added a live A/B: a real `hermes chat -q` with a disabled `mcp_servers.memory` entry offers 17 tools without `memory` on main and 18 with it on the salvage branch.
Our original PR stays open. We only noticed on 2026-12-14 and left a short note saying it was carried over and he can close ours.

## Fix pattern (kept from ours)

- `gateway/session_policy_refresh.py::_mcp_servers` used to subtract every `mcp_servers` key from session toolsets, enabled or not, then add back only enabled ones. A built-in or plugin toolset with the same name (e.g. `memory`) was dropped and never restored.
- Fix: subtract only toolsets the server actually owns: its key when the key is not a built-in/plugin toolset, else its `mcp-<key>` form.
- One invariant test in `tests/gateway/test_session_policy_mcp_builtin_name.py`.

## Takeaway

- Hermes merge path for outside fixes is often "salvage": the maintainer re-opens the work under his own PR so he controls the branch, body and extra verification. Credit survives through commit authorship plus a contributor email mapping commit, so a merged salvage still counts as our commit on main.
- Don't treat a salvage as a lost PR and don't open a competing one. Watch the salvage PR (not ours) for merge, and offer to close ours once it lands or when asked.
- Sweeps should search for `salvage #<our PR>` / maintainer cross-links on open Hermes PRs, or a salvage can sit unnoticed for weeks like this one (Nov 27 to Dec 14).
- What the maintainer added is the bar: a user-visible outcome line and a live before/after run of the real CLI, not just unit tests. Include that up front next time.
