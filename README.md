# 🧠 Learning Skills for Claude

**Teach yourself anything. Forge any idea into a plan.**

Two free, open-source skills that upgrade Claude from "answers your question" to "builds you something that lasts." A skill is a folder of instructions Claude reads to get much better at one specific job — install once, then just ask normally.

| Skill | What it does |
|---|---|
| 📖 **[HTML Book Builder](html-book-builder/)** | Ask for any topic → get a complete interactive book as a single HTML file: researched from real sources, with search, quizzes, diagrams, and a hands-on widget. Works offline, forever. |
| 🔥 **[Idea Forge](idea-forge/)** | Bring a fuzzy idea → Claude interviews you in short rounds, thinks hard between them, and grows one living plan document until *you* say it's done. |

Each skill has its own page (click the names above) explaining exactly how it works.

## Install

**Claude Code** (also works with Cursor, Codex, and other agents):

```bash
npx skills add sbina6/learning-skills
```

**Claude Desktop / Cowork:** download the ready-made skill file from the [`install/`](install/) folder (`html-book-builder.skill` or `idea-forge.skill`), then add it in your Claude settings under Capabilities → Skills.

**Manual:** copy the `html-book-builder/` or `idea-forge/` folder into your agent's skills directory (for Claude Code: `~/.claude/skills/`).

## Which one do I want?

- "I want to *understand* something — compound interest, transformers, wine, anything" → **HTML Book Builder**
- "I have an idea and it's still fuzzy — an app, a business, a project" → **Idea Forge**
- They pair well: forge the idea first, then build a book to learn what the idea needs.

## Try it

After installing, just talk normally:

> "Make me an HTML book about how mortgages work"
>
> "I have an idea for an app that helps neighbors share tools — help me develop it"

## Contributing

Found a bug, or made either skill better? Issues and pull requests are welcome — that's the point of putting these here.

## License

[MIT](LICENSE) — use, copy, change, and share freely, including commercially.
