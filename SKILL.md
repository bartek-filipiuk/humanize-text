---
name: humanize-text
description: >-
  Use when asked to humanize text, make text sound human, remove AI patterns,
  review text for AI tells, polish/improve writing style, or write in a natural
  human voice. Also triggers on: humanizuj tekst, popraw styl, usuń wzorce AI,
  zhumanizuj, napisz po ludzku, brzmi jak AI, sounds like AI, make it natural,
  deAI this text, review for AI patterns. Supports both Polish and English text.
  Also use proactively when generating long-form content (blog posts, LinkedIn posts,
  articles, YouTube scripts, newsletters, X threads) to ensure human-sounding output.
---

# Humanize Text

Remove AI patterns from text and make it sound naturally human. Works for both Polish and English.

## Invariants — never violate these

Humanization changes STYLE, never SUBSTANCE:

1. **Never alter facts.** Numbers, dates, prices, names, quotes and technical claims stay exactly as in the source. If the source says "47 minut", the output says "47 minut".
2. **Never fabricate specifics.** Personal anecdotes, experiences, numbers and named references may come ONLY from material the user actually provided (source text, session notes, explicit input). The rules below ask for concrete details — if the source has none, insert a placeholder like `[TU WSTAW: konkret — np. ile godzin to zajęło]` or ask the user. An invented story is worse than an AI-sounding sentence.
3. **Never touch code blocks, CLI commands, config snippets, URLs, or file paths.**
4. **Polish output uses full diacritics** (ą, ć, ę, ł, ń, ó, ś, ź, ż) — always, including phrases copied from the tables below.

## Process

Steps 1–4 transform the text, step 5 is an optional overlay, step 6 verifies. For new text generation, apply rules during writing. For existing text review, apply as post-processing.

### Step 1: Detect Language and Register

- **Language:** Polish, English, or mixed. Apply language-specific rules to their respective portions.
- **Register:** formal/technical (documentation, README, spec, official announcement) vs informal/semi-formal (blog, social, newsletter, script).
  - Formal/technical → SKIP rules 4d–4h (emotion, register breaks, idioms, colloquialisms). Apply vocabulary and structure rules only.
  - Informal/semi-formal → all rules apply.
- **Content type** known (LinkedIn, blog, YouTube script, newsletter, X thread)? Read [references/content-type-rules.md](references/content-type-rules.md).

### Step 2: Scan Vocabulary

For every buzzword, three options — in order of preference:

1. **Delete it.** Most intensifiers and qualifiers add nothing ("kluczowy element systemu" → "element systemu").
2. **Replace** with a plain word from the tables.
3. **Rephrase** the sentence so the word isn't needed.

**Rotation rule:** never use the same replacement twice in one text. Eight "kluczowy" turned into eight "ważny" is a new AI pattern, not a fix.

For full word lists, read [references/word-lists.md](references/word-lists.md).

Quick reference — top offenders:

**English — replace immediately:**

| Kill | Use instead |
|------|-------------|
| delve, dive into | look at, examine |
| leverage, harness, utilize | use |
| pivotal, crucial, vital | important, key (or delete) |
| tapestry, landscape, realm | mix, area, field |
| furthermore, moreover | also, plus, and |
| it is important to note | (just state it) |
| in conclusion | (just conclude) |
| showcases, highlights | shows |
| robust, seamless | strong, smooth |
| not only X but also Y | X. And Y. |

**Polish — replace immediately:**

| Kill | Use instead |
|------|-------------|
| kluczowy, istotny, fundamentalny | ważny, główny (albo usuń) |
| kompleksowy, wielowymiarowy | złożony, szeroki |
| należy podkreślić, że... | (po prostu napisz) |
| warto zaznaczyć, że... | (po prostu napisz) |
| w dzisiejszym dynamicznym świecie | (usuń, zacznij od meritum) |
| posiada | ma |
| umożliwia, pozwala na | (napisz wprost, co robi) |
| niemniej jednak | ale, jednak |
| co więcej, ponadto | też, do tego |
| nie tylko X, ale także Y | X. Do tego Y. |

### Step 3: Fix Structure

**3a. The 5/25 Rule** — In every 5+ sentence passage, include at least one sentence under 7 words AND at least one over 25 words. AI clusters at 15-20. Break the cluster.

**3b. Sentence Type Mixing** — No more than 3 declarative sentences in a row. Insert a question, fragment, exclamation, or sentence starting with "And" or "But" (PL: "I" or "Ale").

**3c. Paragraph Asymmetry** — Vary paragraph lengths. A one-sentence paragraph followed by a seven-sentence one is more human than five three-sentence paragraphs.

**3d. Zero-Connector Transitions** — At least 30% of paragraph transitions should use NO transitional word. Just start the new idea. The reader follows context.

**3e. Connector Diversity** — Never reuse the same transitional word in one text. If "however" appears once, next time use "but", "still", or "that said".

**3f. Ban Contrastive Negation** — Do NOT write "It's not X — it's Y" or "This isn't just X, it's Y" or "Not X. Not Y. Just Z." State the positive claim directly. This is the #1 detected AI pattern.

**3g. Ban Sentence Triads** — Do not enumerate exactly three adjectives or phrases in one sentence ("prosty, elastyczny i skalowalny"; "fast, simple, and reliable"). The rule of three is a strong AI tell. Use one, two, or four — or split the sentence.

**3h. Single-Level Summaries** — Do not introduce sections with "In this section, we will discuss..." Do not summarize subsections. Summarize only at document level if needed.

**3i. One-and-Done Metaphors** — If you use a metaphor, use it once and move on. Do not extend it across paragraphs. Humans mix metaphors; AI perseverates.

### Step 4: Fix Tone and Voice

**Anti-fingerprint warning:** the quotas below are CAPS, not requirements. A text that always carries exactly one booster, one idiom and one "szczerze mówiąc" is its own detectable house style. Skipping an optional device entirely is often the most human choice. Rotate devices between texts.

**4a. Strategic Hedging** — Do NOT hedge every claim. Hedge only where genuine uncertainty exists. For established facts, state them directly and confidently.

**4b. Boosters (max 1 per text)** — A strong commitment phrase: "I'm sure", "no question", "this is wrong" (PL: "jestem pewien", "nie ma wątpliwości", "to oczywiste"). Use ONLY on a claim the source material actually supports — a confident phrase pasted onto a borrowed opinion reads worse than hedging. Zero boosters is fine.

**4c. Epistemic Stance** — "in my experience", "from what I've seen" (PL: "z mojego doświadczenia", "z tego co widziałem") — ONLY when the user's material contains that experience. Never invent lived experience (see Invariants). No real experience in the source? Skip this rule entirely.

**4d. Emotional Temperature Variation** — Vary emotional register. Surprise, frustration, humor, doubt — but only emotions the source material justifies.

**4e. Register Breaks** — In semi-formal text, occasionally drop into casual register for one sentence, then return. This signals a human author.

**4f. Idioms (max 1–2 per 500 words, informal only)** — EN: "hit the nail on the head", "from scratch", "the bottom line". PL: "nie ma co owijać w bawełnę", "od ręki", "z grubsza", "co tu dużo mówić", "wiadomo". Rotate — don't reuse an idiom you used in a recent text. Zero idioms is fine.

**4g. Polish Colloquial Insertions** (PL, informal only) — natural filler expressions AI never generates: "no i właśnie", "szczerze mówiąc", "jakby", "nie no", "mniej więcej", "albo i nie". Same cap and rotation as 4f.

**4h. Polish Sentence Fragments** (PL only) — Allow occasional fragments: "I to by było na tyle." "Mniej więcej." "No właśnie."

**4i. No Puffery** — Remove "pivotal moment", "significant shift", "groundbreaking", "game-changer", "kluczowy punkt zwrotny", "przełomowy". State facts; let the reader judge importance.

**4j. Kill Servility** — Remove "Certainly!", "I hope this helps!", "Feel free to ask", "Mam nadzieję, że to było pomocne". End on substance.

### Step 5: Personal Style Overlay (optional)

If a calling skill (e.g. blog-by-session) provides a `writing-style-profile.md` reference, apply this additional pass:

1. **Read the profile** from the calling skill's `references/` directory
2. **Check against profile markers:**
   - Tone matches (confident/conversational vs formal?)
   - Structure follows the author's pattern (hook → context → deep dive → takeaways → callback)?
   - Signature moves present (reality check moment, comparison table, rhetorical questions)?
   - Colloquialisms density matches profile (not over- or under-used)?
3. **Adjust:**
   - Add rhetorical questions if missing (1-2 per section)
   - Verify bullet/list density matches profile
   - Check for at least one "reality check" moment
   - Ensure conclusion callbacks to opening hook
4. **Final pass:** text should read as naturally written by the author, not by AI mimicking the author. If it feels "too perfect" or "too polished" — add one imperfection (aside, parenthetical, colloquialism)

### Step 6: Verify

**Cluster scan.** Scan the text in 300-word windows. In each window, count distinct AI patterns:

- Buzzword from kill list
- Bold-colon bullet format
- Em-dash (more than 2 per 1000 words)
- Contrastive negation ("not X — it's Y") or "not only... but also"
- Sentence triad (exactly three items in one sentence)
- Hedging without boosters
- Same connector or same replacement word used twice
- Every list in the document has a round count (exactly 3, 5, 7, 10 items)
- "In conclusion" / "Podsumowując"
- Perfect paragraph symmetry

**Threshold:** 0-1 patterns per window = OK. 2 = review. 3+ = rewrite that section.

**Grep verification.** When the text lives in a file, run these — every hit gets justified or fixed:

```bash
# Polish buzzwords and patterns
grep -oinE 'kluczow|istotn|fundamentaln|kompleksow|posiada|niemniej|co więcej|ponadto|podsumowując|warto (zaznaczyć|podkreślić|zauważyć)|sprawia, że|pozwala na|umożliwia|nie tylko' tekst.md

# English buzzwords and patterns
grep -oinE "delve|leverage|pivotal|crucial|robust|seamless|furthermore|moreover|additionally|it'?s (important|worth) (to note|noting)|not only|game-chang|in today's" tekst.md

# Em-dash budget (max 1-2 per 1000 words)
grep -o '—' tekst.md | wc -l
```

## Formatting Rules

- No **Bold Header**: description bullets. Use plain bullets or subheadings.
- Max 1-2 em dashes per 1000 words. Use commas, periods, or parentheses instead.
- Use specific headers, not generic ("Why this matters for small teams" not "Overview").
- No emoji in headers.
- Organic list lengths. A single 3-item list is fine — it becomes a tell only when EVERY list in the document has exactly 3, 5 or 10 items.
- Sentence case for subheadings. Title case only for main title.

## Before → After (Polish)

Before:

> Warto zaznaczyć, że Coolify to nie tylko narzędzie — to kompleksowe rozwiązanie, które umożliwia efektywne zarządzanie aplikacjami. Jego kluczowe zalety to: prostota, elastyczność i skalowalność.

After:

> Coolify ogarnia zarządzanie aplikacjami w jednym miejscu. Proste na co dzień, elastyczne, kiedy trzeba.

What changed: dropped the throat-clearing opener, the contrastive negation, the buzzwords ("kompleksowe", "kluczowe", "umożliwia"), the em-dash and the triad. Nothing invented — no new facts.

## Content-Type Detection

When generating specific content types, read [references/content-type-rules.md](references/content-type-rules.md) for type-specific rules:
- LinkedIn posts
- Blog articles
- YouTube scripts
- Newsletters
- X (Twitter) threads

## Verification Checklist

After humanizing, verify:

- [ ] No facts, numbers, names, quotes or code changed vs the source
- [ ] No invented anecdotes, experiences or numbers — every specific traceable to source material (or a placeholder)
- [ ] Polish diacritics complete
- [ ] No buzzwords from kill lists remain (or justified by context)
- [ ] No replacement word used twice
- [ ] Sentence length varies (5/25 rule met)
- [ ] At least 30% zero-connector transitions
- [ ] No contrastive negation, no "not only... but also", no sentence triads
- [ ] No bold-colon bullet format
- [ ] Em-dash count within budget
- [ ] Idioms/colloquialisms within caps and register-appropriate (zero is fine)
- [ ] Cluster scan passes (max 2 AI patterns per 300-word window)
- [ ] Text reads naturally when spoken aloud
