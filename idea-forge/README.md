# 🔥 Idea Forge

**Bring a fuzzy idea. Leave with a plan.**

Everyone has ideas — an app, a business, a book, a project. The hard part is the distance between "I have this idea" and "I know exactly what to build first." Idea Forge closes that distance by making Claude do what a great co-founder or editor does: **ask you sharp questions, think hard about your answers, and keep the whole picture in one place** — for as many rounds as it takes.

## How it works

The skill runs one simple loop, forever:

```
INTERVIEW  →  Claude asks you 2–4 questions (tap-to-answer when possible)
REASON     →  it re-reads everything you've said and hunts for
              contradictions, hidden assumptions, and connections
UPDATE     →  it rewrites your idea brief to absorb what it learned
DIGEST     →  it shows you what changed, what it spotted, what's still fuzzy
           →  ...and asks the next questions
```

Three rules make it work:

1. **It never declares your idea "done."** It tells you what the idea is *ready for* ("solid enough to prototype") but keeps digging until *you* end it. No premature congratulations.
2. **The thinking happens between the questions.** Each round, Claude re-reads the entire conversation — so an answer you gave in round 2 can collide productively with something you say in round 7, and it will notice.
3. **Everything lives in one file.** Your idea brief is a single Markdown document that grows richer every round. You can leave, come back next week, hand the file back, and continue exactly where you stopped.

## The brief

The file is named after your idea (like `meal-swap.md`) and tracks its own maturity. Every section carries a marker:

🌱 **sketch** → 🌿 **forming** → 🌳 **solid**

A section is only upgraded when it would survive a skeptic. At a glance, you both can see exactly where the idea is still weak — and that's always where the next questions aim. The brief covers the problem, who it's for, the solution, what makes it different, decisions made (and why), risks, open questions, and next steps.

## What the questions feel like

Not a form. Each round has one *hard* question — the kind that forces a real choice ("You said X in round 2, but this implies Y. Which one gives?") — plus a couple of easier ones that fill in texture. It quotes your own words back to you and never re-asks something you've already answered. When you say "you decide," it makes the call, records it as provisional, and stress-tests it later.

## Try these prompts

> "I have an idea for an app that helps neighbors share tools — help me develop it"
>
> "I want to make something but it's fuzzy — interview me"
>
> "Here's my idea brief from last time — let's keep going" *(attach the file)*

## What's in this folder

- `SKILL.md` — the complete instructions Claude follows. That's it — this skill is a single file.

## Install

```bash
npx skills add sbina6/learning-skills
```

Or for Claude Desktop / Cowork: use [`install/idea-forge.skill`](../install/idea-forge.skill) from this repo — add it in Claude settings under Capabilities → Skills.

Works in any Claude that can hold a conversation; file saving and tap-to-answer questions are used when available, with graceful fallbacks when not.
