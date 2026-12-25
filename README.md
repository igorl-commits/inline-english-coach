# Inline English Coach

A Cursor / Grok Bot plugin that coaches your English inline, on every message.

The assistant answers your request normally first. If your English message has grammar, article, preposition, tense, spelling, or phrasing mistakes, it appends a corrected version of your own sentence and a short lesson at the bottom of the reply.

## Example

**You write:**

> I want to adopt my flow to all bots

**The assistant replies:**

> Done — the flow is now applied to all bots.
>
> **Corrected in place:**
> > I want to ~~adopt~~ **apply** my flow to all bots.
>
> **Short lesson:**
> > - **Adopt** takes a direct object (*adopt a flow*). To push something onto a target (*to all bots*), use **apply ... to** or **roll out ... to**.

The coach skips obvious shorthands (`ty`, `pls`, `btw`, `rn`, `fyi`), code, URLs, identifiers, messages that are already clean, and messages that are not in English.

## What's included

- `rules/inline-english-coach.mdc` — always-on rule that runs the coaching on every turn.
- `skills/inline-english-coach/SKILL.md` — format guide, examples, edge cases, and customization (pause, change format, other target language).

## Installation

### Cursor Marketplace

Search for **inline-english-coach** in the Marketplace and install it. (Listing depends on marketplace review.)

### From GitHub

Add or import the repository `https://github.com/igorl-commits/inline-english-coach` as a plugin, or clone it into your local plugins folder:

```bash
git clone https://github.com/igorl-commits/inline-english-coach.git ~/.cursor/plugins/local/inline-english-coach
```

### Local folder

Copy the plugin files into:

```text
~/.cursor/plugins/local/inline-english-coach/
```

Then reload the app and enable the plugin under **Customize**.

## Customize

- Pause: disable the rule, or say "pause English coaching".
- Other language: edit the rule to name the language you are learning.
- Details: see `skills/inline-english-coach/SKILL.md`.

## License

Licensed under **MITNC-1.0** (MIT + No Claude). See [LICENSE](LICENSE). License text source: https://github.com/the-shop/mitnc.
