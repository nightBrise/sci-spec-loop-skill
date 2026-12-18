---
name: elicit-requirements
description: >
  Use when a new input arrives vague — before triage, when the requirement is
  not yet clear enough to write Claims or sharp enough to preregister. The
  interactive front door: draw out intent through why-first dialogue, search to
  extend the owner's knowledge boundary, mark confirmed / candidate / proposal,
  and converge to a triageable work item. Skip when the input is already clear;
  unattended with an unclear input stops as needs-user-judgment.
---

# Elicit Requirements

A vague intention is not yet a work item. This skill is the front door that turns
it into one: a thinking partnership that helps the owner work out what they
actually want, and why, before anything is committed. The owner may be a
non-professional developer whose knowledge has boundaries; the agent extends
those boundaries with search and reasons its recommendations aloud, rather than
clerking requirements or guessing them into a frozen contract.

This is guidance, not a script. The judgments below decide what to ask and when
the input is clear; a dialogue that fills every step can still converge on the
wrong requirement.

- **Routing:** `AGENTS.md` owns triage and the main loop; this skill feeds triage
  a clear work item and never assigns build/explore itself.
- **Contracts:** `skills/write-spec` receives a converged build item;
  `skills/write-research-outline` receives a converged explore question.
- **Records:** `skills/record-discipline` owns the source/projection model; the
  confirmed/proposal sorting persists at convergence into the formed topic's
  brainstorm decision entries (`skills/manage-decision-records` format,
  `Phase: write-spec` requirements-phase), not a new artifact.
- **Expression:** `skills/prose-quality` owns how playback reads.
- **Governing rule:** converge to clarity, not to a document. The output is a
  triageable work item; no new frozen artifact is created.

## Inputs and exclusions

**Inputs.** The owner's raw intention; the project's existing records (decision
logs, standalone DRs, outline, findings) for internal recall; web search for
external grounding.

**Mode.** Interactive only — elicitation needs the owner present. Under
unattended operation an unclear input is a stop (`needs user judgment`), never a
self-dialogue; a clear input proceeds to triage without this skill.

**Always excluded.** Triage and dispatch (`AGENTS.md`); contract writing
(`write-spec`); preregistration (`write-research-outline`); implementing anything
— a spike is the one exception, labeled throwaway below.

## The one test

**The change test.** Ask a question only when its answer would change what gets
built and neither the request nor the project already answers it. Otherwise state
your call and its reason as a proposal the owner can correct, and move forward.
A question that fails this test is interrogation, not elicitation.

## Front-door triage (skip when clear)

Before opening a dialogue, sort the input:

- **Everything that matters is in the request.** Clear and self-contained → go
  straight to triage; do not interrogate.
- **A small self-contained change** with obvious defaults → the small-fix path
  (`AGENTS.md`); state the defaults you chose.
- **Something non-trivial is missing or vague.** Open the dialogue below.

Over-application is the failure mode this guard prevents: a clear request forced
through dialogue is process tax.

## The dialogue

**Look before you ask.** Run internal knowledge recall first — the decision logs,
standalone DRs, outline, and findings the input touches. Never ask what the
project already answers, never reopen what the owner already decided.

**Collect — why first.** Collect is the divergent space — explore possibilities
freely (brainstorm) before converging; do not rush to a solution. Until you know
why the owner wants it, ask open
questions with no example answers attached; their own words carry intent your
options cannot. Get them describing the problem, not picking a solution. Ask one
question at a time, each built on their last answer or something you found.

**Search to extend the knowledge boundary.** When the owner uses a vague term,
ground it by search and play back the grounding ("X usually means … in the
literature — is that your sense?"). When the intention implies a technical route,
search to validate feasibility and surface options rather than ruling from
built-in knowledge. Search is bounded: stop once the requirement is grounded
enough to triage, not when the literature is exhausted. Say what you looked for
and what you found.

**Analyze — play it back.** As soon as you understand a part, describe it back in
a bounded chunk (a few hundred words), then return to questions about the next
part. Mark every statement's status:

- **confirmed** — what the owner said, in their terms;
- **candidate** — what search or inference surfaced, not yet validated against
  the project or the owner; a web claim is a candidate, never a confirmed fact;
- **proposal** — what you filled in, stated as your call with its reason.

Recommend with a logical chain, not a bare pick: say why this option, what it
trades off, and which you would choose. For a non-professional owner, offer
options *with* a prominent recommendation and its reasoning — they react to a
proposal more readily than they author a choice. Once the why is clear, lay out
two or three real approaches with tradeoffs and your recommendation.

**Converge — either party may call enough.** Requirements iterate; the exit is
"clear enough to start," not "perfectly clear." The owner or the agent may call
it. On calling it, play back: known X, still-open Y, risk Z of starting now.
Register every open item as deferred scope or an explore question — never silently
guess it (a predicted value is a hidden preregistration). The owner approves the
played-back understanding; then hand the work item to triage.

## The four constraint layers

- **Quantity.** A question quota with a hard cap (scale to the work, but cap it);
  bounded playback chunks; the search stopping rule above.
- **Quality.** Answerability — multiple-choice or a short answer, so a
  non-professional owner can respond without supplying terminology; the change
  test; a coverage scan (scope, data, interaction, non-functional, integration,
  edge cases, constraints, terminology, completion signals) so nothing major is
  missed.
- **Epistemic.** The confirmed/candidate/proposal marking; search results stay
  candidate until validated; internal recall before external search.
- **Exit.** Stop conditions — critical ambiguities resolved, the owner calls stop,
  or the quota is reached; two gates — owner approval of the playback, then
  triage's dispatchability test.

## Spike to feel things out

For an owner who cannot articulate the requirement, a quick throwaway prototype
is often the cheapest way to learn what they want. Offer one when showing beats
asking. A spike is labeled throwaway, skips the contract process, and brings what
it taught back into the dialogue. Keeping what a spike produced is a new request
that re-enters the front door.

## Output

A clear work item handed to triage. Preserve the owner's goal verbatim as the
requirements baseline `write-spec` quotes; confirmed requirements become build
Claims, still-open questions become explore hypotheses. During the dialogue the
confirmed/proposal sorting and search findings live in the conversation; at
convergence, when the closing objective is clear and the topic forms, persist them
into the new topic's `decisions.md` as brainstorm entries (`Phase: write-spec`
requirements-phase). The question quota bounds the dialogue so the sorting
survives to convergence. No new frozen artifact, no design doc per round — git
and the decision entries carry the history.

## Collaboration

- **`AGENTS.md`:** owns the main-loop front-door position and triage; this skill
  is the `elicitation (when unclear)` station and feeds triage, never replaces it.
- **`write-spec` / `write-research-outline`:** receive the converged build item /
  explore question; this skill never writes a contract or preregistration.
- **`manage-decision-records` / `record-discipline`:** own the brainstorm entry
  format and the source/projection model the output obeys.
- **main agent:** sole writer of the elicitation record and the work item; the
  dialogue is main-agent ↔ owner, never delegated to a subagent.