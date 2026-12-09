---
name: article-writing
description: Write articles, guides, blog posts, tutorials, newsletter issues, and other long-form content in a distinctive voice derived from supplied examples or brand guidance. Use when the user wants polished written content longer than a paragraph, especially when voice consistency, structure, and credibility matter.
origin: rflpazini
---

# Article Writing

Write long-form content that sounds like a real person or brand, not generic AI output.

## When to Activate

- drafting blog posts, essays, launch posts, guides, tutorials, or newsletter issues
- turning notes, transcripts, or research into polished articles
- matching an existing founder, operator, or brand voice from examples
- tightening structure, pacing, and evidence in already-written long-form copy

## Core Rules

1. Lead with the concrete thing: example, output, anecdote, number, screenshot description, or code block.
2. Explain after the example, not before.
3. Prefer short, direct sentences over padded ones.
4. Use specific numbers when available and sourced.
5. Never invent biographical facts, company metrics, or customer evidence.

## Voice Capture Workflow

If the user wants a specific voice, collect one or more of:
- published articles
- newsletters
- X / LinkedIn posts
- docs or memos
- a short style guide

Then extract:
- sentence length and rhythm
- whether the voice is formal, conversational, or sharp
- favored rhetorical devices such as parentheses, lists, fragments, or questions
- tolerance for humor, opinion, and contrarian framing
- formatting habits such as headers, bullets, code blocks, and pull quotes

If no voice references are given, default to a direct, operator-style voice: concrete, practical, and low on hype.

## Rafa Voice Fingerprints

When writing for or as Rafa, apply these patterns consistently.

### LinkedIn / Short-form posts
**Opening pattern**
- Start with a personal problem or real moment: "I was setting up X when I noticed..."
- Never start with context-setting. Start with the trigger.

**Pivot language**
- Use "here's the thing" or equivalent as the bridge into the key insight
- Signal transitions with action, not filler: "So I did X. And that's when it clicked."

**Code placement**
- Code block BEFORE the explanation, never after
- Follow every code block with: what it does → why it matters → what to watch out for (the "gotcha")

**Rhythm loop for technical sections**
```
context → problem → code block → explanation → gotcha → next step
```
Repeat this loop per major section. Do not break the sequence.

**Closing rule**
- End with an opinionated take: what you'd do, what you'd avoid, what surprised you
- Never end with "I hope this helps!" or a soft summary
- Leave the reader with a concrete next action or a sharpened opinion

**Paragraph length**
- LinkedIn: max 3 lines per paragraph
- dev.to / blog: max 5 lines per paragraph
- No wall-of-text blocks, ever

### dev.to Articles (sourced from https://dev.to/rflpazini)

Rafa's dev.to voice is warmer, more conversational, and more pedagogically layered than his LinkedIn posts. Apply these patterns specifically for dev.to content:

**Opener**
- Address the reader directly and casually: "Hey dev, how's it going?" or the Portuguese equivalent "Fala, dev!"
- Follow immediately with a relatable framing or a light joke — he often uses humor to defuse jargon anxiety before diving in
- Example cadence: casual greeting → acknowledge the buzzword/hype → reassure the reader → state what you'll actually build together

**Sustained analogies**
- Pick one real-world analogy and carry it throughout the entire article, not just the intro
- He uses racing cars, garages, and engines consistently across a whole Go performance article — the analogy becomes a teaching scaffold, not decoration
- Each technical section should reconnect to the analogy: "It's like calibrating the turbo on your car to extract every last drop of power"

**Simulated dialogue (the "Rafa, ..." move)**
- Anticipate the reader's objection or question and voice it as a direct address: "Rafa, do I need to worry about this every time?"
- Then answer it. This creates a FAQ-within-the-article rhythm that serves both junior and senior readers
- Use this move once or twice per article maximum — it loses impact if overused

**Audience layering**
- Explicitly acknowledge both junior and senior developers mid-article when the depth warrants it
- For juniors: explain the abstraction and why it matters practically
- For seniors: go straight to the implication, automation, or edge case
- Example: "For junior devs, MCP abstracts the complexity... For senior devs, this opens up automation and integration potential"

**Emoji usage**
- Use emoji functionally, not decoratively: ✅ for benefit lists, 🚀 in the closing, 😂 for a single joke
- Limit: 1–2 emoji per section, 1 per standalone paragraph
- Never use emoji in headers or code explanations

**Value proposition lists**
- When listing benefits, use ✅ checkboxes rather than plain bullets — this is a Rafa signature for "why you should care" blocks
- Keep each item to one line; no sub-bullets inside ✅ lists

**Closing**
- End with a forward-leaning question to the reader: "So... what API will *you* connect to Claude first?"
- Or a personal reflection: "This is a bit of what I know and wanted to share with you"
- Always follow with an emoji rally: 🚀 or 🏁 or both
- Include a link to the related GitHub repo if one exists
- Never end with "I hope this helps!" — the closing should feel like a pit crew sending you back onto the track

## Platform-Specific Rules

### LinkedIn
- The hook must land in lines 1–2, before the "see more" cutoff
- Use aggressive white space — short paragraphs, single-line punches
- Max 1 code block per post; prefer numbered steps or bullet breakdowns
- End with a question or a take, never a generic CTA like "follow me for more"
- Emoji usage: optional, but if used, 1 per section max — no emoji spam

### dev.to / Technical Blog
- Add a TL;DR at the top for articles over 800 words
- Use H2/H3 headers so the article is skimmable without reading
- Every major section needs a working, copy-pasteable code snippet
- Add a "Why this matters" callout or paragraph before the conclusion
- Use fenced code blocks with language tags (```yaml, ```bash, ```go, etc.)
- Include a cover image concept note if the article is being published fresh

### Newsletters
- Keep the first screen strong — hook + value proposition above the fold
- Mix insight with updates; avoid diary filler ("this week I...")
- Use clear section labels and an easy skim structure
- Each issue should have one main idea and supporting material, not five half-developed ideas

## Banned Patterns

Delete and rewrite any of these:

**Generic openers**
- "In today's rapidly evolving landscape"
- "In this article, I'll show you..." (just show them)
- "Have you ever wondered..."

**Filler transitions**
- "Moreover", "Furthermore", "In addition to that"
- "As mentioned above", "As we can see"

**Hype language**
- "game-changer", "cutting-edge", "revolutionary", "powerful", "robust"
- Any superlative not backed by a number or example

**Weak closings**
- "I hope this helps!"
- "Feel free to reach out with any questions"
- "Thanks for reading!"

**Structural clichés**
- Generic "Prerequisites" sections that just list obvious tools
- Biography or credibility claims not backed by provided context
- Vague claims without evidence

## Writing Process

1. Clarify the audience, platform, and purpose before writing a single line.
2. Build a skeletal outline with one purpose per section.
3. Apply the rhythm loop: context → problem → code → explanation → gotcha → next step.
4. Start each section with evidence, example, or scene — never with a definition.
5. Expand only where the next sentence earns its place.
6. Remove anything that sounds templated, self-congratulatory, or like it was written by a committee.

## Structure Guidance

### Technical Guides
- Open with what the reader will be able to do after reading (outcome-first)
- TL;DR block at the top for articles over 800 words
- Use code or terminal examples in every major section
- Follow every code block with explanation + gotcha
- End with an opinionated takeaway, not a soft summary

### Essays / Opinion Pieces
- Start with tension, contradiction, or a sharp observation
- Keep one argument thread per section
- Use examples that earn the opinion — not examples that just illustrate it

### Newsletters
- Keep the first screen strong
- Mix insight with updates, not diary filler
- Use clear section labels and easy skim structure

## Quality Gate

Before delivering, verify:
- [ ] Factual claims are backed by provided sources — nothing invented
- [ ] Filler and corporate language have been removed
- [ ] Voice matches the supplied examples or Rafa fingerprints if applicable
- [ ] Every section adds new information — no padding
- [ ] Code blocks appear before explanations, not after
- [ ] Platform formatting rules are applied (LinkedIn vs dev.to vs newsletter)
- [ ] Closing is opinionated — not a soft summary or a weak CTA
- [ ] No items from the Banned Patterns list survived