# Research Pipeline — workstreams, agent templates, dossier, verification

Operational detail for Phases 4–6 and 9 of SKILL.md. The templates are starting points — adapt the specifics to the topic, keep the structure and the rules.

## Depth scaling

| Depth | Workstreams | Searches per agent | When to recommend |
|---|---|---|---|
| Basic | One wave of 2–4 tight agents, no loops | 3–4 | Reader wants the essentials fast; output is a one-page sheet, not a full book |
| Quick | 2–3 (canon + pedagogy, +1 content if needed) | 3–5 | Evergreen or mathematical topics; low factual risk; reader wants a primer |
| Standard | 4–6 | 5–8 | Most topics |
| Deep | 6–8+ | 8–12 | Technical, contested, fast-moving, or high-stakes topics; reader will act on the content |
| Ultimate | Unlimited — recursive waves until convergence | As many as needed | Never recommended; explicit opt-in only, after the token warning. Books that really matter |

Scale honestly: a Quick run still produces a canon and a dossier — it is smaller, never sloppier. If mid-research a topic turns out more treacherous than expected (conflicting sources, safety implications), tell the reader and suggest upgrading depth.

## Workstream taxonomy

Always present, at every depth:

1. **Structure & canon** — what must any serious treatment cover, and in what order?
2. **Pedagogy** — how do people learn this topic; where do they fail?

Choose the rest to fit the topic:

3. **Content areas** — one workstream per major sub-topic cluster (the bulk of Standard/Deep runs).
4. **Facts & figures** — current numbers, prices, dates, statistics, versions. Anything that can go stale gets a dated source.
5. **Examples & cases** — real worked examples, case studies, before/after stories to retell.
6. **Practice & tools** — how practitioners actually apply this; common workflows; what beginners should try first (feeds the widget and capstones).

## Agent prompt templates

Launch all agents in one turn so they run in parallel. Every prompt ends with the same output contract.

### Canon agent (structure & canon)

```
Research what any serious treatment of [TOPIC] must cover. Use WebSearch ([N]+ searches).
Find: university syllabi and course outlines; tables of contents of the 2-3 most
respected books on it; model curricula or standards bodies if the field has them
(e.g. ACM curricula); "what to learn" roadmaps from respected practitioners.
Return:
1. CONCEPT INVENTORY — every concept/skill a complete treatment includes, one line each,
   marked [CORE] (appears in nearly every source) or [COMMON] (appears in several).
2. DEPENDENCY NOTES — which concepts must precede which, and why.
3. SCOPE BOUNDARIES — what respected treatments deliberately EXCLUDE as adjacent topics.
[OUTPUT CONTRACT]
```

### Pedagogy agent

```
Research how people learn [TOPIC] — not how people learn in general.
Use WebSearch ([N]+ searches).
Find: documented misconceptions and common errors (search "[TOPIC] common misconceptions",
"[TOPIC] mistakes beginners make", instructor writeups, education research if it exists);
where learners typically get stuck; the order experienced teachers introduce ideas and why;
analogies and mental models teachers report working; anything known to be counter-intuitive.
Return:
1. MISCONCEPTIONS — each: the wrong belief, why it is tempting, the correction. These become
   quiz distractors and the pitfalls section, so state them in a learner's voice.
2. STICKING POINTS — where learners stall, and what unblocks them.
3. TEACHING SEQUENCE — the order that works, with rationale.
4. ANALOGIES — models that help, plus known limits of each analogy.
[OUTPUT CONTRACT]
```

### Content agent (one per content workstream)

```
Research [SUB-TOPIC] as part of a teaching book on [TOPIC] for [AUDIENCE].
Use WebSearch ([N]+ searches). Prefer primary and authoritative sources; note publication
dates; when sources conflict, report both sides with their sources.
Cover: the core explanation an educated layperson could follow; key numbers, formulas, or
rules with their origins; 1-2 real examples or cases retellable in the book; current state
if the area moves fast.
[OUTPUT CONTRACT]
```

### Output contract (append to every agent prompt)

```
FORMAT — return structured markdown:
- FINDINGS: each as | claim | source (author/org, year, URL) | date accessed | confidence
  (high = multiple independent sources or primary source; medium = single credible source;
  low = weak sourcing, flag it) |
- NUMBERS: every figure with its formula or measurement origin and its assumptions.
- Do not report a claim you cannot source. No invented citations. Under [~900] words.
```

## The dossier (Phase 6)

Merge agent reports into one document — keep it as a working file beside the build, structured:

```
# Research dossier: [TOPIC]
## Research goal          (from Phase 3, verbatim)
## Concept inventory      (canon agent output, merged + deduplicated, [CORE]/[COMMON] tags kept)
## Dependency order       (linearized; the blueprint consumes this)
## Scope boundaries       (what this book deliberately excludes, and why)
## Pedagogy               (misconceptions, sticking points, sequence, analogies)
## Findings by area       (all content findings, conflicts resolved with a note on which
                           source won and why; losers kept, struck through, for the verifier)
## Numbers table          (every figure: value, formula/origin, assumptions, source, date)
## Source register        (every source: title, author/org, URL, date accessed, what it backs)
## Checkpoint log         (Ultimate mode only: one entry per reasoning checkpoint — see below)
```

Rules:

- **No claim in the book without a dossier entry; no dossier entry without a source.**
- Low-confidence findings are cut or explicitly attributed in the book ("one study suggests…") — never stated as settled fact.
- A fact you cannot verify gets cut, not hedged. An honest gap ("reliable figures don't exist") beats a confident invention.
- Resolve conflicts at synthesis time, not at writing time — prefer primary over secondary, recent over old, and note the resolution.

## Verifier agent (Phase 9)

Spawn with the finished HTML and the dossier. It must not be the author; its job is to break the book, not admire it.

```
You are an adversarial fact-checker and curriculum auditor. You did not write this book;
assume it contains errors and find them. Inputs: the book (HTML) and its research dossier.

1. CLAIM TRACE — extract every factual claim, number, statistic, date, and named source
   from the book. For each: find its dossier entry. No entry, or a mismatch with the
   entry = FLAG.
2. RECOMPUTE — for every number with a formula, recompute from the stated assumptions
   (write and run a small script when a sandbox is available). Mismatch = FLAG.
3. CONSISTENCY — check prose examples against the interactive widget's model: same
   formula, same conventions, same results for the same inputs. Any drift = FLAG.
4. ALIGNMENT AUDIT (two-way):
   a. Every [CORE] concept in the dossier inventory appears in the book at its assigned
      ring depth (big idea = full treatment / important = direct / familiar-only = mention).
      Missing or under-depth = FLAG.
   b. Every book section traces back to the inventory or the reader's stated scope.
      Orphan sections = FLAG (bloat).
5. PEDAGOGY CHECK — quiz distractors correspond to documented misconceptions from the
   dossier; feedback actually corrects the misconception it targets. Generic filler
   distractors = FLAG.

Return: a numbered flag list — location in the book, what is wrong, the evidence, and the
minimal fix. End with PASS (no flags) or FAIL (flags listed). Do not fix anything yourself.
```

Fix every flag, rerun the verifier if the fixes were substantial, then run the technical self-check in SKILL.md. If subagents are unavailable, run this checklist yourself in a separate pass — as a hostile reviewer, claim by claim against the dossier, not from memory.

## Basic mode (the fast path)

The efficiency mode: a one-page essentials sheet, not a full book. Spend the minimum that still buys honesty — parallel agents make it fast in wall-clock time even though total work is small.

### The Basic wave — 2–4 agents, one turn, no loops

1. **Essentials agent** (always) — replaces canon + content:

```
Identify the essentials of [TOPIC] for a total beginner. Use WebSearch (3-4 searches:
respected introductions, syllabi, plain-language treatments written by experts).
Return:
1. THE 5–9 MUST-KNOW CONCEPTS — for each: a plain-language explanation (2-3 sentences)
   and one concrete example. Order them so each builds on the previous.
2. THE ONE-SENTENCE VERSION — the whole topic in one honest sentence.
3. THE BEST MENTAL MODEL — the single analogy or picture experts use with beginners,
   with its limits.
[OUTPUT CONTRACT]
```

2. **Pedagogy-lite agent** (always) — the standard pedagogy template capped at 3–4 searches, returning only the top 2–3 misconceptions and the #1 sticking point.
3. **Facts agent** (only if the topic carries volatile numbers — prices, versions, statistics) — the standard content template scoped to current figures.

### What Basic keeps and what it drops

Keeps, non-negotiable: the mini-dossier with every claim sourced; numbers recomputed; honest gaps stated; quiz distractors drawn from the found misconceptions.

Drops: waves and checkpoints (one synthesis pass is enough at this scale), the verifier agent (the author runs the hostile pass), learn-more trees, mastery gates, and the full book apparatus.

**The escape hatch:** if mid-run the topic proves too big or treacherous for a fair one-pager — the essentials agent returns fifteen "must-knows", or sources conflict on fundamentals — say so and offer Standard instead of shipping a false simplification.

## Ultimate mode (explicit opt-in only)

The mode above all depth tiers. Offer it in Phase 2 with the warning — *not recommended: it burns a very large number of tokens and takes far longer* — and never recommend it or silently escalate into it. The reader chooses it knowingly, for books that really matter.

The contract: **no fixed budgets.** As many agents, waves, and loops as the topic needs — for research and for building. But unlimited is not aimless: every loop ends on **convergence** (it stopped producing new value), never on a preset count, and every loop must justify itself at a checkpoint. Unlimited budget, zero waste.

### Recursive decomposition in waves

Topics contain subtopics, which contain subtopics. Ultimate mode researches the tree, not just the crown:

- **Wave 1:** the standard workstreams (canon, pedagogy, content areas, facts, examples).
- **Checkpoint**, then **Wave 2:** one agent per subtopic that earned deeper treatment — using the same templates with [TOPIC] set to the subtopic, plus a mini-canon instruction ("what must any treatment of this subtopic cover?").
- **Checkpoint**, then **Wave 3+:** sub-subtopics that are still paying for themselves.
- **Stop when a wave converges:** it returns no new [CORE]/[COMMON] concepts and mostly confirms what the dossier already holds. Depth of the tree follows the topic's real structure — some branches go three levels, others stop at one.

### Reasoning checkpoints (the anti-scramble layer)

Between every wave, and before every phase transition, stop and reason in writing — this is what keeps a huge run coherent instead of scrambled:

1. **Dedupe** — merge findings that multiple agents returned in different words.
2. **Reconcile** — resolve every contradiction now; record which source won and why.
3. **Prune** — kill branches and findings that don't serve the Phase 3 research goal. Nothing unnecessary survives a checkpoint.
4. **Gap list** — what the goal still needs that no agent has returned.
5. **Next-wave plan** — which subtopics get agents, which get only a learn-more mention, which die.

Write each checkpoint's outcome into the dossier's Checkpoint log, so the verifier can audit not just the facts but the decisions.

### Build and verification loops

- **Chapter drafts** may be delegated to parallel builder agents, each receiving the blueprint plus its chapter's dossier slice. **One integrator assembles the single HTML file** — one voice, one convention set, one CSS/JS system. Integration is where scrambling happens; the integrator re-reads every seam.
- **Read-through loop:** after integration, read the whole book start to finish as a reader would; fix; repeat until a full pass produces no changes.
- **Verification loop:** verifier → fix → verifier until PASS, each rerun receiving the previous flag list to confirm fixes landed.

### The learn-more tree (Ultimate's reader-facing payoff)

Every major concept in the book carries a nested **"Learn more"** expansion built from the recursive research: subtopic deep-dives inside topics, sub-subtopics inside those where the waves went deeper — typically 2–3 levels. Rules:

- Each expansion is self-contained (one idea), sourced from the dossier like all other content, and written to the same standard — not leftovers.
- Build with nested `<details>`/`<summary>` so the tree works offline, prints sensibly, and survives JS-off.
- The main reading path stays the clean three-ring core; Ultimate doesn't bloat the thread, it moves ring-2/ring-3 depth *into* expansions instead of cutting it.
- The alignment audit extends into the tree: a canon concept covered inside a learn-more block counts as covered at that depth; expansions that trace to nothing get pruned.

## No-subagent fallback (Phases 5 and 9)

Without subagents: run each workstream yourself, sequentially, using the same prompts as self-instructions and the same output contract; halve the search counts rather than the rigor — fewer workstreams done properly beat many done shallowly. The dossier rules and the verification pass are unchanged; only the parallelism is lost.
