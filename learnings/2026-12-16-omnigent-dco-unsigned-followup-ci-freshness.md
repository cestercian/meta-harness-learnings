# 2026-12-16 - Omnigent: one unsigned follow-up commit turns DCO red, and green CI expires after 24h

**Harness:** omnigent-ai/omnigent
**Our PR:** https://github.com/omnigent-ai/omnigent/pull/8312 (Archive inactive sessions after a retention period), open

## What happened

At head `5c5f4c0a` (merge of upstream/main, 2026-12-16 03:41Z) the PR shows `DCO: ACTION_REQUIRED` next to the usual `Maintainer Approval: FAILURE`.
The PR has 11 commits and 8 have no `Signed-off-by`. Seven of those are merge commits (`upstream/main` syncs), which the DCO app does not check.
The one that counts is `6d816f66 regenerate openapi.json` (2026-12-14), a single-parent commit pushed by a cloud-agent follow-up without `-s`.
The later trim commit `be58abf8` and the latest merge are signed, but DCO looks at every commit in the PR, so one unsigned commit keeps it red.

## Repo rules worth knowing (CONTRIBUTING.md)

- DCO since 2026-07 (#3252): every commit needs `Signed-off-by`, and the doc asks for a real name, not a pseudonym. Our commits sign as `Cestercian <yashafaid@gmail.com>`; no maintainer has raised it so far.
- CI freshness since 2026-10-30 (#12243): passing CI counts for 24 hours from each workflow's creation. `Merge Ready` shows the earliest expiry. `/rerun` keeps the original age, so after expiry you have to update the branch or push a new commit. DCO and skipped checks don't expire. A sweep every 15 minutes marks expired green statuses red.

## Takeaway

- Every follow-up brief for DCO repos (Omnigent, NAT, Sotto, NemoClaw) needs to say `git commit -s` on every non-merge commit, including generated-file commits like openapi regen. A merge commit signed by itself won't fix an earlier unsigned commit.
- Fixing a DCO miss after the fact means `git rebase --signoff` and a force-push. That needs Yash's go-ahead and also resets the SHA-pinned `Maintainer Approval`.
- On Omnigent, green CI is perishable: time a branch update for when a maintainer is about to look, not days before. Daily merge-main pushes keep it fresh but reset the approval gate every time.
