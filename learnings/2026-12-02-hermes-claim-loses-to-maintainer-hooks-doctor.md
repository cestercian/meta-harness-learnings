# 2026-12-02 - Hermes: a claim comment doesn't hold a fresh issue; maintainer fixed hooks doctor in 13h

**Harness:** NousResearch/hermes-agent
**Issue:** https://github.com/NousResearch/hermes-agent/issues/162259 (opened by justemu 2026-12-01 06:50Z)
**Maintainer fix:** https://github.com/NousResearch/hermes-agent/pull/162587 by teknium1, opened 2026-12-01 19:42Z, open at time of writing

## What happened

We posted "I'd like to take a stab at this" 12 minutes after the issue opened (07:02Z) but had no PR up.
About 12.5 hours later teknium1 opened #162587 himself, said it was verified against the reporter's exact repro, and the argus-nous bot cross-linked it on the issue.
Our claim bought nothing.

## Fix pattern (from #162587)

- Bug: `hermes hooks doctor` ran each shell hook as a smoke test but never looked at the exit code.
  A hook that crashed (exit 1, traceback on stderr) still rendered as "ran clean", and the summary said all hooks were healthy.
  The reporter had 141 silent `pre_llm_call` failures over six weeks (shebang `env python3` resolved to the bundled venv without PyYAML).
- Fix: `hooks doctor` and `hooks test` treat a nonzero exit or signal death as a failure, show the exit code plus the last stderr line, and count it in the summary.
- The diagnostic reuses the runtime's own rule: exit 2 on a blocking event is a legitimate "block", not a crash. A health check that invents its own success rule drifts from what the runtime does.
- Touched only `hermes_cli/hooks.py` and `tests/hermes_cli/test_hooks_cli.py`.

## Takeaway

- Hermes posture: well-reproduced, small CLI bugs filed on main get picked up by the core maintainer the same day. On Hermes, a claim without a PR inside a few hours is worthless.
  Either ship a verified PR fast (same session as the claim) or don't claim and spend the time on older issues nobody has touched.
- Watch for argus-nous: it auto-comments "#NNN aims to fix this" when any PR links an issue. Check the issue for that marker before starting work.
- General harness lesson: doctor/healthcheck commands must judge results with the same predicate the runtime uses (exit codes, blocking semantics), or they report green while the real path fails.
