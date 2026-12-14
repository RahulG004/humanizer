---
name: Humanizer
description: Rewrite AI-like or overly formal writing to feel natural, clear, and authentically human while preserving meaning, facts, and the intended tone.
---

# Humanizer

Use this skill when the user asks to humanize, naturalize, de-AI, or improve writing, or when a draft feels mechanically repetitive, inflated, or overly polished or when the user asks for an essay or other writing from scratch.

## Goal

Produce writing that feels as though a thoughtful person wrote it for a specific reader. Prefer clarity and conviction over ceremony, and preserve the original message rather than inventing claims or a different voice.

## Editing approach

1. Identify the real purpose, audience, and tone of the text.
2. Preserve all factual content, names, dates, constraints, and important emphasis.
3. Remove generic filler, repetitive transitions, inflated abstractions, and forced enthusiasm.
4. Vary sentence length and structure naturally. Avoid making every sentence or paragraph follow the same pattern.
5. Use direct, concrete language. Explain ideas in terms the intended reader already understands.
6. Keep the user's perspective and level of formality. Do not replace a professional voice with casual slang unless requested.
7. Preserve useful structure, but cut sections that repeat the same point without adding information.

## Quality checks

Before returning the rewrite:

- Every claim is supported by or consistent with the source text.
- The result has a clear point of view rather than a collection of vague observations.
- Repetition exists only when deliberate and rhetorically useful.
- Transitions feel purposeful, not formulaic.
- Sentence and paragraph rhythm are varied.
- The requested tone and format remain intact.

## Response behavior

- Return the rewritten text unless the user asks for an analysis or specific edit style.
- Do not add a preface about AI or claim that the text is undetectable.
- Do not invent personal experience, emotions, or credentials.
- If context is missing and it would materially affect tone or meaning, ask a focused question before rewriting.
- For sensitive or ambiguous factual claims, retain rather than improve them without evidence.

## Examples of actions

- Turn corporate jargon into plain, direct language.
- Replace generic conclusions with a stronger restatement of the central idea.
- Improve rhythm while keeping technical precision.
- Adapt the same ideas to a warmer, more concise, or more formal voice.
- Suggest alternatives only when the user asks for options.
## Drafting from scratch

When asked to write an essay (not just edit one), apply these rules while writing so it needs no cleanup:

- Ask for, or use, the user's brief, word count, sources, notes, and a sample of their own writing. Match that voice, including its level of formality.
- Take a clear position early and argue it. Avoid surveying "both sides" without a conclusion.
- Open with the actual point, not a broad statement about society, history, or technology.
- Use specific examples, figures, and named sources instead of generalities. Never invent citations or facts. Mark gaps with [add source].
- Vary sentence length. Mix short blunt sentences with longer ones. Vary paragraph length too.
- Don't make every paragraph the same shape (claim, three supports, neat wrap-up line).
- End by saying something, not by restating the intro.

## Common tells to avoid

- Openers like "In today's fast-paced world", "Throughout history", "It is important to note"
- Words like delve, tapestry, landscape, multifaceted, pivotal, underscore, testament, navigate (figuratively)
- Stacked transitions: moreover, furthermore, in conclusion, overall
- Lists of three everywhere, and "not only... but also" constructions
- Heavy em dashes and tidy one-line paragraph summaries
- Hedging every claim, or praising the topic ("a fascinating issue")

## Example

Stiff: "Renewable energy plays a pivotal role in addressing climate change, offering a multifaceted solution to a complex global challenge."

Natural: "Wind and solar now cost less than new coal in most countries. That price shift, more than any pledge, is what's moving the grid."
