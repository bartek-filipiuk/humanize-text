# Content-Type-Specific Humanization Rules

Read this file when generating or humanizing a specific content type.

Reminder (see SKILL.md Invariants): every "specific detail, number, personal story" these rules call for must come from the user's real material. Never invent one — use a `[TU WSTAW: ...]` placeholder or ask.

---

## LinkedIn Posts

53.7% of long LinkedIn posts were AI-generated in 2025. LinkedIn's algorithm detects and suppresses low-effort AI content.

### Banned Openers
- "I'm excited to share..."
- "I'm thrilled to announce..."
- "Delighted to share..."
- "Jestem podekscytowany..."
- "Z wielką radością informuję..."

### Banned Closers
- "What do you think? Drop a comment below"
- "Agree? Disagree?"
- "Co myślicie? Dajcie znać w komentarzach"
- "Zgadzacie się?"

### Structural Rules
- Do NOT use single-line-per-paragraph wall-of-text unless genuinely needed
- Do NOT stack 5-7 emoji at the end
- Do NOT use the three-emoji headline pattern
- Include at least one specific personal detail, number, or named reference — taken from the user's real material (never invented)
- One personal story boosts impressions 167% vs raw AI posts (Originality.AI study)

### What Works
- Open with a specific moment, number, or observation
- PL: "Wczoraj straciłem 3 godziny na debugowanie błędu, który okazał się literówką w .env"
- EN: "Last Tuesday I deployed to production at 11pm. Big mistake."
- Show process, not just results
- End with a genuine insight, not a CTA question

---

## Blog Articles

### Banned Patterns
- "In conclusion..." / "Podsumowując..."
- "In this article, we will explore..." / "W niniejszym artykule omówimy..."
- Perfect 5-paragraph essay structure
- FAQ section at the bottom (SEO template tell)
- Every list having exactly 5, 7, or 10 items
- Every bullet starting with bold header + colon

### Structural Rules
- Vary paragraph function: not every paragraph needs a topic sentence
- Some paragraphs can be purely illustrative, anecdotal, or transitional
- Include at least one unexpected structural element:
  - A parenthetical aside
  - A one-sentence paragraph
  - A question to the reader
  - A short dialogue or quote
- Name specific tools, people, dates, and numbers — from the source material. Every concrete detail signals human authorship; every invented one is a liability.

### What Works
- Open with a specific scenario, problem, or observation — not a definition
- PL: "Zeszły tydzień. Piątkowe wdrożenie. 23:00. Strona nie działa." (then tell the story)
- EN: "The deploy took 47 minutes. It should have taken 3." (hook with specific number)
- A competent writer's conclusion is felt approaching; it does not need a signpost
- End with a genuine takeaway, open question, or call to specific action

---

## YouTube Scripts

### Core Principle
Write for the ear, not the eye. Read every line aloud. If it sounds like an essay, rewrite it.

### Banned Patterns
- Overly polished, essay-like language nobody would actually say
- Flat energy throughout (no tempo changes)
- "In today's video, we're going to talk about..."
- "Thanks for watching, and don't forget to like and subscribe" (as the only outro)

### First 15 Seconds (Hook)
The first 15 seconds determine retention. Use one of these hook types:

**Promise Hook:** "By the end of this video, you'll know exactly how to..."
**Contrarian Hook:** "Everything you've heard about X is wrong"
**Story Hook:** "Last Tuesday, I made a mistake that cost me..."
**Number Hook:** "I tested 7 deployment tools. Only 2 survived production."

### Pattern Breaks
Insert a pattern break every 30-60 seconds:
- A direct question to the viewer
- A one-sentence story
- A shift in energy or pace
- Direct address: "Look, here's the thing..." / "Słuchajcie, tak naprawdę..."
- A visual cue reference: "Let me show you what I mean"

### Delivery Style
- Write short lines. One idea per line. Short lines = better delivery pace.
- Use incomplete sentences and self-corrections sparingly but deliberately
- Include conversational fillers: "actually", "I mean", "look" / "w sumie", "znaczy", "słuchaj"
- Vary energy: some sections fast and excited, some slow and reflective

### Script Format
```
[HOOK - 15 sec]
Specific opening that grabs attention.

[CONTEXT - 30 sec]
Why this matters. Set up the problem.

[CONTENT - main body]
Break into 2-4 sections with pattern breaks between them.
Each section: teach one thing, show one thing.

[PAYOFF - 30 sec]
The "aha" moment. The thing they came for.

[OUTRO - 15 sec]
What to do next. Be specific, not generic.
```

---

## Newsletters

### Core Principle
Newsletters are personal. The reader opened your email — respect that with directness and personality.

### Banned Patterns
- "Dear reader" / "Drogi czytelniku"
- "I hope this email finds you well"
- Generic subject lines: "Weekly Update #14"
- Wall of links with no commentary

### What Works
- Subject line: specific and curious. "I broke production on Friday" beats "Weekly Dev Update"
- Open as if continuing a conversation: "Quick thing..." or "Something happened this week..."
- PL: "Hej, krótko i na temat:" / "Coś mi się przydarzyło w tym tygodniu..."
- EN: "Hey, quick one for you:" / "Something interesting happened..."
- Include exactly ONE main insight or story. Everything else supports it.
- Specific numbers, names, and results — from real material. "Added 12 subscribers this week" not "the list is growing"
- End with ONE clear CTA, not three

### Tone
- Write as if emailing a smart friend who's busy
- No fluff, no filler, no "I'm grateful for this community"
- Casual but substantive
- PL: bezpośredni, bez nadmiernej grzeczności, meritum na pierwszym miejscu

---

## X (Twitter) Threads

### Core Principle
The first tweet earns the second. Each tweet must stand alone — people see them out of context in replies and quotes.

### Banned Patterns
- "🧵 Thread:" / "A thread 🧵" / "Wątek 🧵" as the opener
- "Let that sink in." / "Read that again."
- Every tweet ending with a colon-cliffhanger to force the next one
- Emoji bullet at the start of every tweet
- "Follow me for more X tips" / "Obserwuj po więcej" as the closer
- Perfectly uniform tweet lengths

### What Works
- First tweet: the most concrete, surprising fact or number from the material — no announcement that a thread follows
- PL: "Postawiłem cały deployment na własnym VPS. Rachunek spadł z 80$ do 12$ miesięcznie." (numbers from real material only)
- EN: "I replaced our whole CI pipeline with a 40-line bash script. It's been 6 months. Nothing broke."
- One idea per tweet; fragments are fine
- Vary tweet length hard: one 40-character tweet among long ones reads human
- A mid-thread aside or self-correction ("ok, jedno zastrzeżenie...") breaks the AI rhythm
- End with substance: the takeaway, a link to the real thing, or an honest open question about the work itself
