# GitHub Flow for spec-loop runs

The git workflow that governs a spec-loop run: where work lands, the push
gate, branches, commit rules, records, merges, rollback, and the hook
contract. The procedures live in the workflow skills; pointers are at the end.

## Where work lands

- Work commits on `main` by default and is pushed only when every outgoing
  commit stands on its own. A branch is the exception (see Branches).
- `main` carries a promise: every pushed commit is a coherent snapshot — it
  builds, its tests pass, its behavior makes sense on its own. The promise
  binds the pushed history, not every local commit: on a never-pushed line,
  work-in-progress checkpoints are ordinary commits, and the push gate folds
  them before anyone else sees them.
- Slices run one at a time, in `Dependencies` order, and commit on the current
  line: each `[<slug>#S<n>]` is one main commit plus its follow-up review
  commits. The review tier paces the sequence: a contract slice's review must
  return `approve` before the next slice starts; a mechanical slice commits on
  its L0/L1 test evidence with no per-slice review round, and its diff is
  covered by the batch review at wave completion and by the whole-spec review
  before the spec is accepted (method: `skills/structured-code-review`;
  tiers: `references/workflow/testing.md`).
- Running slices in parallel is out of this file's scope; the re-entry
  conditions are recorded in `CHANGELOG.md` under `[serial-slices]`.

## The push gate

- A push publishes history; it is where the promise is kept. Before every
  push: fold WIP checkpoints (`skills/git-commit`), then read the outgoing
  range (`git log <remote>/<branch>..HEAD`) and check each commit on its own
  — green, and independently acceptable (a complete slice, a review
  follow-up, a record). A commit that fails the check goes back to
  `git-commit`; it is never pushed as-is.
- The push's evidence is selected and run once per tree
  (`skills/pre-push-checks`); the procedure, the remote-state check, and the
  identity gate are `skills/git-push`'s.
- When to push is the owner's call; a completed unit — a slice, a spec, a
  batch of records — is the natural point.

## Branches

A branch is opened only when one of these holds; otherwise the work stays on
`main`:

- The work spans days and something else must be pushed meanwhile — a fix, a
  batch of records.
- The work may be discarded as a whole — a prototype, an uncertain refactor.
- The owner wants a pull request as the acceptance record.

A branch is named after its unit: `spec/<slug>` when it implements a spec,
otherwise `<slug>`. A spec that builds on an unmerged spec bases its branch
on the earlier one; the base is updated only by merging into it. Every branch
update is merge-only: a branch is brought forward by merging its upstream
into itself. Rebase and force-push are banned, so no shared history is ever
rewritten.

## Commits

- One main commit per slice, tagged with the owning section:
  `[fourway-diff#S2] feat: <summary>`. Follow-up commits fixing review
  findings keep the tag and carry the content-matched type with the trigger
  at the summary tail. Message standard and commit procedure:
  `skills/git-commit`.
- Shared history is immutable: no force-push of any kind, no `--amend` on a
  pushed commit. Evidence binds to commit ids — review verdicts, acceptance
  pointers, measurement cards — so a rewritten shared history invalidates
  all of it. `git commit --no-verify` is banned too (it bypasses the L0
  pre-commit gate). Force-push is additionally a stop-list item in unattended
  runs.

## Records

- Decisions, Progress, research records, and specs are ordinary commits on
  the line being worked; they are pushed when complete and never held for a
  separate "governance" push. Records that must survive never ride on a
  branch that may be discarded — commit them to `main` first.
- A spec draft may be committed before the freeze with its status line
  reading `未冻结`; the freeze commit flips the status and names the owner's
  approval (`skills/write-spec`). No slice is dispatched against a draft.

## Merges

- A branch lands on its base with a merge commit; landing order, the
  per-layer gate, and fix propagation: `skills/merge-stack`.
- The acceptance record must exist somewhere: a pull request whose
  description carries the minimum items (`skills/pr-description`), or, for a
  local merge, a merge message carrying the same minimum items — spec path,
  Claims evidence, the deviation and deferred lists.

## Post-merge rollback

- When landed work turns out wrong — a mistaken acceptance, a real regression,
  a collapsed foundation — the owner rules revert or fix-forward.
- A revert is an ordinary forward commit: never `git reset`, never force-push,
  never `--amend`. Revert one slice by reverting its main commit and its
  follow-ups; revert a whole spec by reverting its PR merge
  (`git revert -m 1 <merge>`; parent 1 is `main`). Before pushing a merge
  revert, check that `git diff <merge>^1 <merge>` is the exact reverse of
  `git show <revert>`. Several reverts roll back in reverse dependency order.
  Revert commits land on `main` as ordinary forward commits.
- A reverted branch does not come back by merging it again: its commits still
  count as merged, so the merge brings nothing in. A redo either reverts the
  revert or re-applies the change on a fresh branch (`git cherry-pick` gives
  new commit ids).
- What rolls back: the deliverable content — everything the reverted work
  changed. What does not: the records layer — the Progress node updates in
  place ("rolled back, see <sha>"), and the lesson lives in the revert message
  (one line of why) and the redo's spec Claims. A guardrail-grade lesson
  becomes a knowledge-class decision record only at the owner's word.
- A revert that hits conflicts stops and reports (stop list: merge conflict);
  the owner may switch to fix-forward.
- The redo is an ordinary new work item: it re-enters triage and carries the
  fixed deficiency as Claims.

## Hook contract

Hooks are optional per-harness implementations of three abstract guardrails.
The table below is the harness-neutral contract — wire each one to your own
harness's extension points. Kimi Code reference implementations live in
`assets/adapters/kimi-hooks/`; R3 is plain git, portable to any harness via
this repository's `.githooks/pre-commit`. Hooks are fail-open by design: on a
harness without hook capability, the rule layer covers all three completely.

| Hook | Trigger point | Action | Guards | Failure mode | Required capability |
|---|---|---|---|---|---|
| R1 dangerous-command guard | before a shell or git command executes | block commands in the danger set (force-push, rebase, `reset --hard`, `--no-verify`) | merge-only red line; stop-list "history rewrite" | fail-open | pre-command hook |
| R2 push-evidence reminder | before a push | non-blocking reminder of the evidence requirement | "prose is not evidence"; `pre-push-checks` | fail-open | pre-push hook |
| R3 L0 floor | git `pre-commit` | run the product's `scripts/run-l0` (L0 is defined per product; tiers: `testing.md`) | the L0 mechanical floor | no L0 defined → skip with a loud warning | git hooks |

## Pointers

- Committing: `see skills/git-commit` (message standard, WIP folding, and
  procedure; the L0 hook: `references/workflow/testing.md`).
- Pushing: `see skills/git-push`; it runs `skills/pre-push-checks` for the
  outgoing evidence.
- A ready-for-review transition, or any claim that checks pass:
  `see skills/pre-push-checks`.
- Creating or updating a PR description: `see skills/pr-description`.
- Landing a branch, through a PR or locally: `see skills/merge-stack`.
