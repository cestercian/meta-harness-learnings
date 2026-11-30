# 2026-11-30: OpenCode maintainer MCP batch fixes skip issues with a live contributor PR

**Harness:** anomalyco/opencode
**Issue:** https://github.com/anomalyco/opencode/issues/50036 (trailing-slash issuer mismatch in MCP OAuth discovery)
**Our PR:** https://github.com/anomalyco/opencode/pull/50046 (opened 2026-09-19, auto-closed by Automated PR Cleanup 2026-10-19, never linked the issue)
**Fix that landed:** https://github.com/anomalyco/opencode/pull/66636 by neriousy, merged 2026-11-27 (+647/-55, 15 files), a batch of MCP robustness fixes closing 11 issues including #50036

## Posture change

The batch PR body says it "skipped the ones with an open contributor PR so we don't duplicate", and also skipped one issue marked "claimed".
So in-house sweeps route around live contributor work. Our #50046 had already been auto-closed (no linked issue, under 2 positive reactions, over a month old), so #50036 was fair game and the fix went in-house.

Practical rules:
- Link the issue at open time (`Fixes #N`) so the PR counts as the contributor PR for that issue.
- Keep the PR alive past the 1-month cleanup window (reactions, a revive comment with a reason) if we still want the credit.
- A visible claim on the issue also seems to hold it off a sweep.

## Fix pattern (trailing-slash issuer)

- Accept an issuer that differs only by a trailing slash from the AS URL it was discovered at. The SDK forgave the slash in only one direction.
- On retry, skip the SDK validation but pin the issuer to exactly the value the failed check reported, so any other mismatch still fails. Narrower than blanket normalization of both sides (our #50046 approach).

## Takeaway

For busy harness repos with maintainer sweeps, a closed or orphaned PR is invisible. Link the issue, keep the PR open and current, or expect the fix to land without us.
