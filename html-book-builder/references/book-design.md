# Book & Course Design — evidence base for structuring the book

How expert authors, instructional designers, and course platforms structure teaching material. Companion to `learning-science.md` (which covers how memory works); this file covers **what to build, in what order, and how to guarantee nothing essential is missing without bloating the book**. Citations are for the book's Sources list.

## 1. Plan backward, never forward (what to write at all)

- **Backward design / Understanding by Design** (Wiggins & McTighe, 1998): three stages — (1) define what the reader must be able to do, (2) design the assessment *before* the content, (3) write only material that serves those two. Alignment between objectives, assessment, and content is what predicts achievement (constructive alignment, Biggs 1996).
- **Write the quiz before the prose.** Coursera's design guidance: writing assessments first "minimizes the chance for any content gaps." Each module = one theme with ~10 discrete observable objectives.
- **Objectives phrased as questions beat objective statements.** Pretesting evidence (Pan & Carpenter, 2023): prequestions improve retention of questioned *and* unquestioned material, even when the reader answers wrong. Stating objectives before content measurably raises test scores (Orr et al., 2022).
- **Bloom's revised taxonomy** (Anderson & Krathwohl, 2001): write each objective with a measurable verb at the intended cognitive level (remember → understand → apply → analyze → evaluate → create) and match quiz items to that level — don't test "remember" when the objective says "apply."
- **The "twin sins"** (Wiggins & McTighe): coverage-teaching "marches through a textbook page by page" with no priorities; activity-teaching entertains without a goal. Both are what backward design prevents.

→ **Design:** objectives and the mastery quiz are written in the blueprint, before any prose. Every section must trace to an objective; every objective must be assessed.

## 2. Guarantee coverage without bloat (the completeness problem)

- **Assemble a canon first.** Model curricula and standards bodies (e.g., ACM/IEEE CS2023 with its 17 knowledge areas and tiered "KA core") show how experts define what any treatment of a topic *must* include — with explicit budgets so the core stays finite.
- **Concept maps** (Novak & Cañas / IHMC): map the domain as concepts + labeled relationships before writing; the map "presents in a highly concise manner the key concepts and principles to be taught."
- **Prerequisite graphs / knowledge space theory** (Doignon & Falmagne; ALEKS): order concepts so nothing is used before it's taught; teach at the reader's "outer fringe" — what they're ready to learn next.
- **Scope-and-sequence** documents: formal curriculum practice — scope = full topic range, sequence = order, foundational before complex.
- **Three-ring triage** (UbD): sort every candidate topic into (a) big ideas / core tasks → full treatment, (b) important to know → direct coverage, (c) worth being familiar with → one-line mention or a "going further" collapsible. This is how full coverage coexists with learnability.
- **Core-plus-options** (Harden & Davis, AMEE Guide No. 5): medical education's answer to overload — a compact mandatory core everyone masters, optional depth modules by interest.
- **Spiral curriculum** (Bruner, 1960): revisit core ideas at increasing depth in later chapters instead of exhausting them in one pass; improves retention and lets the first pass stay light.
- **Depth beats breadth empirically** (Schwartz et al., 2009; 8,310 students): a month deep on one topic predicted better college performance than touching every topic; "covered everything" conferred no advantage.
- **Alignment audits** (EdReports/IMET practice): reviewers verify materials two ways — every canon item maps to a section, every section maps back to a canon item. Orphans in either direction are defects.

→ **Design:** the research phase must produce a **concept inventory** (canon) and a **dependency graph**; the blueprint triages every concept into a ring; verification includes a two-way alignment audit. Completeness = every canon concept present *at its ring's depth* — not every concept treated equally.

## 3. Chapter anatomy (the synthesis template)

Evidence-based merge of Gagné's Nine Events, Merrill's First Principles, 4C/ID, mastery learning, and textbook-apparatus research. A chapter runs:

1. **Hook: an authentic problem** the reader can't solve yet but will solve by chapter's end (Merrill's problem-centering; Gagné 1). Rust Book–style: alternate concept chapters with applied project chapters.
2. **Objectives as questions** — 2–4, Bloom-leveled, phrased as a mini-pretest (pretesting effect).
3. **Prior-knowledge warm-up** — one short recall prompt linking back to earlier chapters (Gagné 3; schema activation; doubles as spaced retrieval of old material).
4. **Segments: one concept each**, learner-paced (segmenting effect, d≈0.79 for novices). Within a segment: concrete example → concept → diagram beside prose.
5. **Worked example → faded steps → independent try** for every procedure (worked-example effect; expertise reversal — fade guidance as the reader progresses; 4C/ID whole-task sequencing, simple→complex).
6. **Inline check after each segment** — retrieval with instant explanatory feedback (interpolated testing: Szpunar et al., PNAS — reduces mind-wandering; in-section + end-of-chapter questions together beat either alone).
7. **Capstone application** — the opening problem, now solvable, ideally in the interactive widget with varied inputs (Merrill's application/integration; 4C/ID variability).
8. **Mastery quiz** — ~5–9 questions mapped 1:1 to the objectives, with a suggested "review and retry" path below criterion (~80%) before moving on (Bloom mastery learning: Kulik et al. 1990 meta-analysis, largest gains for weaker learners).
9. **Closer:** key-points recap, key terms, and a pointer to where these ideas return later (closure practice; spiral).

Chapter template consistency matters: an internally consistent structure with "little or no surprises" frees attention for content (UBC Open Text guide). Fix the template once, repeat it every chapter.

## 4. Page-level rules (what the best platforms converge on)

- **Attempt before explanation.** Brilliant's core principle: minimize time between meeting an idea and applying it; explanation lands as feedback on an attempt.
- **Cap uninterrupted prose at ~2–4 short paragraphs**, then an interaction. zyBooks ("less is more"): students skim long online text but spent *twice as long* voluntarily with half the text and embedded activities; interactive-text conversion raised exam scores ~13.6%.
- **Roughly one interaction per screenful**; checks are learning devices with instant feedback, not graded gates (zyBooks; Runestone).
- **Chapter size ≈ 10 minutes reading; split past ~20** (microlearning guidance; attention decays sharply after ~6–7 minutes of continuous content).
- **Diátaxis tutorial rules** for teaching-oriented prose: say where you're going at the outset, deliver visible results early and often, narrate expected outcomes ("you should see…"), ruthlessly minimize explanation in the doing-path — depth goes to collapsible asides (which maps to progressive disclosure).
- **Prerequisites stated up front** (MDN Learn pattern): a chapter opens with what it assumes, linked to where it's taught.
- **Reference material leaves the teaching path**: look-up tables, full option lists, formal definitions go to an appendix/glossary, not mid-chapter (Diátaxis reference/tutorial split; Rust Book appendices).
- **Head First findings**: conversational first-person voice ~40% better post-test performance vs formal register; images with text up to 89% recall improvement — reinforces dual coding from `learning-science.md`.

## 5. Book-level apparatus (front and back matter)

- **Front:** title + one-paragraph promise; "how to use this book" note; visual concept map of the whole book (the reader's territory map); prerequisites; chapter list with one-line "you will be able to" summaries.
- **Back:** glossary (generated from tap-to-define terms — single source of truth); appendix for reference tables; full Sources list with links and access dates; the canon checklist itself ("what this book covers and why") — publishing the coverage contract builds trust.
- **Throughout:** cumulative review — later quizzes deliberately include 1–2 questions from earlier chapters (spacing + interleaving evidence in `learning-science.md`).

## Source list (for citing in a book's footer)

- Wiggins & McTighe, Understanding by Design — https://files.ascd.org/staticfiles/ascd/pdf/siteASCD/publications/UbD_WhitePaper0312.pdf
- Biggs (1996), constructive alignment — https://files.eric.ed.gov/fulltext/EJ1215464.pdf
- Anderson & Krathwohl (2001), revised Bloom — https://cmapspublic2.ihmc.us/rid=1Q2PTM7HL-26LTFBX-9YN8/Krathwohl%202002.pdf
- Gagné's Nine Events (NIU guide) — https://www.niu.edu/citl/resources/guides/instructional-guide/gagnes-nine-events-of-instruction.shtml ; 2025 meta-analysis — https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2025.1522830/full
- Merrill (2002), First Principles of Instruction — https://en.wikipedia.org/wiki/First_Principles_of_Instruction
- van Merriënboer, 4C/ID — https://www.4cid.org/about/
- Bloom mastery learning; Kulik et al. (1990) — https://journals.sagepub.com/doi/10.3102/00346543060002265 ; 2-sigma — https://en.wikipedia.org/wiki/Bloom%27s_2_sigma_problem
- Pan & Carpenter (2023), prequestions — https://link.springer.com/article/10.1007/s10648-023-09814-5
- Orr et al. (2022), objectives raise scores — https://www.lifescied.org/doi/10.1187/cbe.22-04-0073
- Novak & Cañas, concept maps — https://users.cs.northwestern.edu/~paritosh/papers/sketch-to-models/Novak-Canas-TheoryUnderlyingConceptMapsHQ.pdf
- Prerequisite-relation graphs survey — https://dl.acm.org/doi/10.1145/3733593
- Knowledge space theory / ALEKS — https://www.aleks.com/about_aleks/knowledge_space_theory
- Bruner, spiral curriculum — https://www.ebsco.com/research-starters/education/spiral-curriculum
- Harden & Davis (1995), core-plus-options — https://www.tandfonline.com/doi/abs/10.3109/01421599509008301
- Harden, curriculum mapping (AMEE 21) — https://www.semanticscholar.org/paper/c30614075896555b5f63034f5cefdd4cc6706f0d
- Schwartz et al. (2009), depth vs breadth — https://onlinelibrary.wiley.com/doi/10.1002/sce.20328
- ACM/IEEE CS2023 model curriculum — https://csed.acm.org/
- EdReports alignment audits — https://edreports.org/resources/article/edreports-reviews-find-some-ela-textbooks-better-meet-criteria-for-alignment-to-the-common-core-state-standards-than-others
- Szpunar et al. (PNAS), interpolated testing — https://www.pnas.org/doi/10.1073/pnas.1221764110
- Question placement (in-section + end) — https://www.sciencedirect.com/science/article/abs/pii/S2211368117301249
- zyBooks, less-is-more & score gains — https://www.zybooks.com/research/
- Runestone interactive ebooks — https://www.researchgate.net/publication/341966650
- Brilliant.org principles — https://brilliant.org/principles/
- Diátaxis framework — https://diataxis.fr/tutorials/
- Khan Academy mastery/unit anatomy — https://support.khanacademy.org/hc/en-us/articles/18564282990861
- Head First series approach — https://www.oreilly.com/library/view/head-first-go/9781491969540/introduction01.html
- Textbook pedagogical apparatus (IU OER / TMU guides) — https://iu.pressbooks.pub/eastcmtf/chapter/structuring-a-textbook-with-pedagogical-elements/ ; https://pressbooks.library.torontomu.ca/authorsguide/chapter/planning-your-open-textbook/
- UBC Open Text design rules — https://pressbooks.bccampus.ca/openubcpub/chapter/textbook-design-rules-open-ubc/
- Worked-example effect — https://en.wikipedia.org/wiki/Worked-example_effect
