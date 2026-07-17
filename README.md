# humanize-text

A Claude Code skill that removes AI writing patterns from text. It changes style and leaves substance alone: facts, numbers, names, quotes and code blocks stay exactly as they were in the source. Works for Polish and English.

The skill runs a six-step pass over the text. It kills buzzwords from replacement tables covering roughly 150 words in both languages, breaks up the uniform 15–20 word sentences that language models cluster around, bans the patterns detectors flag first (contrastive negation, sentence triads, bold-colon bullets), and caps stylistic devices so the output does not develop a detectable house style of its own. The last step is verification. Grep commands and a 300-word cluster scan check the result, section by section.

It never invents anecdotes, experiences or numbers to sound human. When a rule calls for a concrete detail and the source has none, you get a placeholder to fill in, or a question.

## Install

For all your projects:

```bash
git clone https://github.com/bartek-filipiuk/humanize-text.git ~/.claude/skills/humanize-text
```

For a single project:

```bash
git clone https://github.com/bartek-filipiuk/humanize-text.git .claude/skills/humanize-text
```

Restart Claude Code (or start a new session) and the skill is picked up automatically.

## Usage

Ask in plain language:

- "humanize this text"
- "make this sound less like AI"
- "review this draft for AI patterns"
- "usuń wzorce AI z tego tekstu"
- "zhumanizuj ten wpis"

The skill also triggers on its own when Claude generates long-form content such as blog posts, LinkedIn posts, newsletters, YouTube scripts or X threads.

## What's inside

- `SKILL.md` holds the process: invariants, the six steps, formatting rules and the verification checklist
- `references/word-lists.md` has the full replacement tables (EN + PL), banned patterns, colloquialisms and grep scan lists
- `references/content-type-rules.md` adds per-type rules for LinkedIn, blog, YouTube script, newsletter and X thread

## License

MIT. This README was itself passed through the skill before publishing.
