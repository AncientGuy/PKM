# Projects, Areas, Resources, Archive Architecture

**P.A.R.A.** (Projects, Areas, Resources, Archive) organizes this mdBook's `src` directory: the top-level
chapters are the four containers. The book is a PKM about PKM, so it is filed by the same rule it
describes.

Every issue that arises gets its own self-contained `issue#.md` page in **1.Projects** until it is
dispositioned, and `SUMMARY.md` is the only thing that makes it public.

| Folder | What lives there | Status |
| :---- | :---- | :---- |
| **1.Projects** | New issues; short-term, under-a-week work | *under HEAVY construction* |
| **2.Areas** | Larger ongoing efforts that stay open, maybe indefinitely | *usable, under ongoing development* |
| **3.Resources** | Curated references and material that is done | *stable, as good as complete* |
| **4.Archive** | Dismissed after some effort — the Area 51 parking lot | *kept for information, not for use* |

A Project or Area that outgrows this book graduates to its own repository; the Resources page keeps
the link.

# **Knowledge Management For PrePrints**

Pre-print archives (arXiv, bioRxiv, medRxiv) trade veracity for velocity. The gatekeeping that peer
review used to do is now the reader's job, and the sheer volume of unevaluated claims turns a
professional opportunity into chronic information exhaustion. The answer is not triage; it is
deliberately building an external repository of your own conclusions so the brain is free for
imagination, synthesis and creation.

This report argues that a researcher who combines Tiago Forte's **Building a Second Brain** with a
local-first stack and a deliberate public practice gets more than a filing cabinet: an engine for
accelerating research, generating insights, and building a reputation outside the usual metrics.
The burden that pre-prints shift onto the individual is met by internalizing the review process.

## **BASB and the Pre-print Ecosystem**

### **Chapter 1: Architecting the Second Brain for Scholarly Inquiry**

#### **1.1 The CODE Framework in a Research Context**

**Capture: a systematic intake funnel.** Set up RSS feeds per subject category and keyword/author
search, and query the arXiv API for matching metadata on a schedule. The guiding principle is not
comprehensiveness but **resonance**: capture only what is genuinely surprising, useful or directly
yours, or the Second Brain becomes a digital junkyard and you have spent your future self's time.

**Organize: PARA by actionability.** The innovation is that a paper is not filed by what it is
*about* — "Genetics", "Immunology" — but by how it will be *used*:

- **Projects** — actionable, deadline-bound work: "Literature review for grant X", "Manuscript on Y".
- **Areas** — ongoing responsibility without an end date: the research field, lab management, teaching.
- **Resources** — topics of interest with no live project: a statistical method, a tangential paper.
- **Archive** — completed or dormant work, kept and moved out of the way.

**Distill: progressive summarisation.** Layer 1 is the note: abstract, metadata, DOI, link, first
highlights. Layer 2 bolds the key sentences. Layer 3 highlights the critical points inside the bold.
Layer 4 is a one- or two-sentence summary in your own words at the top. Each pass makes the note
cheaper to re-enter at whatever depth you need.

**Express: recombination.** Writing a paper or a grant shifts from a blank page to assembling notes
you already distilled. The Express layer also covers public forms — blog posts, threads, collaborative
reviews.

#### **1.2 The Atomic Note as the Quantum of Knowledge**

One note, one discrete idea. Not one note per paper: separate notes for the hypothesis, the
methodological innovation, the critique of the statistics, the result in Figure 3. Each carries
metadata — source, DOI, authors, tags — and links to related notes. The links are the point: they turn
a collection into a network, and the network is where novel hypotheses come from.

### **Chapter 2: The Technical Substrate — Markdown, Rust, Git**

The choice of technology is a philosophical commitment, not an implementation detail.

- **Markdown** — plain text, readable in any editor, owned by no vendor, still readable in decades.
- **A Rust static site generator (mdBook)** — builds in under a second; static HTML out; no database,
  no third-party server, works offline. A book structure (chapters, sections, table of contents) is
  the right shape for a research corpus. Notion and hosted GitBook buy convenience with sovereignty.
- **Git** — complete history of what you thought and when you changed it; reversion of bad edits;
  small atomic commits that match atomic notes; branches so drafting stays off the published main.

---

## **Part II: Five Models for a Pre-print Investigation System**

Five non-exclusive strategies, from broad private surveillance to wide public outreach. Where they
differ is depth of private analysis versus breadth of public engagement.

| Model | Primary goal | BASB focus | Collaboration | Tech complexity | Ideal user |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Pre-print Digest** | Broad authority by field surveillance | Automated Capture, rapid Distill→Express | Public broadcast; low intensity | Low–medium: scripting for automation | Established researcher, science communicator, newcomer to a field |
| **Deep Dive** | Rigorous literature review for a high-stakes project | Selective Capture, intensive Distill, iterative Express | Targeted annotation; medium | Low: theme customisation | PhD candidate, postdoc, grant or review author |
| **Heuristic Filter** | Transparent collaborative quality assessment | Structured Distill from heuristics; Express as formal assessment | Asynchronous peer review modelled on code review; high | High: full Git/GitHub workflow | Meta-science, reproducibility, journal club |
| **Emergent Synthesis** | Novel interdisciplinary hypotheses | Broad Capture, dense linking in Distill, speculative Express | Thinking aloud in public; low–medium | Medium: link visualisation | Tenured or independent researcher hunting breakthroughs |
| **Pedagogical Pathway** | Translate research into education | Distill as translation; Express as structured tutorials | Closed loop with learners; medium | Low: stock mdBook | Educator, mentor, science communicator |

### **Chapter 3: The "Pre-print Digest" Model: Automated Curation and Public Dissemination**

The researcher becomes a trusted curator: scan the archives, publish a weekly digest of the most
significant new papers with brief commentary.

- **Capture** — scripts query the arXiv/bioRxiv APIs on a daily schedule for keywords, authors and
  categories; RSS and journal alerts feed the same funnel. Metadata auto-formats into a Markdown file
  in `Resources/Triage`.
- **Organize and Distill** — a weekly block processes the triage folder. Titles and abstracts first;
  the interesting ones move to a Project folder (`Projects/Digest-Week-34`) and get one atomic note
  with a one-paragraph summary and a sentence of "why it matters".
- **Express** — the week's notes compile into one digest document; mdBook renders it as a new chapter
  of a public book, deployed to GitHub Pages by Actions on push.

**Collaboration** is ambient: post the URL, thread the best paper, watch what draws replies. Replies
and quotes are captured back as notes, so public expression feeds private knowledge, which improves
the next expression.

### **Chapter 4: The "Deep Dive" Model: Focused Literature Review as a Living Project**

For one high-stakes project — a thesis chapter, a grant, a systematic review. The Second Brain is a
project space, not a surveillance tool, and the literature review becomes a living public document.

- **Capture** — manual, deliberate, selective. The researcher builds a curated collection, not a net.
- **Organize** — everything in one Project folder (`Projects/NSF-Grant-2025-Background`), co-located.
- **Distill** — the heaviest step: atomic notes per paper on hypothesis, design, results, statistics,
  limitations, future directions, progressively summarised over sessions and densely interlinked.
- **Express** — one long `literature_review.md` serving as the project index, updated as new pre-prints
  are analysed; mdBook renders it and the notes as a navigable site.

**Collaboration** is targeted: share the URL with an advisor, lab mates, a program officer, not the
public. Add the Hypothesis embed script to the mdBook theme so invited readers can annotate sentences
and figures in place — comments anchored where the problem is, rather than in one email with
high-level remarks. A private Hypothesis group keeps it confidential.

### **Chapter 5: The "Heuristic Filter" Model: Quality Assessment and Collaborative Vetting**

Confronts the veracity problem directly: a transparent, collaborative framework for judging a
pre-print, modelled on code review.

- **Distill** through a stored set of heuristics: author and institutional track record (mindful of
  bias against early-career researchers), openness and transparency cues (data, code, pre-registration),
  methodological soundness (clear hypothesis, designed experiment, controls), independent verification,
  citation relevance and currency.
- **Express** as a structured `assessment.md` that steps through each heuristic with evidence.

**The pull request for peer review**, on GitHub:

1. **Issue** — propose the pre-print for vetting; let people signal interest.
2. **Branch** — `review/smith-et-al-2025`, containing the drafted assessment.
3. **Pull request** — opened against main, @-mentioning two or three trusted reviewers.
4. **Review** — collaborators read the diff, comment on specific lines, ask for clarification.
5. **Merge** — the assessment joins the public corpus, with the whole discussion preserved.

| Component | Role | Configuration |
| :---- | :---- | :---- |
| **mdBook** | Public knowledge base | Builds from main; renders merged assessments |
| **Git** | Version control | `review/*` branch per assessment |
| **GitHub repo** | Collaboration hub | Hosts the source; all activity happens here |
| **GitHub Issues** | Triage and discussion | Propose pre-prints; argue before drafting |
| **GitHub PRs** | Formal review interface | Line comments, suggestions, approval |
| **GitHub Actions** | Automation | On merge to main: `mdbook build`, deploy to Pages |

### **Chapter 6: The "Emergent Synthesis" Model: Zettelkasten for Novel Hypothesis Generation**

The Second Brain as an interconnected network rather than a library, tuned for serendipity.

- **Capture** — broad and interdisciplinary: an immunologist captures network theory, a historian
  captures quantitative biology. Seeded into Resources.
- **Organize and Distill** — extremely atomic notes, each conceptual part of a paper in its own file,
  with explicit bi-directional links to existing notes. Over time a dense non-hierarchical web.
- **Express** — deliberately get lost in the network; follow link chains; when a cluster suggests a
  connection, write a **Synthesis Note**: a short speculative essay that states the emergent idea and
  the research question it implies.

**Collaboration** is thinking in public. Publish the Synthesis Notes as explorations, not findings,
and ask the community whether the line of thought is interesting, already done, or missing a critique.
The feedback is captured back as notes and linked to the Synthesis Note.

**Technical** — mdBook plus a build-time Backlinks section at the foot of each page, listing every
note that links in, so the network is navigable in both directions. PARA handles high-level filing;
the dense link web handles the structure.

### **Chapter 7: The "Pedagogical Pathway" Model: Transforming Research into Educational Resources**

The act of translation: turning a jargon-laden pre-print into a lesson.

- **Capture** — papers chosen for pedagogical potential, not just research relevance.
- **Organize** — each resource is a Project (`Projects/Module-Explaining-AlphaFold`).
- **Distill** — translation, not summary. For each component: what is the core idea in the simplest
  terms, what is a good analogy, how is it visualised, what prerequisite knowledge is required?
- **Express** — a module in mdBook: Background Concepts, The Central Problem, The Core Innovation,
  A Step-by-Step Walkthrough, Why This is a Breakthrough. mdBook's book structure is already a lesson
  structure.

**Collaboration** is a closed loop with a specific audience — a graduate seminar, a journal club, a
group of undergraduates — tasked with reviewing for **clarity**, not accuracy, and flagging every
confusing passage. Simple version: a shared document. Structured version: GitHub Issues, one per
confusion. Integrated version: Hypothesis, annotating the lesson in place. The learners get material
more current than any textbook; the researcher gets the refinements that only teaching produces.

---

## **Conclusion: Integrating the Second Brain into the Scholarly Workflow**

The five models are a portfolio, not a verdict: adopt, adapt or combine them as the project changes.
Broad surveillance for a new field, deep focus for a grant, creative exploration for hypotheses,
structured collaboration for rigour.

The claim under all of it is that a Second Brain built on CODE and PARA with a durable, sovereign
stack is not a filing system or a prettier to-do list. It is an asset that accelerates the loops of
research — learning, synthesis, creation — and, through the Express layer, converts private
intellectual labour into public reputation and contribution. AI summarisation, concept extraction and
semantic search will automate the early summarisation layers and suggest connections, which makes the
case stronger rather than weaker: the human-machine partnership augments the same cycle.

#### **Sources**

[BASB overview — Forte Labs](https://fortelabs.com/blog/basboverview/) ·
[What is BASB](https://www.buildingasecondbrain.com/) ·
[PARA method](https://web-highlights.com/blog/master-your-second-brain-part-1-how-to-use-the-para-method/) ·
[arXiv](https://arxiv.org/) · [arXiv API](https://info.arxiv.org/help/api/index.html) ·
[bioRxiv](https://www.biorxiv.org/) · [medRxiv](https://www.medrxiv.org/) ·
[RSS for literature](https://fraserlab.com/philosophy/rss_how_to/) ·
[mdBook](https://github.com/rust-lang/mdBook) · [Zola](https://www.getzola.org/) ·
[Git workflows](https://git-scm.com/docs/gitworkflows) ·
[GitHub code review](https://github.com/features/code-review) ·
[Hypothesis](https://www.carleton.edu/its/services/learning/hypothesis/) ·
[Pre-print credibility survey](https://pmc.ncbi.nlm.nih.gov/articles/PMC7657885/) ·
[Heuristics for assessing a publication](https://francescolelli.info/thesis/6-heuristics-for-assessing-the-quality-of-a-publication/)
