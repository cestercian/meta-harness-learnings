# Comparison snapshot (2026-09)

| Dimension | OpenClaw | Prime Agent | T3 Code | OrcaReplay | OrcaCode Review | Bridge |
| --- | --- | --- | --- | --- | --- | --- |
| Primary job | Always-on multi-channel assistant | Long-horizon coding/research agent | Control surface over agent CLIs | Capture & time-travel agent runs | Automated PR review | Native macOS control room for agent CLIs |
| Session model | Durable product sessions | Daemon + worker + IPython RLM | Server owns sessions; clients over WS | Recorded trajectory / fork points | Per-PR / per-push review runs | Task workspaces + durable chats |
| Tools | Channel + product tools | Programmatic tools via REPL | Delegates to provider CLIs | Intercepts / records tool+model I/O (+ origin, vision, agent structure, LangGraph nodes) | Review engine + gateway | Delegates to provider CLIs; approval UX; native usage menu (serving-model ledger); degraded replay carriers; loaded-only MCP context cost |
| Memory / skills | Product memory; ClawSweeper automation | Continual Harness (ρ,G,K,M) + `/refine` | Provider-native + orchestration | Replay artifacts | Rubric / policy in router | Project prefs / knowledge (product) |
| Multi-agent | Teams / channels | `rlm.spawn` children; one `list_agents` roster | Many providers, thread-per-branch | Fork onto other models | Cheap then strong model cascade | Side-by-side providers / fleet |
| UI / control | Product UX + bots | Agents View / ACP | Web, desktop, mobile | CLI (`orca record` …) | GitHub Action + console | Native macOS (usage menu, panes) |
| Contrib posture | PRs + ClawSweeper (prove-on-main / after-fix; liveness + separate progress deadline; negative-control proof) | Discussions first; vouched + ENG/RES Linear | Active triage (`accepted`); UI needs before/after evidence (Macroscope≠merge); **disclose model+harness** or stale PRs get cleaned up; aging PRs land as maintainer takeovers with credit; we are vouched (feature lane ≤3 since 2026-11-18) | Fail-loud flags/scrub; vision + agent-structure capture | Fail-closed merge gates; one authoritative run for reactions/clean verdicts | Active; near-daily Release Please releases; topology ≠ credential policy (fail closed) |

Update this table when a contribution proves a cell wrong.

## Also in orbit (2026-09-17)

- **NeMo Agent Toolkit** — NVIDIA multi-agent toolkit (retries, tools, LangChain/ADK adapters; DCO needs author email == sign-off email; external CI via `/ok to test <sha>`, land via `/merge`; #2226 merged). Detail: `harnesses/nemo-agent-toolkit.md`.
- **OpenCode** — anomalyco/opencode coding agent (V1 PRs rejected after V2 promote; port to current `dev` (default branch, single-scope titles, anti-slop `lint:changed` in CI); Beta VS Code extension unmaintained; PRs >1 month with <2 positive reactions auto-closed; maintainer batch fixes skip issues with a live contributor PR). Detail: `harnesses/opencode.md`.
- **NemoClaw** — NVIDIA agents-in-OpenShell (5 open PR cap; fresh local OpenClaw defaults to direct tool disclosure via `#12968`; policy-remove verify via replay `#12983`; aging PRs land as maintainer replays with co-author credit; backup restore scopes by `.sandbox` marker; CA bundle must not be group-writable; selective backup audit superseded by `#12340` complete capture; since 2026-11-16 pre-V1 "Classic" PRs are closed unmerged, `#12342`). Detail: `harnesses/nemoclaw.md`.
- **Omnigent** — omnigent-ai/omnigent (Codex-native probe homes; refresh credential symlinks each probe; repro agent + `omni-resolve-agent` auto-close PRs whose linked issue was already fixed; `Maintainer Approval` check is pinned to the head SHA, so any contributor push after approval resets it; DCO on every non-merge commit; green CI expires after 24h). Detail: `harnesses/omnigent.md`.
- **Claude Agent SDK** — anthropics/claude-agent-sdk-python (since 2026-12-10 the `Claude Approvals` check blocks fork PRs until a write-access maintainer comments `@claude approvals rerun <sha>`; pushes don't retrigger it and reset the pinned SHA; 2 human approvers; our `#1259` open). Detail: `learnings/2026-12-11-claude-agent-sdk-claude-approvals-fork-gate.md`.
- **Hermes Agent** — NousResearch/hermes-agent (custom OpenAI-compat thinking wire; uv lock checks pin lockfile registries; maintainer salvages outside PRs keeping commit authorship). Detail: `harnesses/hermes-agent.md`.
- **JevHarness** — TianyuCodings/JevHarness (Windows-portable file locks for JevClient import; `#2` open).
- **foreman** — VisionForge-OU/foreman (skill changelog reviewer identity; `#24` open).
- **ATLAS** — inferstep/ATLAS (adaptive test-time learning / eval driver; absolutize suite roots before Docker grader mounts; `#276` merged).
- **mcp-memory-service** — doobidoo/mcp-memory-service (agent memory MCP; `MCP_LOCALE` must win over harvest aliases; do not freeze locale behind import-time caches; `#1382` merged).
- **HiveGate** — hivegate-ai/hivegate (Agno-based agent runtime; docs hygiene on env defaults; `#76` open).
- **Sotto** — getsotto/sotto (secrets TUI; DCO `Signed-off-by` on every commit; `#473`/`#474`/`#493` merged; maintainer mutation-checks regression tests and prefers regular-file blockers over permission bits; rebase after `#516` `notice.message` drift even when GitHub says mergeable).
- **Autohand code-cli** — autohandai/code-cli (terminal coding agent; custom-provider `/models` check now warn-and-confirm for unlisted router aliases, still fails closed on auth/connectivity; `#676` merged). Detail: `learnings/2026-10-29-autohand-custom-provider-models-list-advisory.md`.
