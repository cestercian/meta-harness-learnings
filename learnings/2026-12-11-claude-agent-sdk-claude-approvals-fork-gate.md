# 2026-12-11: Claude Agent SDK gates fork PRs behind Claude Approvals (maintainer must trigger a rerun)

**Harness:** anthropics/claude-agent-sdk-python
**Source:** https://github.com/anthropics/claude-agent-sdk-python/pull/1259 (our PR, open since 2026-09-10), `claude-approvals[bot]` comment and failing `Claude Approvals` check first seen 2026-12-10 04:43Z

## CI / contrib gotcha

A new required check, `Claude Approvals`, now sits on PRs. On a fork PR it fails immediately and starts none of its classifiers (`claude/code_review`, `internal/malicious_code`, `internal/risk`) because it cannot confirm that an account with write access pushed the head commit. The bot says plainly: **a new push does not help**.

The only way through is for someone with write access to read the change and comment exactly `@claude approvals rerun <full head sha>` with nothing else in the comment. The rerun is pinned to that SHA, so any later push from us needs a fresh maintainer rerun. The bot also warns that the classifiers may read text the author can still edit (the PR description), so expect maintainers to be wary of descriptions that change after the rerun.

The summary marker on #1259 shows `humans_required=2`, so after the classifiers pass the PR still needs two human approvers.

## What changes for us

- Do not push "to retrigger CI" on anthropics SDK PRs. It changes nothing and resets the SHA the rerun is pinned to.
- Get the branch final first (rebased, tests green locally), then ask a maintainer once for the rerun on that exact SHA. A short ping that names the SHA is easier for them than a generic "any update?".
- Freeze the PR description once you ask for the rerun.
- Same shape as Omnigent's SHA-pinned `Maintainer Approval` (2026-11-18 note) and NeMo's `/ok to test <sha>`: outside contributors can't start trusted CI, and every push after a maintainer action costs another maintainer action. Batch fixes into one push.

## Status

#1259 (fail closed when `sandbox.enabled` is set without `failIfUnavailable`, matching TS SDK 0.2.91) still has no reviews after pings on 2026-10-22 and 2026-11-17. The one outside PR merged recently, #1388, landed on 2026-12-05.
