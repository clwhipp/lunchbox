---
name: lunchbox-worktree
description: Require per-session worktrees for Lunchbox repository edits.
---

# Lunchbox isolated-worktree workflow

Use this rule for every session that will modify, generate, format, or delete
files in the Lunchbox repository. It applies whether the work is done directly,
through a coding agent, or by multiple sessions sharing one Hermes profile.
Read-only inspection may use any clean checkout, but edits must stay isolated.

## Before editing

1. Read the repository's `AGENTS.md` and this skill. Treat these instructions as
   mandatory for all Lunchbox changes, including small fixes and documentation.
2. Identify the canonical Lunchbox repository and inspect its current branch,
   remotes, status, and existing worktrees. Never assume the primary checkout is
   safe to edit. Do not stash, reset, clean, switch branches, or otherwise disturb
   changes belonging to another session or the user.
3. Confirm `origin` is the expected repository. Fetch the current `main`, then
   compare `git ls-remote origin refs/heads/main` with `git rev-parse
   origin/main`. If the fetch or SHA comparison fails, stop and report the exact
   blocker rather than branching from stale code.
4. Create one unique task branch and a dedicated worktree from verified
   `origin/main`. Prefer a task-specific path outside the primary checkout, for
   example:

   ```bash
   git worktree add -b <task-branch> \
     "$HOME/.hermes/cache/scratch/lunchbox-<task-slug>" origin/main
   ```

   Choose a unique path and branch for this session. Before creation, check that
   neither is already in use; never attach two active sessions to the same
   branch. If the task must build on unmerged work, use that explicitly identified
   candidate as the base and document the dependency instead of silently using
   `main`.
5. Verify the new worktree is at the expected base commit and has an empty
   `git status --porcelain`. Perform all edits, generators, formatters, and
   validation commands that modify repository files inside this worktree only.

## Work across sessions

- Give each concurrent editing session its own worktree and branch, even when
  sessions use the same profile or repository checkout. Coordinate dependencies
  explicitly; a shared profile is not an isolation boundary.
- If sessions need to combine changes, integrate them deliberately after each
  session has finished, using reviewed commits or patches. Do not copy files
  blindly over another session's worktree or merge moving, unreviewed changes.
- Do not make generated outputs, caches, virtual environments, Docker volumes,
  or local runtime state shared between sessions unless the task's documented
  test procedure explicitly requires it and guarantees isolation.
- Never copy `.env`, credentials, local databases, or other private runtime data
  into a worktree, commit, log, or test fixture. Git worktrees share repository
  object storage and refs; they isolate working directories, not credentials,
  processes, containers, or external services.

## Finish and report

1. Review `git diff --check`, the complete diff, changed-file list, and worktree
   status. Run the task-relevant checks documented in the repository; report
   skipped or unavailable checks accurately.
2. Keep changes on the task branch. Do not merge, push, publish a PR, or remove a
   worktree unless that action is authorized. Do not clean up a worktree with
   uncommitted work. Before removing a completed worktree, verify its changes
   have been safely preserved and the exact worktree path is the one intended.
3. Report the branch, worktree path, base commit, validation results, and any
   remaining uncommitted changes or blockers.
