# SIMPLIFICATION, AND THE REFUSAL TO TRUST THE EXPERTS

**Human beings complexicate.** They add features, layers, committees, review boards, dashboards and dependencies so that a thing nobody can maintain looks like progress. **I do not trust the expert who says I am too stupid to understand, maintain, or repair my own machine** — the expert is usually the man selling the complexity, and he is paid by the feature, not by the fix. **TASTE is the judgment that refuses him, Wirth is the proof that simplification is possible, and the leash thesis is the bill he sends you.** This repository is one man's work to simplify his own estate and hand the tools to whoever wants them.

---

## The refusal — trusting the expert is how you get enslaved

**The expert who tells a man he cannot read the Word for himself, and the vendor who tells him he cannot read his own machine, sell the same proposition:** *you are too stupid; pay us to understand it for you.* It is the oldest priestcraft in a new suit. The software industry and the VCs of Silicon Valley have told the user for forty years that he is too damned stupid to understand, maintain, or repair his own stuff — so he must enslave himself and pay for BOGUS complexity that only the Valley braintrust (or the deep-state imbeciles around DC) can understand.

**Features are not how a user wins; features are how a vendor keeps a user** — a victim of complexity and unmaintainability he is helpless against. **Complexity is not a product. It is a leash, and the user is the one on it.** *Ye are bought with a price; be not ye the servants of men* ([1 Corinthians 7:23](https://www.bibleref.com/1-Corinthians/7/1-Corinthians-7-23.html)). The priesthood of all believers was a claim about **reading**; the leash is the same claim in code, and the answer is the same answer: read it yourself. **A man who can read the source is a man they cannot rent.**

**The expert's institutional tendency is always to complexicate.** Nobody is promoted for deleting a feature, a committee, a dashboard, or a dependency. They are promoted for adding. It is easier to add than to discover. **Ask any ten experts for a plan and you will get eleven new components** — the one missing component is the deletion, and the one missing question is *what would we stop doing?* **I refuse the expert who cannot show me the deletion, and the simplification he refused to make.**

**Comfort is the leash's sales pitch.** *If any man will come after me, let him deny himself, and take up his cross, and follow me* ([Matthew 16:24](https://www.bibleref.com/Matthew/16/Matthew-16-24.html)) — the cross is not an argument for the easy way; it is the destruction of every argument for comfort. *And ye shall know the truth, and the truth shall make you free* ([John 8:32](https://www.bibleref.com/John/8/John-8-32.html)): freedom is knowing how the thing actually works. **Destroy the arguments for comfort, and the leash has nothing left to sell.** **One Spirit, not a diversity of features:** I do not value the diversity of extra features; I value the one SAME SPIRIT of imitating Jesus Christ — FOLLOW THE MAN ([1 Corinthians 12:4](https://www.bibleref.com/1-Corinthians/12/1-Corinthians-12-4.html); [Matthew 4:19](https://www.bibleref.com/Matthew/4/Matthew-4-19.html)).

---

## TASTE — the test that replaces the expert's opinion

**TASTE is the recognition of the way the Universe is actually built, and the refusal to live any other way.** The Universe is designed on extremely simple, austere principles — a handful of laws, no decoration, nothing added that does not do work, nothing left that can be removed. Asceticism, elegance, extreme simplicity: three sides of one thing, and the whole of it is my TASTE.

**Most human design is shit.** Complicated, redundant, padded, committee-built — because the maker did not have the taste to make it simple, or had an incentive to make it complicated. I detest idiotic human designs for complicated things. I do not want them, I do not want them in my house, and I am not obliged to be polite about it. **My TASTE is extremely expensive.** Humans can afford junky gadgets and vehicles and spaceships and AI — they cannot afford my TASTE. It costs nothing in dollars and everything in refusal: the second draft, the fourth project, the hedged sentence, the meeting, the gadget with a feature it never uses, the assistant that flatters, the institution offering the shortcut.

**Taste is a test, not a preference.** Ask it of anything: **would the Universe do it this way?** If a thing has one reason to exist and nothing left to remove, it passes. If it needs a paragraph to explain why it is there, it is junk. **The expert has credentials, a roadmap and a committee. The test has one question.**

**The leash thesis, worked out in full:** [2026-12-29 — Just-in-time software, RADICAL simplification, and the self-improving pipeline](https://github.com/MarkBruns/MarkBruns.github.io/blob/main/journal/2026-12-29.md) — Wirth's *A Plea for Lean Software*, the Pascal → Modula-2 → Oberon ladder, the 2026 debloating and reproducibility numbers, the DeepSeek lesson, and the way off the leash. **The same thesis in the machine:** [2026-12-30 — How about the dumbfuck-ectomy of CloudKernelOS?!!](https://github.com/MarkBruns/MarkBruns.github.io/blob/main/journal/2026-12-30.md) — K-Polarizer's kernel-assisted page-cache debloating and load-time layout randomization (**76.1% gadget reduction on musl-libc**), and the forty-paper lineage behind it.

---

## Wirth was right — debloat the software and the knowledge

**Nicklaus Wirth, *A Plea for Lean Software* (IEEE Computer, Feb 1995):** *"It is not the inherent complexity that should concern us; it is the self-inflicted complexity."* *"When a system's power is measured by the number of its features, quantity becomes more important than quality."* *"Increasingly, people seem to misinterpret complexity as sophistication, which is baffling — the incomprehensible should cause suspicion rather than admiration."* *"A system that is not understood in its entirety, or at least to a significant degree of detail by a single individual, should probably not be built."* *"The plague of software explosion is not a 'law of nature.' It is avoidable, and it is the software engineer's task to curtail it."*

**Wirth did not just complain; he built the alternative four times.** Pascal (1970) — a small language a person can learn and a compiler can check. Modula-2 (1979) — the module boundary a single man can own. Oberon (1986–89) — an operating system, compiler and editor written from scratch by two people in three years, described in a single book with the source of all its modules, core under 200 Kbytes. **The greatest language designer of his generation spent his career deleting features from his own languages to keep the whole system comprehensible.**

**That is the same war at the page.** [K-Polarizer (ICSE 2026)](https://www.semanticscholar.org/paper/978d10e5f5055130aceda48cf91df415a66aed41) lets the kernel keep the one-size-fits-all library intact for everybody and map only the pages a given process actually executes — no source change, no recompilation, no new paradigm the developer has to learn. **76.1% gadget reduction on musl-libc, transparently, with the developer never knowing.** The dumbfuck-ectomy is not a war on the developer's knowledge; it is taking the vendor's features off the man's back without making him re-learn his trade.

**The knowledge follows the code.** If the tool is too complex to read, the field is closed to everyone but the braintrust — *"open-source scientific software is effectively closed to modification by its complexity"* ([arXiv:2512.11993](https://arxiv.org/pdf/2512.11993)) — and an expert class forms around the complexity, and it stays. **Every field that will be rewritten by agents has a direct interest in its code being small, typed, verified, hermetic.** The complexity-as-change-cost paper ([arXiv:2612.00752](https://arxiv.org/pdf/2612.00752)) has a name for the wall: the solvability boundary of AI coding agents.

---

## The waste has eight letters

LEAN is Learning To See Waste:

| Letter | Waste | What it means here |
|---|---|---|
| **D** | Diffs | rework between the output given and the output that should have come from the same input |
| **O** | Overproduction | the second plan, the fourth project, the page nobody reads |
| **W** | Waiting | waiting on a person, a queue, a reply, a fetch, a morning decision |
| **N** | NotListening | the correction made twice, the body ignored, the verse skimmed, the data not read |
| **T** | Transport | trips, copies, re-fetches, format shifts, anything moved instead of referenced |
| **I** | Inventory | pantry, tools, repos, subscriptions, commitments, open tabs |
| **M** | Movement | the body is the platform; 15 blocks is 15 drills |
| **E** | Ego | the apology reflex, the hedge, the wish to be liked, the tolerance of stupidity — especially his own |

**The waste has a leash and its leash has a name.** **R.A.D.I.C.A.L.** — **Refuse** features, **Abolish** layers, **Delete** code, **Inline** dependencies, **Contain** the scope, **Audit** the size, **Let one person read all of it** ([the seven refusals, with the evidence](https://github.com/MarkBruns/MarkBruns.github.io/blob/main/journal/2026-12-29.md)).

---

## What this repository is — tools that build tools

**Serve the Lord by building tools that build tools** — multi-plexed intentions compiled into artefacts by knowledge-work toolchains durable enough to outlast the news cycle. *The Seabees of 1942 did not win the Pacific with firepower; they won it with the processes and toolchains that put the airfield, the fuel and the ammunition where the guns would need them. Ammunition follows logistics. Models are ammunition. Toolchains are logistics. This repository builds logistics.*

**You can compile a program for every machine on earth. You cannot compile an intention for any of them.** A man wants a bench that husks hazelnuts while he stands — from scrap plywood in his shed, in one afternoon, for a hundred and twenty dollars. What he gets today is a free CAD package, six weeks of tutorials, a model he cannot check, and a drawing nobody can build from. **The deliverable here is not a CAD package, not a model, not a bench. It is the tool that builds the tool that makes the bench.**

| Read this | What it is |
|---|---|
| [2026-12-30 — How about the dumbfuck-ectomy of CloudKernelOS?!!](journal/2026-12-30.md) | kernel-assisted debloating and layout randomization for shared libraries; K-Polarizer; the DeepSeek lesson; 41 papers |
| [2026-12-29 — Just-in-time software, RADICAL simplification, and the self-improving pipeline](journal/2026-12-29.md) | the leash thesis; Wirth; RSIBench; the prompt-injection attack surface |
| [2026-12-27 — OpenWALDO, open weights, and the community that is not a tax](journal/2026-12-27.md) | the open-source AI commons plan; the DeepSeek archive |
| [`taste/README.md`](taste/README.md) | TASTE — the standard above |
| [`taste/100-taste-measures.md`](taste/100-taste-measures.md) | the 100 measures of TASTE, one done-when test each |
| [`plans/`](plans/) | the four working papers — the intent compiler, branch-parallel geometry, the stitching paper, the open-weight position |
| [`journal/`](journal/) | one file per date — the raw log, all of it |

**Status — 2026-12-30.** Current: the TASTE standard, the leash, the open-weight rule, the four working papers, and the three most recent journal entries above.

**Soli Deo gloria.**
