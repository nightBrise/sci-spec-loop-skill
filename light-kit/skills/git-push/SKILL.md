---
name: git-push
description: Use when about to push commits to a remote in any git repository — commits pending changes first, runs the pre-push evidence, verifies the remote state and the push identity, pushes, and verifies the result
---

# Git Push

> **Your project's existing push/branch rules take precedence.**

This is guidance, not a script. It owns the push procedure and the pre-push
identity confirmation. It commits nothing on its own — `git-commit` owns
committing — and does not merge a behind-remote (it hands that decision to the
user). It works with any git remote (GitHub or otherwise).

## Inputs

- The current branch and its remote. No upstream yet → push with `-u`. Nothing
  ahead of the upstream → say so and stop.
- The project's push/branch rules, detected from the repository's own `AGENTS.md`
  (or equivalent). Follow them where present.
- Optional arguments: a remote or branch override.

**Mode.** Interactive — the identity gate asks only on an anomaly. Unattended —
no confirmation; an identity mismatch or an unconfirmed remote host stops the
push and is reported.

## Workflow

1. **Commit and fold.** If `git status --short` shows changes, run `git-commit`
   first, then fold WIP checkpoints on a never-pushed line. A declined or failed
   commit stops here.
2. **The stand-alone check.** Read the outgoing range
   (`git log <remote>/<branch>..HEAD`) and check each commit on its own: green
   and independently acceptable (a complete concern, not a half-finished
   checkpoint). A commit that fails goes back to `git-commit`; never push it
   as-is.
3. **Evidence.** Run the project's checks for the outgoing change — its test
   suite, lint, build, whatever the project defines (its `AGENTS.md`, CI config,
   or Makefile/package scripts). If the project defines none, run the obvious
   build/test for the touched surface. A failing or unrunnable required check
   stops the push. Report what actually ran; prose is not evidence.
4. **Remote state.** `git fetch <remote>`, then compare ahead/behind. Behind →
   stop and propose merging the upstream branch into this one; never rebase,
   never force.
5. **Identity — the last gate.** Show together: the commits to be pushed
   (`git log <remote>/<branch>..HEAD` with author and summary), the authentication
   identity (`ssh -T git@<host>`; GitHub answers `Hi <login>!`; for other hosts
   the remote URL and key fingerprint), and the remote URL with its host alias.
   Ask only on an anomaly: a commit author differing from the authentication
   identity, or a remote host not yet confirmed this session. The user decides; a
   clean match proceeds and the identity goes into the report.
6. **Push.** `git push <remote> <branch>`, with `-u` when the branch has no
   upstream. Never force, never bypass hooks.
7. **Verify.** `git status -sb` (up to date with the upstream) and
   `git log <remote>/<branch> -1 --format='%h %an <%ae> %s'`; report the pushed
   range, the authentication identity, and the authors.

## Red lines

Never force-push, never rebase a shared line, never bypass hooks. A behind-remote
stop hands the decision to the user (merge or otherwise), not to an automatic
rebase.