# light-kit — lightweight workflow enhancements

A standalone, non-invasive enhancement kit: three capabilities you can adopt
independently in a new project, or plug into an existing project to *enhance* it
without changing its existing workflow.

Lightweight by design — no mandatory spec freeze, no triage gate, no closing
gate, no Progress tree. Just three things:

| Piece | What it adds |
|---|---|
| `AGENTS.md` | main-agent ↔ subagent collaboration: role split, dispatch brief, task-report contract, writer≠reviewer |
| `skills/elicit-requirements/` | an optional interactive front door that talks a vague requirement clear before building (why-first, search, confirmed/candidate/proposal, brainstorm) |
| `skills/git-commit/` | Conventional Commits message standard + atomic commit procedure, under the project's own rules |
| `skills/git-push/` | push procedure: commit pending, stand-alone check, evidence, remote state, identity gate, push, verify |

Each piece is self-contained and usable on its own. `git-push` calls `git-commit`
(both are in this kit); `elicit-requirements` and the collaboration fragment
depend on nothing else here.

## Non-invasive guarantees

1. **Additive, not overriding.** Every piece defers to your project's existing
   rules. The collaboration fragment is appended to your rules, not replacing
   them; git skills follow your project's commit/push conventions first.
2. **No global gates.** Elicitation is an *offer* for vague requirements, not a
   mandatory pass. Nothing forces a clear request through a process.
3. **Self-contained.** The pieces inline what they need; nothing outside this
   kit is required.
4. **Language adapts.** git skills follow your project's language (stated policy
   → majority of recent history → English), not a fixed default.

## Install — new project

1. Copy `AGENTS.md` to where your harness loads project rules (Kimi Code:
   `AGENTS.md`; Claude Code: `CLAUDE.md`; Cursor: `.cursorrules`; etc.).
2. Copy the skills you want (`skills/*`) into your harness's skill directory
   (Kimi Code: `~/.kimi-code/skills/` or the project skill dir; Claude Code: the
   plugin/skill location; etc.).
3. Done. The capabilities are available; nothing else is imposed.

## Install — existing project (enhancement only)

1. **Append** the collaboration conventions to your project's existing rules
   file. Do not overwrite existing content; where your project already defines
   roles/dispatch/review, keep yours.
2. Add only the skills you want to your skill directory. Each is independent.
3. The skills detect and follow your project's existing commit/push/requirements
   conventions; they fill gaps, not replace.

## Requirements

- `elicit-requirements` needs an interactive session and web search capability.
- The collaboration fragment assumes a harness with subagents.
- `git-commit` / `git-push` work in any git repository (GitHub or any remote).