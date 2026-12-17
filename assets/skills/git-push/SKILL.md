---
name: git-push
description: Use when about to push commits to a remote in any git repository — commits pending changes first, runs the pre-push evidence, verifies the remote state and the push identity, pushes, and verifies the result
---

# Git Push

This is guidance, not a script. It owns the push procedure and the pre-push
identity confirmation. Push rules and red lines are
`references/workflow/github-flow.md`'s; outgoing evidence is
`skills/pre-push-checks`'; merging and stack landing are
`skills/merge-stack`'.

## Inputs

- The current branch and its remote. No upstream yet → the branch is pushed
  with `-u`. Nothing ahead of the upstream → say so and stop.
- The repository profile, detected as `git-commit` detects it: from the
  repository's own `AGENTS.md` at the repo root and its history, never from
  the harness-global one.
- Optional arguments: a remote or branch override.

## Dependencies

- `git-commit` and `skills/pre-push-checks` are hard dependencies: this skill
  commits nothing on its own and selects no evidence on its own. Either
  missing → stop and say so.
- `references/workflow/github-flow.md` and `skills/merge-stack` are
  cross-references only; this skill's rules stand without them.

**Mode.** Interactive — the identity gate in step 5 asks only on an anomaly.
Unattended — no confirmation; an identity mismatch or an unconfirmed remote
host stops the push and is reported.

## Workflow

1. **Commit and fold.** If `git status --short` shows changes, run
   `git-commit` first. Then have `git-commit` fold WIP checkpoints on a
   never-pushed line (its Collapse step). A declined or failed commit stops
   here.
2. **The stand-alone check.** Read the outgoing range
   (`git log <remote>/<branch>..HEAD`) and check each commit on its own:
   green, and independently acceptable — a complete slice, a review
   follow-up, a record. A commit that fails goes back to `git-commit`; never
   push it as-is.
3. **Evidence.** Run `skills/pre-push-checks` and take its report. A failing
   or unrunnable required check stops the push.
4. **Remote state.** `git fetch <remote>`, then compare ahead/behind. Behind
   → stop and propose merging the upstream branch into this one; never
   rebase, never force.
5. **Identity — the last gate.** Show together: the commits to be pushed
   (`git log <remote>/<branch>..HEAD` with author and summary), the
   authentication identity (`ssh -T git@<host alias>`; GitHub answers
   `Hi <login>!`; for other hosts, the remote URL and the key fingerprint),
   and the remote URL with its host alias. Confirmation is asked only on an
   anomaly: a commit author that differs from the authentication identity, or
   a remote host not yet confirmed this session. The user decides; a clean
   match proceeds and the identity goes into the report.
6. **Push.** `git push <remote> <branch>`, with `-u` when the branch has no
   upstream. Never force, never bypass hooks.
7. **Verify.** `git status -sb` (up to date with the upstream) and
   `git log <remote>/<branch> -1 --format='%h %an <%ae> %s'`; report the
   pushed range, the authentication identity, and the authors.

## Collaboration

- **`git-commit`:** owns committing; this skill calls it first and never
  commits on its own.
- **`skills/pre-push-checks`:** owns the outgoing check selection and the
  evidence report; this skill invokes it and owns the push itself.
- **`references/workflow/github-flow.md`:** owns push rules — the push gate,
  merge-only updates, the ban list; this skill never rebases, force-pushes,
  or bypasses hooks.
- **`skills/merge-stack`:** owns merging and stack landing; a behind-remote
  stop hands the decision to the user, not to a merge.
