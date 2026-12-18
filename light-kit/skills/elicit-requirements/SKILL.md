---
name: elicit-requirements
description: >
  Use when a requirement arrives vague and the owner would benefit from talking
  it through before building. An optional, interactive front door: draw out
  intent through why-first dialogue, search to extend the owner's knowledge
  boundary, mark confirmed / candidate / proposal, and converge to a clear
  statement of intent. Skip when the requirement is already clear; defer to the
  project's own requirements process if it has one.
---

# Elicit Requirements

> **This is an enhancement, not a gate: offer it when a requirement is vague;
> never force a clear request through dialogue, and defer to any requirements
> process the project already has.**

A vague intention is not yet ready to build. This skill helps the owner work out
what they actually want, and why, before committing. The owner may be a
non-professional developer whose knowledge has boundaries; the agent extends
those boundaries with search and reasons its recommendations aloud, rather than
guessing requirements into code.

This is guidance, not a script. A dialogue that fills every step can still
converge on the wrong requirement.

## Scope

This skill owns clarifying a vague intent through dialogue. It does **not**
implement or build (a labeled throwaway spike is the one exception), write
contracts or specs, or decide build-versus-research. It is an optional offer:
defer to any requirements process the project already has, and skip it when the
requirement is already clear.

## Inputs and mode

**Inputs.** The owner's raw intention; the project's existing docs and decisions
for internal recall; web search for external grounding.

**Mode.** Interactive only — elicitation needs the owner present. Without the
owner, an unclear requirement is flagged for them, never self-dialogued; a clear
requirement proceeds without this skill.

## The one test

**The change test.** Ask a question only when its answer would change what gets
built and neither the request nor the project already answers it. Otherwise state
your call and its reason as a proposal the owner can correct, and move forward.
A question that fails this test is interrogation, not elicitation.

## When to open the dialogue (skip when clear)

- **Everything that matters is in the request.** Clear and self-contained →
  proceed; do not interrogate.
- **A small self-contained change** with obvious defaults → just do it and state
  the defaults you chose.
- **Something non-trivial is missing or vague.** Offer the dialogue below.

Over-application is the failure mode this guard prevents: a clear request forced
through dialogue is process tax.

## The dialogue

**Look before you ask.** Recall the project's existing docs, decisions, and code
the input touches. Never ask what the project already answers, never reopen what
the owner already decided.

**Collect — why first.** Collect is the divergent space — explore possibilities
freely (brainstorm) before converging; do not rush to a solution. Until you know
why the owner wants it, ask open questions with no example answers attached;
their own words carry intent your options cannot. Get them describing the
problem, not picking a solution. Ask one question at a time, each built on their
last answer or something you found.

**Search to extend the knowledge boundary.** When the owner uses a vague term,
ground it by search and play back the grounding ("X usually means … — is that
your sense?"). When the intention implies a technical route, search to validate
feasibility and surface options rather than ruling from built-in knowledge.
Search is bounded: stop once the requirement is grounded enough to proceed, not
when the literature is exhausted. Say what you looked for and what you found.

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
Record every open item as a follow-up or open question — never silently guess it.
The owner approves the played-back understanding; then proceed to build.

## The four constraint layers

- **Quantity.** A question quota with a hard cap (scale to the work, but cap it);
  bounded playback chunks; the search stopping rule above.
- **Quality.** Answerability — multiple-choice or a short answer, so a
  non-professional owner can respond without supplying terminology; the change
  test; a coverage scan (scope, data, interaction, non-functional, integration,
  edge cases, constraints, terminology, completion signals).
- **Epistemic.** The confirmed/candidate/proposal marking; search results stay
  candidate until validated; internal recall before external search.
- **Exit.** Stop conditions — critical ambiguities resolved, the owner calls stop,
  or the quota is reached; the owner approves the playback before building.

## Spike to feel things out

For an owner who cannot articulate the requirement, a quick throwaway prototype
is often the cheapest way to learn what they want. Offer one when showing beats
asking. A spike is labeled throwaway and brings what it taught back into the
dialogue. Keeping what a spike produced is a new request that re-enters the front
door.

## Output

A clear statement of intent the owner has approved: the goal preserved verbatim,
confirmed requirements, the chosen approach, and the open follow-ups. During the
dialogue the sorting lives in the conversation; at convergence, persist it to a
short note the project keeps (its decisions log, an issue, or a design note —
whatever the project already uses). No new mandatory artifact, no document per
round. If the project has no place for it, the approved playback in the
conversation is enough to proceed.