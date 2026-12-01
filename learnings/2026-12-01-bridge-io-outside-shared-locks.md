# Bridge: keep Git, filesystem and socket I/O out of shared locks (#1249, #1248)

Date: 2026-12-01
Repo: https://github.com/Atharva-Kanherkar/bridge-harness

Two of our P1 audit issues closed on 2026-11-30, both fixed by AyushRajSinghParihar and merged by Atharva-Kanherkar. Same lesson in both: a harness daemon stalls when slow external I/O runs while it holds a lock that everything else needs.

## #1249 closes #545: Git scans and worktree cleanup outside the SQLite mutex

- Worker adoption used to run `git status`, `rev-list`, `worktree remove`, `branch -d` and `Path::exists()` while holding the shared `Mutex<Connection>`. One slow repo froze every other DB caller.
- Fix pattern: split each operation into three phases, **DB only -> Git/FS only -> DB only**:
  - launch binding: `capture_launch_snapshot` (Git) then `record_binding_with_snapshot` (DB). Isolated workers only need `head_commit` + `current_branch`, not a full `--untracked-files=all --numstat` scan whose result was thrown away.
  - settlement: `settle_plan_db` -> `execute_worktree_release` -> `record_worktree_release`.
  - scratch branch: `delete_worker_branch` (Git) then `record_branch_release` (DB).
- Unlocked cleanup still needs a claim: re-verify the worker under the lock, claim it with a `STATE_SETTLING` compare-and-set, do the removal unlocked, and roll back with `release_claim` if Git refuses. Without the CAS, two collectors can race the same worktree.
- Every Git call goes through one deadline wrapper (30s, 16 MiB stdout cap), including `merge --no-ff`, `merge --abort` and `merge-base --is-ancestor`. Untracked-file inspection is capped at 16 MiB too.
- A static guard test fails if any production line in `git.rs` calls `.output()` or `.status()` directly. That turns "always use the deadline wrapper" into a structural rule instead of a review comment.

## #1248 closes #546: bounded daemon socket writes, mutex-free close

- A client that stops reading filled the socket buffer, a write blocked forever while holding the writer mutex, and teardown also needed that mutex. So shutdown hung on one slow client.
- Fix pattern:
  - absolute per-frame write deadline (`DEFAULT_WRITE_TIMEOUT = 10s`) built from short `SO_SNDTIMEO` slices (<= 200ms), with the active timeout cached to skip per-write `setsockopt`.
  - keep a cloned `control` stream and a `closed: AtomicBool` outside the writer mutex, so `close()` calls `shutdown(Both)` and interrupts a blocked write without taking the lock.
  - a failed notification write marks the connection closed and frees its slot right away.
  - same treatment for the WebSocket transport; it also removed a `WouldBlock => Ok(())` arm that silently swallowed send timeouts.

## Takeaways for any harness

1. Audit what runs under each shared lock. Git, filesystem and network calls do not belong there; split into DB / IO / DB phases with a CAS claim and a rollback path.
2. Teardown must never need a lock that a blocked writer can hold. Keep a side channel (cloned fd + atomic flag) to kill the connection.
3. Enforce "every subprocess has a deadline" with a grep-style test, not reviewer memory.
4. Check `WouldBlock` handling: treating it as success hides timeouts.
