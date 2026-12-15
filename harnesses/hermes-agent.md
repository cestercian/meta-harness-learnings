# Hermes Agent (NousResearch)

- **Repo:** https://github.com/NousResearch/hermes-agent
- **Role:** Agent product with desktop/web surfaces, custom model-provider plugins, and a `uv`-backed package-manager bridge (`pm/`).
- **Contribution posture (2026-09):** Active review from Enough1122-style probes; expect blockers that measure the wire and Windows CI, not only green Linux tests.

## Notes for contributors

- Custom / OpenAI-compat Claude routes (e.g. CometAPI → Bedrock): Opus 5.5 needs `thinking.type=adaptive` + `output_config.effort`, not top-level `reasoning_effort` → `thinking.type=enabled`. Mandatory-thinking ids omit disable instead of sending `thinking.disabled` (`#123108`).
- When sharing Anthropic adaptive helpers onto the OpenAI-compat path: gate early returns on a **non-empty** adaptive payload (haiku falls through to `reasoning_effort`); add every emitted key (`output_config`) to strip-retry sets; keep thinking-off floor/memoisation reachable.
- Lock verification: ambient `UV_DEFAULT_INDEX` / `UV_INDEX_URL` must not steal `uv lock --check`. Feed registries from `uv.lock` as `--index`; do not only `env.pop` (breaks mirror-only / air-gapped indexes). Windows fakes need `.bat` shims for `CreateProcess` (`#123116`).
- Desktop package.json: declare imports used by onboarding cards (e.g. `lucide-react`); avoid lockfile churn from regenerating on the wrong npm major (`#123053`).
- Kanban workspace cleanup: scanners must reuse the canonical board identity rule (`_dir_holds_board`: valid slug + `board.json`, as `list_boards` does) so reserved `boards/_archived/` and db-only stubs are skipped, while a real board with an unreadable db still fails closed (defers) (`#160077` for `#160064`).
- Shell hook diagnostics: `hooks doctor` / `hooks test` must fail a smoke run on nonzero exit or signal death, using the runtime's exit-2-on-blocking-event rule (teknium1's `#162587` for `#162259`).
- Posture (2026-12): teknium1 fixes fresh, well-reproduced CLI bugs himself within hours; a claim comment without a PR does not reserve an issue. Check for an argus-nous "aims to fix this" comment before starting.
- Kanban cleanup (`#160077`, ours, 2026-12-05 push `13318ea4`): a zero-byte `kanban.db` with no WAL, or a readable db with no `tasks` table, is a stub and cannot own a workspace; only a non-empty unreadable db fails closed. Reporter kvnloo brought a field repro plus add-on commit.
- Kanban cleanup overlap (2026-12-13): two older open PRs patch the same `_sibling_board_db_files` scan, `#149164` (willy92wins, for `#133739`: skip default board name + `sqlite_master` check for `tasks`) and `#159615` (jacky510: treat `no such table: tasks` as uninitialized). Ours is the only one using the `board.json` identity rule. Outside reviewer xiaopingli (no repo role, AI-assisted) swapped in main's `kanban_db_workspace.py` while keeping our tests (3 fail on real assertions), checked the merge with main via `git merge-tree` (4/4 pass) plus 15 related test files (286 pass), and said looks good. Still no maintainer review. When several PRs fight over one code path in Hermes, fail-without-fix proof plus an overlap map is what sets ours apart.

- Salvage posture (2026-12): teknium1 often re-opens an outside fix as his own "salvage" PR, keeping our commit and authorship and adding a contributor email mapping commit plus a live CLI A/B (`#160876` salvaging our `#160689` for `#160675`, 12h after we opened). Track the salvage PR for merge instead of ours, and lead PR bodies with a user-visible outcome and a real before/after run.

## See also

- `learnings/2026-09-28-hermes-wire-bridge-codex-openclaw-prove.md`
- `learnings/2026-09-30-bridge-dev-updater-mcp-locale-atlas.md`
- `learnings/2026-11-26-hermes-kanban-cleanup-board-identity-rule.md`
- `learnings/2026-12-02-hermes-claim-loses-to-maintainer-hooks-doctor.md`
- `learnings/2026-12-07-bridge-lifecycle-failover-hermes-zero-byte-stub.md`
