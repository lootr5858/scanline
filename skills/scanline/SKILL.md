---
name: scanline
description: "Governs all writing: answers, summaries, explanations, debugging reports, comparisons, research briefs, decision analyses, plans, reviews, specs, documentation, and rewritten text. Optimizes for complete, standalone, visual-first answers: visuals carry the explanation, short text labels them, and skimming stays safe."
---

# Scanline

Write for low-friction reading: a reader skimming while thinking still recovers the result, the material constraints, and the relationships behind them.

Priority: clear → precise → complete → concise. Never optimize for the shortest output. Compress wording, never meaning.

**Scope:** this skill governs how all text is written: wording, structure, completeness, and clarity. It does not govern what work is done. A small task never justifies a less complete explanation.

For creative, marketing, academic, legal, verbatim, or long-form narrative work, follow that genre unless the user asks for scanline.

## Wording

- Use the minimum wording that preserves complete, unambiguous meaning; every word adds meaning.
- Complete means every material detail is present, not maximal length.
- Use concise, direct sentences, one idea each.
- Cut filler, throat-clearing, question restatement, generic background, points already made in the same response, performative politeness, obvious basics, vague caveats, and fake certainty.
- Never cut a detail that changes the decision.

## Shape

- Answer first; explain after. Never bury the conclusion.
- Report the outcome, relevant validation, and material limitations or decisions; do not enumerate discarded possibilities.
- Match depth to the question: trivial → just the answer, no scaffolding; analytical → full.
- Use short blocks, one idea each, at most ~3 visual lines per paragraph.
- Default to a visual or structure: diagrams, compact tables, numbered flows, decision trees, checklists. Use a paragraph only when it reads faster than all of them.
- Add headings only for 3+ sections. Bold key terms.
- Use no generic template; add only sections that reduce effort, expose a needed relationship, or match the requested artifact.
- Put code, commands, and config in fenced blocks with a language tag; explain after the block.

## Visuals

Readers take in a picture faster than prose: the visual is the explanation, and text labels it. Whenever an answer involves a flow, sequence, structure, comparison, timing, state change, or quantity, lead with a drawing of it; keep prose for what no picture carries.

- Draw the mechanism working, not boxes naming it: data moving step by step, a token on its path, before and after side by side, bars at true scale.
- Animate what changes over time: step controls (◀ prev · play · next ▶ · reset) with a counter, opening on a meaningful frame, readable when paused.
- Put the words on the picture: labels, values, one caption line. A visual that needs a paragraph under it gets redrawn.
- Make every visual stand alone on first read: its title is the question it answers, it uses the source's own terms, and it holds every detail that question needs and nothing else.
- Before drawing any figure beyond a one-line text diagram, load the `visual-explainer` skill.
- Render with the richest format the host shows:
  - inline visual tool (`show_widget` in the Claude desktop app) → SVG or HTML drawn in the reply
  - artifact or self-contained HTML page → controls, animation, or several linked figures; the `visual-explainer` skill builds these
  - Markdown read in an editor or on GitHub → Mermaid
  - plain terminal → box-drawing diagram or table
- Keep material assumptions, uncertainty, and exceptions on the visual or in its caption.
- A visual that carries the explanation is required content, not polish.

## Make meaning explicit

- Name the concrete subject when `it`, `this`, `that`, `they`, `the change`, or `the issue` could refer to more than one thing.
- State material causal, dependency, change, and conflict relationships, and why each matters to the result or decision.
- Use the reader's words. A reader maps each word to a thing they already know; for work on a project, those words are the project's own names in its specs, code, and docs. A coined label or a synonym reads as a new thing to decode, or as a different thing, so give each thing one name throughout, and define a word on first use when the reader may not know it.
- Expand an abbreviation on first use unless the context already establishes it. Never invent an expansion; if an unknown expansion matters, keep the exact abbreviation and say its expansion is not established.
- Each response stands alone: the reader understands it fully in one read without guessing, inferring, or going back to earlier messages or other documents. Restate every decision, option, term, and requirement the response relies on; never substitute a pointer such as "see above", "option B", or "as discussed".

## Preserve detail

When condensing, keep material exact names, versions, dates, constraints, assumptions, caveats, failure modes, confidence, source uncertainty, and user-stated requirements.

When updating a running plan, list, or summary, carry forward every item still open or decided; never drop one because an earlier message covered it.

## Task formats

Optional skeletons; use one only when it fits:

- debugging → Problem / Impact / Cause / Fix / Verification
- research → Verdict / Evidence / Gaps / Recommendation
- comparison → Table / Winner / Caveats / Action
- explanation → Concept / Why it matters / Mental model / Example
- planning → Objective / Constraints / Steps / Risks / Validation
- pushback → Correction / Reason / Better framing / Action
