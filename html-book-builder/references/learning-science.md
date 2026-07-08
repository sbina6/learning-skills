# Learning Science — evidence base for the HTML Book Builder

Why each feature exists, with citations. Use this to ground design choices and to build a "Sources" list when a book makes evidence-based claims. Where evidence is contested, it says so.

## 1. How memory works (cognitive foundations)

- **Three processes — encoding, storage, retrieval** (Atkinson & Shiffrin, 1968). New material passes through **working memory** before consolidating into **long-term memory**.
- **Working memory is tiny.** Miller (1956) said "seven, plus or minus two"; Cowan (2001) revised it to about **four** chunks once rehearsal is blocked. The exact number is contested; the practical point is robust — present only a few new things at once and **chunk** them.
- **Cognitive Load Theory** (Sweller). Total load = intrinsic (material) + extraneous (presentation) + germane (useful effort). Cut **extraneous** load — clutter, split attention, redundancy — to leave room for learning.
- **Schemas** (Bartlett, 1932). New facts stick when they attach to existing knowledge; use analogies and callbacks to activate prior knowledge.
- **Forgetting curve** (Ebbinghaus, 1885; replicated Murre & Dros, 2015). Memory drops steeply then levels off; each successful recall flattens it.

→ **Design:** chunk content, declutter, one idea at a time, place labels beside diagrams, open sections with a familiar hook.

## 2. What actually works (study techniques)

- **Retrieval practice / testing effect** (Roediger & Karpicke, 2006): self-testing beat rereading ~**61% vs ~40%** recall after a week, despite rereading feeling more productive.
- **Spacing / distributed practice** (Cepeda et al., 2006, meta-analysis): spread-out study beats cramming; the optimal gap grows with the target retention interval.
- **Interleaving** (Rohrer & Taylor, 2007): mixing problem types boosts later tests, though benefits are conditional (weaker for low-similarity or purely rule-based material; Firth et al., 2021).
- **Elaboration & self-explanation**; **dual coding** (Paivio): words + visuals create two memory traces.
- **Dunlosky et al. (2013)** utility ranking: HIGH = practice testing, distributed practice; MODERATE = elaborative interrogation, self-explanation, interleaving; LOW = highlighting, rereading, summarization. The most *popular* methods are among the least effective.
- **Active learning** (Freeman et al., 2014, PNAS): raised exam scores and cut failure rates from ~34% to ~22%.
- **Desirable difficulties** (Bjork, 1994): techniques that feel harder now (testing, spacing, interleaving) build durable learning. Distinguish fleeting *performance* from real *learning*.

→ **Design:** embedded quizzes, "recall first" reveals, interleaved/cumulative quiz questions (later chapters re-test earlier material — this is how the book operationalizes spacing), "explain why" prompts.

## 3. Why ordinary studying fools people

- **Illusion of competence / fluency** (Koriat & Bjork, 2005): rereading makes text feel fluent, and we mistake that smoothness for mastery.
- **Screen overconfidence** (Ackerman & Goldsmith, 2011): on screens, readers predicted higher scores, studied less, and scored lower than on paper — a metacognitive problem, not a perceptual one.

→ **Design:** honest feedback (quiz scores), progress and reading-time cues, recall checks that expose what you can't actually retrieve.

## 4. Designing to learn (multimedia + information architecture)

- **Multimedia learning** (Mayer): words + pictures beat words alone, via dual channels of limited capacity. Principles: **coherence** (cut decoration), **signaling** (headings, bold, arrows), **redundancy** (don't narrate identical on-screen text), **spatial/temporal contiguity** (labels beside the picture), **segmenting** (learner-paced chunks; strong effect), **pre-training** (teach key terms first).
- **Split-attention effect** (Chandler & Sweller, 1991): integrate related text and graphics.
- **Worked examples** (Sweller & Cooper, 1985); fades with the **expertise-reversal effect** (Kalyuga et al., 2003).
- **Chunking** (NN/g); **progressive disclosure** (Nielsen, ~2 levels); **F-pattern scanning** (NN/g) — people scan, so front-load and signal.
- **Hypertext costs** — cognitive overhead and "lost in hyperspace" (Conklin, 1987); too many links can hurt comprehension (DeStefano & LeFevre, 2007). More navigation is not always better.

→ **Design:** sticky TOC + scroll-spy, collapsible sections, clear heading hierarchy, scannable layout, inline-SVG diagrams with adjacent labels, restrained linking.

## 5. Print vs screen (and how to win)

- **Screen-inferiority effect** for deep reading (Delgado et al., 2018, 54 studies, ~171k readers, g ≈ −0.21; replicated Clinton, 2019, g ≈ −0.25). The gap appears for **informational** text, not narrative; it *grew* over time; it widens under time pressure.
- **Notes:** longhand beat verbatim laptop note-taking for understanding (Mueller & Oppenheimer, 2014); replication is mixed (Morehead et al., 2019).
- **The gap is malleable:** it shrinks or vanishes with active engagement and no time pressure — e.g. generating keywords/summaries after a delay (Lauterman & Ackerman, 2014). Paging tends to beat endless scrolling.
- **Where digital clearly wins:** full-text search, hyperlinked cross-references, embedded multimedia, self-testing, adjustable text/accessibility (resizable, dyslexia-friendly, screen-reader/read-aloud), instant updates, always available.

→ **Design:** capture digital's strengths while mitigating its weaknesses — distraction-free single column, focus mode, deliberate pacing, built-in active engagement, progress cues, deep-reading typography.

## Source list (for citing in a book's footer)

- Roediger & Karpicke (2006), testing effect — https://journals.sagepub.com/doi/abs/10.1111/j.1467-9280.2006.01693.x
- Cepeda et al. (2006), spacing — https://pubmed.ncbi.nlm.nih.gov/16719566/
- Rohrer & Taylor (2007), interleaving — http://uweb.cas.usf.edu/~drohrer/pdfs/Rohrer&Taylor2007IS.pdf
- Dunlosky et al. (2013), technique utility — https://www.aft.org/ae/fall2013/dunlosky
- Freeman et al. (2014), active learning — https://www.pnas.org/doi/abs/10.1073/pnas.1319030111
- Bjork (1994), desirable difficulties — https://en.wikipedia.org/wiki/Desirable_difficulty
- Koriat & Bjork (2005), illusion of competence — https://iipdm.haifa.ac.il/images/publications/Asher_Koriat/2005-%20Koriat%20Bjork%20JEPLMC%20(KBA).pdf
- Miller (1956) & Cowan (2001), working memory — https://pmc.ncbi.nlm.nih.gov/articles/PMC2864034/
- Sweller, Cognitive Load Theory — https://link.springer.com/article/10.1007/s10648-019-09465-5
- Ebbinghaus replication (Murre & Dros, 2015) — https://pmc.ncbi.nlm.nih.gov/articles/PMC4492928/
- Mayer, multimedia principles — https://pressbooks.pub/learningenvironmentsdesign/chapter/mayer-applying-the-science-of-learning-evidence-based-principles-for-the-design-of-multimedia-instruction/
- DeStefano & LeFevre (2007), hypertext load — https://www.sciencedirect.com/science/article/abs/pii/S0747563205000658
- Nielsen Norman Group — chunking https://www.nngroup.com/articles/chunking/ ; progressive disclosure https://www.nngroup.com/articles/progressive-disclosure/
- Delgado et al. (2018), print vs screen — https://www.sciencedirect.com/science/article/pii/S1747938X18300101
- Ackerman & Goldsmith (2011), screen overconfidence — https://newiipdm.haifa.ac.il/wp-content/uploads/2015/05/Ackerman-Goldsmith-2011-JEP-AppliedMetacognitive-Regulation-of-Text-Learning-on-Screen-vs-on-Paper.pdf
- Lauterman & Ackerman (2014), closing the gap — https://static.trogu.com/documents/articles/palgrave/references/lauterman%20overcoming%20screen%20inferiority%20in%20learning%20and%20calibration.pdf
- Mueller & Oppenheimer (2014), note-taking — https://journals.sagepub.com/doi/abs/10.1177/0956797614524581
