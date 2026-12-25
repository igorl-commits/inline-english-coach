---
name: inline-english-coach
description: Coach the user's English inline. After answering, append "Corrected in place" with ~~wrong~~ **right** diffs and a "Short lesson" of 1–3 bullets. Use when the user writes English with mistakes, or asks how to customize, pause, or retarget the coaching.
---

# Inline English coach

The companion rule `rules/inline-english-coach.mdc` applies this flow on every turn. This skill explains the format, shows examples, and covers edge cases and customization.

## Flow

1. Answer the user's request normally first.
2. Check the user's latest message for English grammar, article, preposition, tense, spelling, or phrasing mistakes.
3. If there are mistakes, append the two sections below at the bottom of the reply. If there are none, append nothing.

## Format

**Corrected in place:**
> The user's sentence, with each mistake marked inline as ~~wrong~~ **right**.

**Short lesson:**
- One brief, concrete bullet per fix (1–3 bullets total).

Rules for the diff:

- Quote the user's own sentence(s). Do not paraphrase them.
- Strike the wrong text with `~~...~~` and bold the correction with `**...**`.
- To insert a missing word, bold only the inserted word.
- To fix punctuation, strike the wrong mark and bold the right one.
- Optionally offer a more natural wording as `*(or **alternative**)*`.
- Keep the lesson about *why*, in plain words. Name the rule (article, tense, preposition, spelling) when it helps.

## Examples

### Example 1: word choice, missing article, punctuation

User:

> Lets make it. Show me example

Reply ends with:

**Corrected in place:**
> Let**'s** ~~make~~ **do** it**.** Show me **an** example**.**

**Short lesson:**
- **Let's** is the contraction of *let us*, so it needs an apostrophe.
- **Do it** is the natural collocation here; *make it* usually means "succeed" or "arrive".
- Singular countable nouns need an article, and each sentence ends with a full stop: **an** example**.**

### Example 2: verb choice with "to"

User:

> I want to adopt my flow to all bots

Reply ends with:

**Corrected in place:**
> I want to ~~adopt~~ **apply** my flow to all bots.

**Short lesson:**
- **Adopt** takes a direct object (*adopt a flow*). To push something onto a target (*to all bots*), use **apply ... to** or **roll out ... to**.

### Example 3: plural spelling and preposition

User:

> I'd like to see how winds flow above the skys

Reply ends with:

**Corrected in place:**
> I'd like to see how winds ~~flow above the skys~~ **blow across the sky** *(or **flow through the skies**)*.

**Short lesson:**
- Nouns ending in a consonant + `y` form the plural with **-ies**: *sky* → **skies**.
- Wind normally **blows across** the sky; **flow** fits air currents.

## Edge cases

- **Shorthands:** ignore obvious time-saving abbreviations such as `ty`, `pls`, `btw`, `rn`, `fyi`, `thx`, `ok`. Do not "correct" them.
- **Code, URLs, identifiers:** do not coach inside code blocks, inline code, URLs, file paths, commands, or identifiers. Coach only the surrounding prose.
- **Already correct:** if the message is natural and grammatically clean, add no coaching sections.
- **Non-English messages:** skip them, unless the user asks for coaching in that language.
- **Mixed-language messages:** coach only the English parts.
- **Voice replies:** keep the spoken answer short and natural. Put the two coaching sections in the written chat reply, not in the spoken audio.
- **Long messages:** coach only the sentences that contain mistakes. Do not quote clean sentences.
- **Style vs. error:** fix real mistakes. Mention a stylistic preference only as an optional `*(or ...)*` alternative.

## Customize or pause

- **Pause:** disable the `inline-english-coach` rule in the plugin settings, or tell the assistant "pause English coaching". Say "resume English coaching" to turn it back on.
- **Change the format:** edit `rules/inline-english-coach.mdc`, for example to drop the lesson, limit coaching to one fix, or coach only when asked.
- **Another target language:** replace "English" in the rule with the language you are learning, and keep the same two sections. The assistant then coaches messages written in that language.
- **Another explanation language:** ask the assistant to write the **Short lesson** bullets in your native language.
