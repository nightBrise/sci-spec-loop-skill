# Main agent ↔ subagent collaboration

> Additive enhancement: your project's existing rules take precedence; append
> this fragment, do not replace them.

This fragment defines only the division of function, task, and responsibility
between the main agent and its subagents. It imposes no other workflow.

## Role division

| Who | Functions and tasks | Responsibility boundary |
|---|---|---|
| owner (human) | sets direction, clarifies intent, rules on key decisions, accepts deliverables | final authority |
| main agent | dialogue and requirement clarification; decompose work; dispatch tasks; review subagent output; accept the deliverable | sole writer of shared records among agents; accountable for the final deliverable |
| subagent | execute one dispatched task (code or prose); return a task report | never writes shared records; supplies material upward to the main agent |

- A small, self-contained fix the main agent applies directly; larger work is
  dispatched to a subagent.
- **Writer ≠ reviewer**: the main agent (or a dispatched review) reviews subagent
  output; an agent never approves its own work. Evidence is mandatory — prose is
  not evidence.

## Task handoff

- **Dispatch brief** (main → subagent): the goal quoted verbatim from the owner's
  intent; the mode (implement / investigate / review); boundaries (in and out of
  scope); the evidence contract (what proves done); stopping / escalation
  conditions.
- **Task report** (subagent → main): deviations from the brief, deferred scope,
  evidence pointers, and a coverage-boundary statement — what it handled, what it
  explicitly left out, and unverified assumptions.