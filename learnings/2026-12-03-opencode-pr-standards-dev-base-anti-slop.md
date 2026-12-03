# 2026-12-03: OpenCode codifies PR standards (dev base, single-scope titles, anti-slop lint)

**Harness:** anomalyco/opencode
**Source:** https://github.com/anomalyco/opencode/commit/47fd6e92 (#67762, merged 2026-12-02), adds `.opencode/skills/pull-request/SKILL.md` and a "Pull Requests" section in `AGENTS.md`

## Contrib posture change

The PR rules that `.github/workflows/triage-pr-standards.yml` already enforced are now written down as an agent skill that AGENTS.md says to load before `gh pr create` / `gh pr edit`. What matters for us:

- **Base is `dev`.** The default branch is now `dev`, not `main`. Branch off `origin/dev` and target `dev`. The workflow notes that the linked-issue lookup only sees the default branch, so on any other base it falls back to scanning the body for `Closes #N`.
- **Title regex:** `^(feat|fix|docs|chore|refactor|test)\s*(\([a-zA-Z0-9-]+\))?\s*:`. One scope or none. `feat(app,desktop):` fails `needs:title` and also breaks the feat/docs/refactor exemption check.
- **Linked issue:** `fix`, `chore`, `test` need `Closes #N` / `Fixes #N` under `### Issue for this PR` (else `needs:issue`). `feat`, `docs`, `refactor` are exempt.
- **Template headings kept verbatim:** Issue for this PR, Type of change (at least one `[x]`), What does this PR do?, How did you verify your code works? (non-empty), Checklist (at least 2 `[x]`, checked by `check-compliance`). Keep the write-up brief, no AI walls of text.
- **Size:** one logical change. Over about 500 changed non-test lines across many files, or multiple features, and review automation closes it.
- **Branch name (guidance, not CI):** at most three hyphenated words, no slashes or type prefixes (`session-recovery`, not `feat/session-recovery`). Our `cursor/...` agent branches don't match; rename before pushing.

## CI gotcha

For GUI packages (`packages/app`, `packages/desktop`, `packages/gui-plugins`, `packages/plugin/src/gui`, `packages/ui`, `packages/session-ui`), CI's `typecheck` job runs `bun run lint:changed HEAD^1` and fails on **warn-level `anti-slop` oxlint rules** in any touched file. `bun run check` does not run it, so a green local check can still go red. Run `bun run lint:changed` locally, plus `bun run typecheck:tsc` (CI uses `tsc`, not `bun check`). Run tests from the package directory, never the repo root.

## Takeaway

Same direction as the auto-close and batch-sweep notes: OpenCode filters outside PRs on mechanical signals first. Before opening, check base `dev`, single-scope title, linked issue, all five template headings with boxes checked, short body, small diff, and `lint:changed` clean.
