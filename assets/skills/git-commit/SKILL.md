---
name: git-commit
description: Use when committing changes in any git repository — reads the diff, proposes an atomic commit plan, writes a Conventional Commits message under the project's commit rules, and commits under the pre-commit hook
---

# Git Commit

This is guidance, not a script. It owns the commit message standard, the
commit procedure, and the WIP fold before a push. Where commits land (`main`
by default, branches as exceptions, the push gate, the ban list) is
`references/workflow/github-flow.md`'s; the L0 test gate is the repository's
pre-commit hook (`references/workflow/testing.md`).

## Inputs

- The working tree: staged and unstaged changes plus untracked files. Nothing
  to commit → say so and stop.
- The repository profile, detected at run time from the repository's own
  `AGENTS.md` at the repo root (never the harness-global one) and its
  history, in this order:
  1. An explicit commit-format section in that `AGENTS.md` → follow it.
  2. Otherwise, `[Sn]`-style slice markers or a `github-flow.md` reference in
     that `AGENTS.md`, or `[Sn] type:` / `[<slug>#S<n>] type:` tags in the
     last 50 commits → spec-loop profile: the `[<slug>#S<n>] type: summary`
     format, one main commit per slice, and "no slice is dispatched against
     an unfrozen draft".
  3. Otherwise the base profile: `type: summary`, one commit per concern.
- Optional arguments: a type hint, a slice tag, or `single` to skip the split
  proposal.

**Mode.** Interactive — the messages are confirmed before each commit, except
records-only commits (decisions, Progress, research records), which are
committed and reported. Unattended — no confirmation; the plan, the commit
ids, and the hook result go into the task report.

## Commit message standard

Format:

    [<slug>#S<n>] type: summary   summary ≤ 50 characters, hard cap 72

    Why: ...                  body: five optional sections, fixed order,
    Changed: ...              ≤ 500 characters in total
    Effect: ...
    Evidence: ...
    Refs: ...

Rules:

- **Summary** states what changed, in the imperative, starting with the verb.
  It carries no identifier (`D-87`, `s17`, a sha) and no empty verb (optimize,
  improve, refine, adjust, handle; 优化, 完善, 改进, 调整, 处理); identifiers
  belong in `Refs`. One main verb per summary: a second verb joined by and,
  plus, 同时, or 顺带 triggers the split check under Atomicity. When the
  commit's content is a result (an archived experiment, a recorded decision),
  the summary may carry one short result phrase within the length budget.
  English: lowercase first letter, no trailing period; Chinese: no trailing
  period.
- **Type** is one of eight, chosen by the decision tree. Behavior changed →
  `feat` (new capability) or `fix` (defect corrected). Behavior unchanged →
  `refactor` (code structure), `perf` (performance, with before/after
  numbers), `test` (tests only), `docs` (prose: documentation, comments,
  specs, decision records, archived research artifacts), `chore` (build, CI,
  dependencies, tooling, archiving). A trigger is not a type: review
  follow-ups, owner rulings, and tidy-ups keep the content-matched type and
  mark the trigger at the summary tail in the message's language
  (`(review follow-up)` in English, `（评审跟进）` in Chinese; both are
  recognized when reading history) or on the body's first line. Non-standard
  prefixes (`spec`, `build`, `decision`, `review`, `revert`, `enhance`) never
  appear in the type position; a revert is
  `chore: revert <sha> <original summary>`.
- **Body** sections are optional but ordered: `Why` (the problem, the
  trigger, the Claim met), `Changed` (grouped by module, key items only),
  `Effect` (behavior change, compatibility, breaking), `Evidence` (the test
  command and its result), `Refs` (slice, decision, and experiment
  identifiers). Required when applicable: a behavior change needs `Why` and
  `Effect`; three or more files need `Changed`; a runnable test suite needs
  `Evidence`; a spec-loop repository, or one that keeps decision records,
  needs `Refs`. Decision narratives and experiment readouts longer than the
  budget stay in `decisions.md` or the topic's evidence files; the body
  carries the one-line conclusion plus `Refs`.
- **Language** follows, in order: the repository's own AGENTS.md policy; the
  owner's default declared in the harness rules (this workflow: Chinese,
  technical tokens in English); otherwise the majority language of the last
  50 commits. Technical tokens keep their original form.
- **Commits outside any slice** — records, a fix with no slice — use the
  untagged `type: summary`; `Refs` names the topic or spec.
- **Never** add `Co-Authored-By`.

## Atomicity

- One commit, one concern. In a spec-loop repository a slice's code, its
  tests, and the docs for that behavior form one concern by default — decision
  entries are their own records commit; anything introduced by 顺带, 一并, or
  "while at it" is a separate concern.
- Group the changed files by concern before writing anything. One group →
  one commit. Several groups → propose the split (files per commit) and ask:
  split as proposed, or one commit. The user's choice is recorded under
  `Changed`.
- A mixed follow-up that cannot be split takes the type of its heaviest
  change — behavior > tests > docs > structure — and lists the rest under
  `Changed`.

## Workflow

1. **Preconditions.** Confirm the repository root, the current branch, and
   that no merge or rebase is in progress. In a spec-loop repository: a spec
   draft may be committed only with its status line reading `未冻结`, and no
   slice is dispatched against it. Committing on `main` is the default line
   (`references/workflow/github-flow.md`, Where work lands).
2. **Read the change.** `git status --short`; `git diff HEAD` (it covers
   staged and unstaged tracked changes alike, so a mixed index is read
   whole); read the untracked files that belong to the change. Large diffs:
   summarize per file first.
3. **Author.** Show `git config user.name` and `user.email`. A different
   identity is applied per commit with `git -c user.name=… -c user.email=…
   commit`; the repository config is left alone unless the user asks to
   change it.
4. **Draft the plan.** The concern groups, the message per commit, the files
   per commit. Ask only when the split is non-trivial; in interactive mode,
   ask for the messages themselves, showing them in full (records-only
   commits excepted: see Mode).
5. **Commit.** `git add <the specific files>` then `git commit` per group.
   Never `-A` or `.` unless the user saw the list and asked for it. A
   tracked path that no longer exists on disk (moved or removed with
   `git mv` / `git rm`) already has its deletion staged — add only the
   paths that exist. The pre-commit hook runs; if it fails, stop, show its
   output, fix, retry. The hook's L0 run is not re-run by hand, and no flag
   bypasses it.
6. **Collapse WIP.** Before a push, and before the task report, on a line that
   was never pushed: fold work-in-progress checkpoints into complete commits
   — the slice's one main commit, its follow-ups, its records commit — with
   `git reset --soft <point>` and one commit per concern through the hook. A
   pushed line keeps its commits as they are. Checkpoints pass the hook like
   any commit: a checkpoint that cannot be L0-green is a sign the change is
   split wrong.
7. **Verify.** `git show --name-status --format= HEAD` (rename-safe) and
   `git status`; report the commit hash, the files, and the hook result.

Shared history is immutable: never `--amend` a pushed commit, never rebase,
never force-push — `references/workflow/github-flow.md` owns the ban list.
Unpushed commits may be amended or `reset --soft`; that is how WIP
checkpoints collapse. Where commits land is also `github-flow.md`'s: `main`
by default, a branch only in the exception cases.

## Collaboration

- **`references/workflow/github-flow.md`:** owns where commits land, the push
  gate, commit tagging (`[<slug>#S<n>]`), and the ban list; this skill owns
  the message text, the commit procedure, and the WIP fold.
- **`references/workflow/testing.md`:** owns the L0 tiers and the pre-commit
  hook; this skill runs under the hook and never around it.
- **`git-push`:** owns the push gate and the identity confirmation; it calls
  this skill first when the tree is dirty and before every push for the WIP
  fold.
- **`prose-quality`, `trim-cot-leakage`:** govern the message prose;
  identifiers and numbers go to `Refs`, not the summary.
