# 📖 HTML Book Builder

**Ask for a topic. Get a book that actually teaches it — researched, interactive, and yours forever.**

Most AI explanations are improvised in one breath and gone when the chat ends. This skill makes Claude work like an author instead: research the topic from real sources, design the book like a teacher, write it, fact-check it adversarially, and hand you **one single HTML file** you can keep, open offline, print, or send to anyone.

## What you get

One `.html` file — no internet needed after delivery, no accounts, no trackers. Inside:

- **A real table of contents** with your position highlighted as you read
- **Full-text search** — find any word in the book instantly
- **Quizzes that teach** — wrong answers are the *actual misconceptions* people have, and choosing one triggers feedback that corrects that exact confusion
- **Tap-to-define key terms** plus a generated glossary
- **Diagrams drawn directly into the page** for every major concept — no image files
- **A hands-on widget** — a calculator, simulator, or interactive chart where you change the inputs and see what happens
- **Focus mode**, plus light/dark themes and text size that are remembered between visits
- **A sources section** — every fact traceable to where it came from
- Readable even with JavaScript off; prints cleanly to PDF

## How it works

When you ask for a book, the skill walks through a ten-phase pipeline. In plain words:

1. **Orient** — a few quick searches to understand the topic's shape
2. **Tell, then ask** — it explains the modes below in plain language, then asks a few questions (audience, depth, scope) with sensible defaults, so you can just say "go"
3. **Set the goal** — what should you be able to *do* after reading?
4. **Plan the research** — always including two special angles: what any serious treatment of the topic must cover (so nothing essential is missing), and how people actually *learn* this topic (documented misconceptions and sticking points)
5. **Research in parallel** — multiple research agents launched at once, every fact returned with a source and date
6. **Build the dossier** — one document of verified findings; nothing enters the book unless it's in there
7. **Blueprint backward** — objectives and quiz questions are written *before* any prose, the same way good course designers work
8. **Write** — every chapter follows the same evidence-based template: hook problem → learn in small chunks → worked examples → try it yourself → mastery quiz
9. **Verify adversarially** — a separate fact-checker agent that did *not* write the book tries to break it: traces every claim, recomputes every number, audits coverage
10. **Deliver** — one file, plus an honest note about what was checked and fixed

## The five modes

You choose how deep the research goes (the skill recommends one and explains why):

| Mode | What you get | When |
|---|---|---|
| **Basic** | A one-page essentials sheet, ~5-minute read — skips the full book apparatus | You're in a hurry |
| **Quick** | A compact full book, light research | Simple or timeless topics |
| **Standard** | A full book, solid research | Most topics |
| **Deep** | A full book, heavy research | Technical, contested, or high-stakes topics |
| **Ultimate** | Research recurses into every subtopic until nothing new surfaces, with "learn more" expansions throughout the book | Books that really matter. Slow and expensive — it warns you first |

Every mode keeps the same honesty rules: every claim sourced, every number recomputed, no invented facts.

## Why it teaches well

The design isn't taste — it's built on learning research: retrieval practice beats rereading, so the book quizzes you constantly; pretest questions beat plain objectives, so chapters open with questions; worked examples come before independent tries; misconceptions are confronted head-on rather than avoided. The evidence (with citations) lives in [`references/learning-science.md`](references/learning-science.md) and [`references/book-design.md`](references/book-design.md).

## Try these prompts

> "Make me an HTML book about how mortgages work — I'm buying my first home"
>
> "Build an interactive guide to prompt engineering for my team, Standard mode"
>
> "Turn my lecture notes into a study page with quizzes" *(attach the notes)*

## What's in this folder

- `SKILL.md` — the instructions Claude follows (the skill itself)
- `references/research-pipeline.md` — research agent templates and verification rules
- `references/book-design.md` — how expert authors structure teaching material, with citations
- `references/learning-science.md` — the cognitive science behind each feature, with citations
- `references/example-compound-interest-book.html` — an example book to imitate for craft (it predates the current spec, as noted in SKILL.md)

## Install

```bash
npx skills add sbina6/learning-skills
```

Or for Claude Desktop / Cowork: use [`install/html-book-builder.skill`](../install/html-book-builder.skill) from this repo — add it in Claude settings under Capabilities → Skills.

Works best where Claude has web search and can run parallel agents (Claude Code, Cowork); it has built-in fallbacks when it can't.
