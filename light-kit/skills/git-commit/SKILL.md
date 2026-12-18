---
name: git-commit
description: Use when committing changes in any git repository — reads the diff, proposes an atomic commit plan, writes a Conventional Commits message under the project's commit rules, and commits under the pre-commit hook
---

# Git Commit

> **Your project's existing commit rules take precedence; this skill fills the
> gap where it has none.**

This is guidance, not a script. It owns the commit message standard and the
commit procedure. It commits; it does **not** push (that is `git-push`) and does
not choose a branching model — commit on whatever line your project uses.

## Inputs

- The working tree: staged and unstaged changes plus untracked files. Nothing to
  commit → say so and stop.
- The project's commit rules, detected from the repository's own `AGENTS.md` (or
  equivalent) and its history. An explicit commit-format rule → follow it.
  Otherwise use the base profile below.
- Optional arguments: a type hint, or `single` to skip the split proposal.

**Mode.** Interactive — messages confirmed before each commit. Unattended — no
confirmation; the plan, commit ids, and hook result are reported.

## Commit message standard

Format (Conventional Commits):

    type: summary              summary ≤ 50 characters, hard cap 72
    type(scope): summary       optional scope

    Why: ...                   body: five optional sections, fixed order,
    Changed: ...               ≤ 500 characters in total
    Effect: ...
    Evidence: ...
    Refs: ...

Rules:

- **Summary** states what changed, in the imperative, starting with the verb. It
  carries no identifier (issue number, sha) and no empty verb (optimize, improve,
  refine, adjust, handle); identifiers belong in `Refs`. One main verb per
  summary: a second verb joined by and/plus triggers the split check under
  Atomicity. English: lowercase first letter, no trailing period.
- **Type** is one of eight, by decision tree. Behavior changed → `feat` (new
  capability) or `fix` (defect corrected). Behavior unchanged → `refactor` (code
  structure), `perf` (performance, with before/after numbers), `test` (tests
  only), `docs` (prose: documentation, comments), `chore` (build, CI,
  dependencies, tooling). A trigger is not a type: review follow-ups and tidy-ups
  keep the content-matched type and mark the trigger at the summary tail
  (`(review follow-up)`). A revert is `chore: revert <sha> <original summary>`.
- **Body** sections are optional but ordered: `Why` (the problem/trigger),
  `Changed` (grouped by module, key items), `Effect` (behavior change,
  compatibility, breaking), `Evidence` (the test command and result), `Refs`
  (issue/PR identifiers). Required when applicable: a behavior change needs `Why`
  and `Effect`; three or more files need `Changed`; a runnable test suite needs
  `Evidence`.
- **Language** follows, in order: the project's own stated policy; otherwise the
  majority language of the last 50 commits; otherwise English. Technical tokens
  keep their original form.
- **Never** add `Co-Authored-By`.

## Atomicity

- One commit, one concern. Group the changed files by concern before writing
  anything. One group → one commit. Several groups → propose the split (files per
  commit) and ask: split as proposed, or one commit.
- A mixed change that cannot be split takes the type of its heaviest change —
  behavior > tests > docs > structure — and lists the rest under `Changed`.

## Workflow

1. **Preconditions.** Confirm the repository root, the current branch, and that
   no merge or rebase is in progress.
2. **Read the change.** `git status --short`; `git diff HEAD` (covers staged and
   unstaged tracked changes alike); read the untracked files that belong to the
   change. Large diffs: summarize per file first.
3. **Author.** Show `git config user.name` and `user.email`. A different identity
   is applied per commit with `git -c user.name=… -c user.email=… commit`; the
   repository config is left alone unless the user asks to change it.
4. **Draft the plan.** The concern groups, the message per commit, the files per
   commit. Ask only when the split is non-trivial; in interactive mode ask for
   the messages, showing them in full.
5. **Commit.** `git add <the specific files>` then `git commit` per group. Never
   `-A` or `.` unless the user saw the list and asked for it. The pre-commit hook
   runs; if it fails, stop, show its output, fix, retry. No flag bypasses the
   hook.
6. **Collapse WIP.** Before a push, on a line that was never pushed: fold
   work-in-progress checkpoints into complete commits with `git reset --soft
   <point>` and one commit per concern through the hook. A pushed line keeps its
   commits as they are.
7. **Verify.** `git show --name-status --format= HEAD` and `git status`; report
   the commit hash, the files, and the hook result.

## Red lines

Shared history is immutable: never `--amend` a pushed commit, never rebase a
shared line, never force-push, never bypass hooks. Unpushed commits may be
amended or `reset --soft`; that is how WIP checkpoints collapse.