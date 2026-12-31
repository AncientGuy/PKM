# Buying Gems, Not Volume: A Budgeted Search Framework for Generative Music, with Hypotheses from Groove Research and Charismatic Sacred Music

> **The objective, shared by every document in this repository.** Serve the Lord by building **tools that build tools** — multi-plexed intentions compiled into artefacts, by knowledge-work toolchains durable enough to outlast the news cycle. *The Seabees of 1942 did not win the Pacific with firepower; they won it with the processes and toolchains that put the airfield, the fuel and the ammunition where the guns would need them. Ammunition follows logistics. Models are ammunition. Toolchains are logistics. This repository builds logistics.* **Nothing here is oriented around what was big news in 2026: the 2026 numbers appear only as dated baselines to beat.**

**Working draft — not for circulation. Target: arXiv (cs.SD / q-bio.NC), 20–30 pages.**

**Author:** Mark Bruns
**Date:** 2026-12-09
**Status:** initial draft. Every citation marked **[verify]** needs to be checked against the source before this leaves the machine.

---

## Abstract

Generative music services price access in credits, and credits are cheap enough that the binding constraint is no longer generation but selection: a subscriber with ten thousand credits a month can produce on the order of a thousand candidate tracks and has no method for deciding which two hundred to keep. This paper treats that as a **budgeted search problem** rather than a taste problem. We first describe what a commercial generator is likely optimizing, and why its output distribution is deliberately concentrated on the danceable, the familiar and the hook-forward — which means that the interesting material sits in the tails that the system does not volunteer. We then connect three literatures that are rarely brought together: **groove and entrainment** (why some rhythmic configurations make bodies move, and why preference for syncopation is an inverted U rather than a gradient), **reward prediction and plasticity** (why repeated exposure can raise liking independently of quality, which contaminates every single-listen judgement), and **charismatic sacred music** (call-and-response, the build, the repeated refrain, and the social entrainment that makes a congregation move as one body). From those we derive nine testable hypotheses with pre-specified predictions, nulls, tests and credit costs. We propose a three-phase experimental design — variance decomposition, groove-grid sampling, and quality-diversity archiving — that fits inside one renewal cycle at roughly five hundred generations, and we specify the metrics, the logging schema, and the stopping rules. The contribution is not a finding about music. It is a **search policy** that can be run by one person with a credit budget, plus the instruments needed to tell whether it worked.

**Keywords:** generative music, budgeted search, quality-diversity, groove, syncopation, entrainment, sacred music, call-and-response, mere exposure, metacognition

---

## 1 Introduction

### 1.1 The problem the subscription creates

The economics of generative music have inverted. Two years ago the scarce resource was the ability to produce a plausible arrangement; today a subscription produces more arrangement than anyone can audition. A Premier-tier allowance of ten thousand credits per month, renewed on a date that is not the first of the month, means the quota has a personal calendar rather than a calendar month, and the practical question is not "can I afford to try this?" but "what fraction of my remaining allowance should go to a new idea versus a repeat of a known one?"

That is a familiar shape. It is the same problem faced by a recommender system with an impression budget, by a materials scientist with a limited number of beam-line hours, and by an evolutionary algorithm with a fixed number of fitness evaluations. In all three cases the answer is not "generate more". It is **allocate, screen, archive, and re-test**.

### 1.2 What counts as a gem

We define a **gem** operationally, because "good song" cannot be measured and a paper that pretends otherwise is a press release:

> A gem is a track that a specific listener chooses to play again, unprompted, at least twice within fourteen days, and can still hum or paraphrase after thirty days.

Three requirements, each doing work. *Unprompted* excludes the polite listen. *Twice within fourteen days* excludes novelty and measures the mere-exposure curve rather than the first impression. *Hum or paraphrase after thirty days* excludes everything that sounds good and contains nothing.

Under this definition the yield of a random draw is low and the variance is enormous, which is exactly why search policy matters more than generation settings.

### 1.3 Why a paper, and not a list of tips

Because the interesting claims are falsifiable and the tips are not. "Try gospel, it's catchy" is advice. "Charismatic markers raise repeat-play more than they raise first-listen rating, so the two metrics will diverge in a predicted direction" is a hypothesis, and it can lose. This paper is organised around the second form.

### 1.4 Contributions

1. A description of what commercial generative music systems are likely optimising, and the resulting **tail-scarcity** problem (§2).
2. A budgeted search model with explicit credit accounting, including the three allocation policies — best-of-N, Thompson sampling over strata, and a quality-diversity archive (§4).
3. A synthesis of groove, reward-plasticity and charismatic-sacred literatures into **nine testable hypotheses** with predictions, nulls, tests and credit costs (§5).
4. A three-phase design that fits one renewal cycle, with metrics, logging, power considerations and stopping rules (§6–§8).
5. A blunt account of threats to validity, and the conditions under which the whole program is falsified (§9–§11).

### 1.5 Scope and honesty

This is a personal laboratory, n = 1, with a credit budget and no IRB. Nothing here claims clinical or therapeutic effect. No claim is made about consciousness beyond the operational: music entrains movement, movement modulates affect, affect modulates what a person repeats. Where a neurological mechanism is invoked, it is invoked as a plausible bridge, marked as such, and paired with a test that could fail.

---

## 2 What a generative music system is actually optimising

### 2.1 Engagement proxies

A commercial generator is not trained to produce music that a specific person will love in thirty days. It is trained, and then tuned, against signals it can observe: completion rate, thumbs, skips, regeneration rate, shares, and the probability that a prompt is repeated. Those signals are **proxies**, and every proxy imports a bias:

| Observable signal | What it rewards | What it therefore under-produces |
|---|---|---|
| Completion rate | Immediate grip: clear intro, vocal within fifteen seconds | Slow blooms, long instrumental preludes, delayed refrains |
| Thumbs and likes | Recognisability, genre congruence | Genuine novelty, microtonal or modal oddity |
| Skip rate | Conventional structure | Anything requiring a second listen |
| Regeneration rate | Prompt-interpretability | Concepts that need a different vocabulary to express |
| Shares | Hook density, danceability | Sparse or spoken material |

The consequence is a distribution concentrated where the population's preferences are concentrated. That is not a fault. It is the definition of a good consumer product, and it is why the interesting material for a *particular* listener sits in regions the system does not volunteer.

### 2.2 Tail scarcity

If output is concentrated by engagement, then the expected number of gems from uniform sampling decays with the distance from the mode. A listener whose taste is near the mode gets a high hit rate cheaply; a listener whose taste is in a tail pays a search cost proportional to the rarity of that tail. This is the single most important economic fact about a generative subscription, and it reframes the complaint "Suno keeps making the same song" as a measurement: *relative to this listener, the mode is dense and the tail is thin.*

**Practical implication.** Do not sample uniformly, and do not fight the mode by asserting taste. Sample **strata** (§4.3), measure yield per stratum, and let the ledger decide where the next hundred credits go.

### 2.3 Why the human prior is not a bug

The reason the mode is dense is that human listeners are not distributed uniformly over musical possibility. They cluster around a small number of rhythmic and harmonic configurations that permit **entrainment** — the alignment of body movement with an external pulse. A system tuned on human responses will therefore converge on those configurations, which is why an operator can generate a thousand tracks that all "work" and none of which is remarkable. The model has learned the prior; the search must supply the deviation.

### 2.4 What "danceable" means in operational terms

Danceability is not a property of a track; it is a **match between a rhythmic structure, a body, and a room**. Four measurable things make the match:

1. **A pulse that is unambiguous and stable** — the listener can find the beat within two bars, without counting.
2. **A period near the comfortable tapping range**, so the body does not have to subdivide or multiply.
3. **Enough deviation from the pulse to create tension**, but not enough to lose it (the inverted U of §3.1).
4. **A repeating figure with a clear endpoint**, so that participation is possible on the second pass.

For a search policy, that decomposition is useful because three of the four are prompt-addressable: tempo, syncopation level, and loop length. The fourth — whether a body is in the room — is not, which is why the listening protocol in §6.5 includes a walk rather than assuming a desk is a dance floor.

---

## 3 Three literatures, and why they belong together

### 3.1 Groove and entrainment: why bodies move, and why more is not better

Groove research asks why some music induces movement. The dominant account is **neural resonance**: internal oscillators align with an external pulse, and the alignment is itself rewarding ([Large & Snyder 2009](#refs) **[verify]**). Two empirical regularities matter for search policy.

**Preferred tempo is a band, not a maximum.** Listeners tap and move most comfortably in a range centred near 100–120 beats per minute, with the mode depending on task and culture ([Moelants 2002](#refs) **[verify]**). Extremes are not disliked; they are *harder to entrain*, which shows up as lower completion and lower repeat.

**Syncopation is an inverted U.** Moderate syncopation — enough to create tension against a felt pulse, not so much that the pulse is lost — is rated most pleasurable and induces most movement, while low and high syncopation both reduce it ([Witek et al. 2014](#refs) **[verify]**). This is the most useful single finding in the literature for a prompt designer, because it means the relationship is **non-monotonic**: "more groove" is not a direction.

**Sensorimotor coupling predicts the groove experience.** Individual differences in the tendency to couple movement to sound predict how much pleasure a groove produces ([Janata et al. 2012](#refs) **[verify]**), which implies that the yield of a rhythmic stratum is listener-specific and must be measured, not assumed.

**Microtiming is where "pocket" lives.** Two performances quantised to the same grid differ in whether they feel good, because the offsets between kick, snare and bass on the order of ten to thirty milliseconds carry much of the groove. Deliberately *not* quantising, or quantising with a perturbed grid, is therefore a search dimension in its own right — and in a generative system it is one of the few dimensions that prompt language addresses almost directly ("laid back", "behind the beat", "pushing"). Swing ratio is a second: a triplet feel at 90 BPM and a straight feel at 90 BPM are different instruments, and the difference in repeat-play is measurable on a credit budget.

### 3.2 Reward, prediction and plasticity: why one listen is not evidence

Musical pleasure engages the dopamine system, with anticipation and consummation dissociable ([Blood & Zatorre 2001](#refs); [Salimpoor et al. 2011](#refs); [Zatorre & Salimpoor 2013](#refs) **[verify]**). Two consequences follow.

**Anticipation is most of the experience.** A track that resolves immediately is consumed once. The build — delay, tension, delayed resolution — is not decoration; it is the mechanism by which a listener's reward system is recruited before the payoff. In a generative setting this predicts that *structure* (when the payoff arrives) matters more than *timbre* (what the payoff sounds like), which is testable.

**Repetition changes liking independently of quality.** Mere exposure reliably increases preference for a stimulus ([Zajonc 1968](#refs) **[verify]**), and musical training produces measurable structural change in auditory and motor systems over months, not minutes ([Hyde et al. 2009](#refs); [Herholz & Zatorre 2012](#refs) **[verify]**). The practical implication is severe: **a single listen cannot distinguish a good track from a novel one.** Any evaluation protocol that scores a track once is measuring novelty, not quality, and any search policy optimising that score will select for strangeness.

**Predictive coding gives the mechanism, and it explains why refrains work.** If the brain is continuously predicting the next event, then a prediction that succeeds is a small reward, and a prediction that is *slightly* violated is a larger one — which makes **moderate predictability** the sweet spot, the same inverted-U shape as syncopation, one level up the hierarchy. This is why a repeated refrain recruits reward without novelty: it converts the listener from guessing to knowing, and knowing is the pleasurable part. It is also why a wholly novel progression is fatiguing and a wholly familiar one is invisible.

The old version of this claim is Berlyne's collative-variable hypothesis: preference is an inverted U in arousal potential, driven by novelty, complexity and surprisingness. Both formulations predict the same thing for a search policy — **sample complexity and syncopation as peaks, not gradients** — and both can lose in the same way, if this listener's optimum sits somewhere unexpected.

### 3.3 Charismatic sacred music: the strongest entrainment technology in the repertoire

The third literature is the one that a machine-learning paper usually omits, and it is the one with the most to teach a search policy.

Black sacred music traditions in the United States developed a set of devices for producing collective entrainment under conditions where the congregation is the instrument: **call-and-response** between leader and congregation, a **repeated refrain** that requires no rehearsal, a **build** that withholds resolution until the room is committed, and a rhythmic feel that privileges participation over precision. These devices are documented as structural features of the tradition, not as affective accidents ([Southern 1971](#refs); [Floyd 1995](#refs) **[verify]**).

Three claims follow, and each is testable on a credit budget:

1. **Participation beats performance.** A refrain that a room can join outperforms a virtuosic line it cannot, in repeat-play terms, because the listener's own body becomes part of the signal.
2. **Withholding beats delivering.** The build, not the hook, is the durable device, because it recruits anticipation and therefore dopamine before resolution.
3. **The devices are content-free.** Call-and-response works on any text. That is why gospel devices migrate so easily into secular music, and why a listener who is not religious can still be moved by the form — and why using them requires care rather than appropriation (§10).

A device ladder, arranged by how much participation they demand from the listener:

| Rung | Device | What it does | Prompt vocabulary |
|---|---|---|---|
| 0 | solo performance | listener is audience | "solo lead, no backing" |
| 1 | backing vocals on the hook | listener can anticipate | "doubled hook, unison chorus" |
| 2 | repeated refrain with a gap | listener fills the gap | "call-and-response, congregation answers" |
| 3 | vamp and build | listener is committed before resolution | "vamp, gradual build, delayed final chorus" |
| 4 | room participation | listener is the instrument | "hand claps, tambourine, shouted responses, live congregation" |

Two predictions drop out of the ladder, and both are testable inside one cycle. **Repeat-play should increase monotonically up the rungs**, because participation recruits the body. **First-listen rating should peak at rung 2 and fall at rung 4**, because a room full of untrained voices is less immediately pleasing than a clean doubled hook — and a policy that scores first listens will therefore systematically choose rung 2 and never find out what rung 3 does.

### 3.4 The synthesis

Put the three together and a search policy emerges:

> Sample **tempo** on a band around entrainment; sample **syncopation** around the peak of an inverted U; sample **structure** for delayed rather than immediate payoff; sample **participation devices** (refrain, call-and-response, build) rather than performance devices; and **evaluate no track on a single listen**, because repetition, not the first impression, is what the gem definition measures.

That is a testable framework, not a style tip.

---

## 4 A budgeted search model

### 4.1 Accounting

Let:

| Symbol | Meaning | Value in the current cycle |
|---|---|---|
| $B$ | credits available in the cycle | 10,000 |
| $c$ | credits per generation (two-song draw) | verify current rate; model as a constant |
| $N = B/c$ | generation draws available | order 500–1,000 |
| $m$ | minutes of human audition per draw | 1.5–3 |
| $H$ | human hours available for audition | 12–20 |

The last two rows are the ones that bind. **Credits are not the constraint; audition hours are.** A subscriber with ten thousand credits and twenty hours can audition perhaps 400 tracks properly, which means the effective budget is not $B$ but $\min(B/c,\ H \cdot 60 / m)$. Every strategy below assumes the human budget is binding and treats credits as a means of buying *variance*, not volume.

**Current observation.** At 7,000 of 10,000 credits remaining on day 14 of a cycle renewing on the 26th, monthly utilisation is roughly 30%. There is headroom for roughly twice the current exploration rate without approaching the cap, which makes aggressive sampling affordable — and makes the absence of a search policy expensive, because unused credits buy nothing.

### 4.2 Utility and the gem rate

For a track $i$, define utility $u_i$ as an ordinal score from the operational gem definition (§1.2) plus two secondary signals (repeat-play count, thirty-day recall). The quantity to maximise is **gem rate per audition hour**, not per credit:

$$\text{yield} = \frac{|\{i : u_i \ge \tau\}|}{\text{audition hours}}$$

A policy that produces 200 candidates and yields 4 gems at 18 hours beats one that produces 900 candidates and yields 4 gems at 60 hours, even though the second spent the same credits.

### 4.3 Stratified sampling

Divide the prompt space into strata along the dimensions that matter most for entrainment, and sample cells rather than prompts:

| Strand | Levels | Why it is here |
|---|---|---|
| Tempo band | 72–84 / 92–104 / 110–122 / 128–140 | entrainment band, and its shoulders |
| Syncopation | low / moderate / high | inverted U, not a gradient |
| Structure | immediate hook / delayed build / refrain-only | anticipation versus consummation |
| Participation device | none / refrain / call-and-response / choir | charismatic device ladder |
| Voice | spoken / sung lead / choir / instrumental | whether the words carry |
| Production era | pre-1960 / 1960s–70s / 1980s–90s / modern | timbre prior |

Six dimensions is 4,608 cells at full factorial — far too many. Use a **fractional design**: 48 cells per phase, chosen so that main effects are estimable and the confound is between three-way interactions nobody will interpret.

### 4.4 Four allocation policies, and when each is right

| Policy | Rule | Best when | Failure mode |
|---|---|---|---|
| **Best-of-N** | fix one prompt, generate $N$ takes, keep the best | the prompt is right and the sampler is noisy | plateau: $N$ takes of a mediocre idea |
| **Prompt hill climbing** | change one descriptor, keep the winner, repeat | the space is smooth | local maximum that sounds like everything else |
| **Thompson sampling over strata** | allocate credits to strata in proportion to the posterior probability that they beat the incumbent | you have a ledger of per-stratum yields | slow start; needs a prior or patience |
| **Quality-diversity archive (MAP-Elites)** | keep the best track per cell of the 48-cell grid, never the average | you want a *set* of good songs, not one | archive fills with near-duplicates if the grid is coarse |

**Recommendation for one person with 10,000 credits: archive first, bandit second, best-of-N only inside a cell.** The reason is stated in §2.2 — the tails are thin, and a policy that converges on a mode will find the mode, which the system has already found for you.

### 4.5 A worked allocation for one cycle

| Phase | Weeks | Draws | Credits | Purpose |
|---|---|---|---|---|
| P1 variance decomposition | 1 | 120 | ~1,200 | is the variance in prompts or in seeds? |
| P2 groove grid | 2–3 | 192 | ~1,900 | 48 cells × 4 draws, one per tempo × syncopation × structure |
| P3 archive + bandit | 3–4 | 160 | ~1,600 | fill and re-fill the archive; exploit the top three cells |
| Reserve | — | 60 | ~600 | re-renders of gems, the second listen |
| **Total** | 4 | **532** | **~5,300** | inside one cycle with headroom |

The remaining ~4,700 credits are deliberately unspent. A reserve that is never used is cheaper than a policy that cannot afford to re-render a winner.

**Worked example, with numbers that can be checked against the ledger.** Suppose the base gem rate is 1 in 60 draws (1.7%) and the audit budget is 18 hours at 2 minutes per track, or 540 auditions — but only 400 tracks are drawn, so the hours are not the binding constraint in month one. Then:

- Uniform sampling: 400 draws at 1.7% yields about **7 gems**, at 1.3 minutes per draw audited.
- Stratified sampling, if the best two strata run at 4% and 1%, and half the budget goes to each: **10 gems** for the same credits, because the allocation follows the measured yield.
- A quality-diversity archive does not necessarily raise the *count* of gems much; it raises the **number of distinct kinds** of gem. That is a different objective, and the ledger has to record which one is being pursued or the comparison is meaningless.

The arithmetic is trivial; the discipline is not. It requires that the yield per stratum is written down before the next allocation, which is the one habit that separates a search from an enthusiasm.

---

## 5 Nine hypotheses

Each hypothesis states a prediction, the null it competes with, the cheap test, and the credit cost. **The nulls are the important column**; a hypothesis without one is a preference.

| # | Hypothesis | Prediction | Null | Test | Credits |
|---|---|---|---|---|---|
| **H1** | Seed variance dominates prompt variance inside a style family | For one prompt, $\mathrm{Var}(u)$ across 20 seeds exceeds $\mathrm{Var}(\bar{u})$ across 20 neighbouring prompts | comparable; prompt choice matters as much as luck | one-way variance decomposition, 20 × 20 draws | 400 |
| **H2** | Tempo preference is a band, not a maximum | Gem rate peaks in 92–104 and 110–122 and falls at both shoulders | monotone preference for faster or slower | 4 tempo bands, 12 draws each, same prompt | 240 |
| **H3** | Syncopation is an inverted U | Moderate syncopation yields more gems than low or high | monotone: more syncopation is better, or none at all | 3 levels × 16 draws | 240 |
| **H4** | Structure beats timbre | Delayed-build variants out-yield immediate-hook variants on repeat-play, but not on first-listen rating | first-listen rating and repeat-play move together | paired variants, 2 × 16, two-metric comparison | 160 |
| **H5** | Participation devices raise repeat-play more than they raise first-listen liking | Divergence in the predicted direction for refrain/call-and-response cells | both metrics rise equally | 4 device levels × 12, two metrics | 240 |
| **H6** | The charismatic build survives secularisation | Buildings using gospel devices with non-religious text achieve gem rates comparable to religious text | the effect requires the religious frame | 2 text conditions × 2 device levels × 12 | 240 |
| **H7** | Mere exposure contaminates single-listen judgement | Of tracks rated top-decile on first listen, fewer than half survive two further listens | first-listen rating predicts repeat-play | rate 40 tracks once, re-listen twice over two weeks | 0 (audition only) |
| **H8** | Quality-diversity beats hill climbing per audition hour | Archive policy yields more distinct gems in the same hours than best-of-N on the best prompt | hill climbing wins | 2 policies, 120 draws each, ledger comparison | 1,200 |
| **H9** | An LLM judge screens gross defects but cannot rank | Judge-human agreement is high on reject-class defects and near chance on top-quartile ordering | judge correlates with human ranking throughout | 60 tracks, judge rubric versus human gem score | ~50 (API) |

**The cheapest four are H2, H3, H4 and H7**, and they are also the four with the clearest theoretical backing. Run them first: if tempo is not a band and syncopation is not an inverted U in your own listening, the framework has failed on your ground and the rest is decoration.

### 5.1 Hypothesis detail, and what would be surprising

**H1 — seed variance dominates prompt variance.** *Rationale.* A generative model is a sampler over an enormous conditional distribution; a prompt narrows the distribution, and one seed is a single draw from what remains. If the within-prompt spread is wide, then prompt engineering is mostly a way of choosing which lottery to play, and best-of-N is the better use of credits. *Surprising result.* Between-prompt variance exceeding within-prompt variance would mean the system is much more deterministic than it appears — a plausible outcome if temperature is low by default — and would make prompt design the primary craft.

**H2 — tempo is a band.** *Rationale.* Entrainment is easiest where the body's natural period matches the beat; the literature puts comfortable tapping near 100–120 BPM with culture and task dependence. *Surprising result.* A monotone preference for faster tempo would suggest the search is being driven by excitement rather than by the body, which would in turn predict poor day-30 recall.

**H3 — syncopation is an inverted U.** *Rationale.* Moderate syncopation creates tension against a stable pulse, and the tension is the pleasure; too little is dull, too much destroys the pulse the listener needs. *Surprising result.* A flat relationship would be the single most damaging outcome for this framework, because it removes the premise that groove is a searchable dimension rather than a matter of taste.

**H4 — structure beats timbre.** *Rationale.* Anticipatory dopamine release is recruited by delay; a track that resolves in fifteen seconds has spent its reward early. *Surprising result.* If immediate-hook variants out-yield delayed builds on *both* metrics, the operator is a consumer rather than a listener, and the archive should be re-weighted toward grip.

**H5 — participation beats performance on repeat-play.** *Rationale.* The device ladder (§3.3) predicts that a listener who can join becomes part of the signal, and self-generated sound is rehearsed more than received sound. *Surprising result.* Equal gains on both metrics would suggest the effect is general quality, not participation, and would send the search toward arrangement rather than refrain.

**H6 — the build survives secularisation.** *Rationale.* The devices are formal, not doctrinal: a vamp does not require a creed. *Surprising result.* If religious text materially outperforms secular text with identical devices, then what is moving the listener is not the structure, and the ethics of use (§10) become the primary question rather than a footnote.

**H7 — mere exposure contaminates first listen.** *Rationale.* Repeated exposure raises liking independently of quality, and a single pass cannot distinguish novel from good. *Surprising result.* If first-listen ratings predict repeat-play tightly, then the extra two auditions per track are wasted hours, and the entire three-listen protocol can be cut to one — a large saving in the binding resource.

**H8 — the archive beats hill climbing.** *Rationale.* Hill climbing converges on a local maximum, and the generator has already found the global mode of the population; diversity is the only thing uniform search cannot supply. *Surprising result.* Hill climbing winning would mean this listener's taste is close to the population mode, in which case the problem is much easier than the paper assumes, and the honest response is to say so and stop writing search algorithms.

**H9 — a judge screens but cannot rank.** *Rationale.* Signal-detection logic: a rubric can detect gross defects (clipping, wrong language, missing vocal, collapsed structure) at high reliability, and cannot resolve fine preference differences, which are exactly where the noise is. *Surprising result.* Judge-human agreement across the top quartile would let the machine pre-rank and turn audition hours into confirmation hours, which changes the economics of §4.1 entirely.

---

## 6 Experimental design

### 6.1 Pre-registration, personal scale

Before the first draw of a phase, write and date four lines: **the question, the metric, the number of draws, and the result that would change your mind.** Nothing else is required. The value is not bureaucratic; it is that the ledger is written before the outcome is known, which is the only defence against the cherry-picking documented in §9.

### 6.2 Phase 1 — variance decomposition### 6.1b Phase 0 — calibrate the listener before calibrating the prompts

**Question.** What are the twenty reference tracks against which any candidate will be judged?
**Design.** Choose five tracks from each of four groups: known gems, known failures, the comfortable middle, and one control cell from a family you believe you dislike. Score all twenty on the gem rubric and store them as the reference set.
**Metric.** The reference set itself: its gem score distribution is the yardstick for every later phase.
**Decision rule.** No probe draw is scored until the reference set exists, because a listener without a yardstick will score the first ten tracks as the scale.

This is the cheapest phase in the paper and the one most likely to be skipped. Its value is that it makes the **control cell** falsifiable: if the archive later ranks your disliked family highly, either the archive is wrong or the dislike was a prejudice, and both are worth knowing.

### 6.2 Phase 1 — variance decomposition

**Question.** Is the gem rate limited by prompt choice or by sampling noise?
**Design.** One style-family prompt, twenty seeds, keep the top five; then twenty neighbouring prompts (one descriptor changed each), one seed each, keep the top five.
**Metric.** Gem rate per draw, and the coefficient of variation of utility within each condition.
**Decision rule.** If within-prompt CV exceeds between-prompt variation by a factor of two, adopt best-of-N inside cells and stop tuning prompts for a season (**H1**).

### 6.3 Phase 2 — the groove grid

**Question.** Where on the tempo × syncopation × structure grid does this listener actually respond?
**Design.** Forty-eight cells, four draws each, one fixed lyric per cell and two lyric variants in the best-performing eight cells.
**Metric.** Gem score (§7) plus two secondary signals: first-listen rating and day-14 recall.
**Decision rule.** The archive is seeded from this phase; the top three cells receive the Phase-3 budget.

### 6.4 Phase 3 — archive and bandit

**Question.** Does exploration beat exploitation at this budget?
**Design.** Split the remaining draws: 50% into the three best cells (exploit), 50% into unfilled or weakly filled cells (explore), with the split adjusted weekly by Thompson sampling on observed cell yields.
**Metric.** Distinct gems per audition hour, and archive coverage (cells filled with a track above threshold).
**Decision rule.** Stop exploring a cell after twelve draws with no track above the 25th percentile of the archive.

### 6.5 The listening protocol (the part everyone skips)

A track is auditioned in a fixed order and context: **first listen at the desk with a notebook, second listen on a walk within 48 hours, third listen after day 14** if it survived. Ratings are recorded after each, with the time and the activity. This is not fussiness: **H7 predicts that the first listen is biased toward novelty**, and the protocol exists to measure that bias rather than be fooled by it.

### 6.6 Reproduction and logging

Every draw logs: cycle day, credits spent, prompt string (verbatim), seed, model version, cell coordinates, audition minutes, three ratings, repeat count, thirty-day recall, and the verdict. One row per track in a single CSV, append-only, with a hash if the platform exposes the audio. **A track whose prompt string cannot be recovered is a lost draw**, not data.

---

## 7 Metrics

| Metric | Definition | Why it is here |
|---|---|---|
| **First-listen rating** | 1–5 valence after one pass | the contaminated metric; include it to measure the contamination |
| **Repeat count (14 d)** | unprompted plays within fourteen days | the operational core of "gem" |
| **Thirty-day recall** | can hum or paraphrase the refrain a month later | survives novelty and polish |
| **Listen-through** | seconds played / seconds available | completion, as the platform measures it |
| **Foot-move proxy** | self-reported urge to move, 1–5 | cheap stand-in for entrainment; unreliable alone |
| **Gem score** | 0–3, summing the three gem criteria | the primary outcome |
| **Yield** | gems per audition hour | the decision metric; credits are not the constraint |
| **Archive coverage** | cells with a track above threshold | diversity, not just quality |

**Two metrics, not one.** The recurring finding in the literature is that hedonic ratings and movement/entrainment measures dissociate. If a policy optimises the rating alone it will select for immediate grip, which is what the generation system already does for free.

---

## 8 Analysis plan

**Sample size.** With 48 cells and 4 draws, cell-level gem rates have wide intervals — this design is a **screening** design, not a confirmatory one. Report medians and interquartile ranges, not means and p-values, and treat the top three cells as hypotheses for the next cycle rather than as findings.

**Multiple comparisons.** Twenty-four informal comparisons will produce a "winner" by chance. Pre-declare the four primary tests (H2, H3, H4, H7) and label everything else exploratory in the ledger.

**Order effects.** Randomise the order in which tracks are auditioned within a session, and never audition two variants of the same cell back to back, because the second will be judged as a difference from the first.

**Stopping rules.** Stop a phase when the budget is spent *or* when the last ten draws produced no track above the archive median, whichever comes first. A phase that ends early with a reason is data; a phase that runs to the cap to feel thorough is a cost.

**What a null result means.** If H2 and H3 fail — tempo flat, syncopation flat — the correct conclusion is not "the literature is wrong". It is that **this listener's response is not predicted by population entrainment measures**, which is itself a useful and unusual finding, and it moves the search toward lyric and vocal dimensions where the literature is weaker.

---

## 9 Threats to validity

| Threat | How it appears here | Mitigation | What the mitigation does not fix |
|---|---|---|---|
| **n = 1** | all ratings come from one listener with a strong prior | longitudinal design: the same listener over months, with repeat tests | cannot generalise to anyone else; do not claim to |
| **Novelty confound** | first-listen scores reward strangeness | three-listen protocol, day-14 recall | familiarity from other sources still leaks |
| **Mere exposure** | liking rises with repetition regardless of quality | measure the curve, do not fight it | cannot separate "grew on me" from "good" |
| **Judge bias** | an LLM judge has position and length preferences | rubric with explicit rejection classes; blind order | ranking within the top quartile remains unreliable |
| **Platform drift** | the generator changes; credits per draw change | log model version and cost per draw every session | a policy validated in December may not transfer to March |
| **Archive collapse** | 48 coarse cells fill with near-duplicates | two lyrics per cell, plus a duplicate detector on the melody | the grid itself encodes the assumptions being tested |
| **Selection by the operator** | keeping the take you liked before you had a reason | log draw order and the pre-declared rule; keep rejects for a week | you are still the one who writes the rubric |
| **Credit accounting** | unused credits feel free and get spent on volume | reserve 30% for re-renders; ledger per phase | a cheap draw is still an audition hour |

**The one that matters most is the sixth.** The grid is a hypothesis: if tempo, syncopation, structure and device are not the axes along which taste varies, the archive will fill with competent material and the program will produce a tidy, useless taxonomy. The defence is to hold a **control cell** — a prompt from a family you believe you dislike — and check quarterly whether the archive says otherwise.

---

## 10 Ethics and provenance

**Sacred material.** The charismatic devices in §3.3 belong to living traditions that were built under conditions of coercion and are still commercially appropriated. Using call-and-response and the build is using musical technology; claiming the tradition's authority, or dressing a marketing product in it, is theft. Practical rules: credit the tradition in the notes, never imitate a specific living artist's voice, never use a real sermon as material without permission, and do not put a religious frame on a lyric that is not one.

**Disclosure.** Generated audio is disclosed where it is published. The vocal is synthetic; the words are not.

**No clinical claims.** This paper claims effects on repeat-play and recall, both self-reported, in one listener. It makes no claim about anxiety, depression, trauma, worship, or the Holy Spirit, and any draft that drifts toward those claims has left the evidence.

**The listener's own faith is the frame, not the subject.** For this author the relevant sentence is not "music heals" but "the body is a temple and the drum is a gift", which is a statement of purpose, not a finding.

---

## 11 What would falsify this program

State it plainly, because a research program that cannot die is a hobby:

1. **Tempo and syncopation show no effect** in the groove grid, twice, in different cycles (kills §3.1 as a search axis).
2. **First-listen ratings predict repeat-play** as well as the three-listen protocol does (kills the extra audition cost, and removes most of §3.2's practical relevance).
3. **Hill climbing beats the archive** on gems per audition hour, twice (kills §4.4's recommendation).
4. **The archive's top cells are all near-duplicates** after duplicate detection (kills the quality-diversity premise for this listener).
5. **Gospel devices with secular text perform no better than without them** in a pre-registered test (kills §3.3's transferability claim, leaves the tradition where it belongs: as music, not as a lever).

Any one of those is a reason to change the policy. Two of them together is a reason to stop writing papers about it and go back to writing songs.

---

## 12 Conclusion

The constraint on a generative music subscription is not credits. It is audition hours, and the method by which those hours are spent. A listener with ten thousand credits and a search policy will find more gems than a listener with the same credits and a habit, because the habit converges on the mode the generator has already found.

The policy that follows from the literature is narrow and testable: **sample tempo on a band, syncopation around an inverted-U peak, structure for delayed payoff, participation devices over performance devices, and evaluate nothing on one listen.** Nine hypotheses fall out of that, four of them cheap enough to run in a fortnight, and one of them — the mere-exposure confound — matters more than the rest because it invalidates the judgement every listener trusts most.

If the program works, the output is not a song. It is a **ledger**: forty-eight cells, a yield per cell, a reserve for re-renders, and a list of five questions whose answers were not obvious in December. That is what a credit budget buys when it is spent as a search rather than as an indulgence.

---

## 13 Playbook for the cycle that ends on the 26th

The plan below fits the remaining days of the current cycle with 7,000 credits in hand and about 30% monthly utilisation. It is written as a dated table because a search policy that is not dated is a preference.

| Day | Draws | Credits | What is being decided | The record left behind |
|---|---|---|---|---|
| 1 | 0 | 0 | Build the twenty-track reference set (§6.1b); write the four-line pre-registration | reference set, dated pre-registration |
| 2 | 40 | ~400 | H1: twenty seeds on one prompt | variance within prompt |
| 3 | 40 | ~400 | H1: twenty neighbouring prompts, one seed each | variance between prompts |
| 4–8 | 96 | ~960 | H2 and H3: tempo bands × syncopation levels | cell matrix, first assessment |
| 9–10 | 32 | ~320 | H4 and H5: structure and device variants, paired | two-metric comparison |
| 11 | 0 | 0 | H7 second listen on the walk, for every survivor | repeat and walk ratings |
| 12–18 | 120 | ~1,200 | Archive fill: 48 cells, two or three draws each | archive, coverage map |
| 19 | 0 | 0 | Duplicate detector on the archive; control-cell check | duplicate report, control verdict |
| 20–22 | 60 | ~600 | Bandit: exploit the top three cells | yield by cell |
| 23 | 0 | 0 | H7 third listen, day-14 gate | gem scores, provisional |
| 24 | 0 | 0 | H8 comparison: archive versus best-of-N, ledger arithmetic | policy verdict |
| 25 | 30 | ~300 | Re-render the three best cells with the two strongest lyrics | the re-render reserve, spent |
| 26 | 0 | 0 | Cycle closes: write the next cycle's four questions, dated | next pre-registration |

**Total: 418 draws, about 4,180 credits, leaving roughly 2,800 unspent.** The unspent remainder is intentional and is the answer to the anxiety of a renewing allowance: a reserve that is not spent in December is available in January, and a policy that spends its last credit on a draw it cannot audit has bought nothing.

**Three rules for the playbook.**

1. **No phase begins until the previous record exists.** The variance decomposition is worthless if its numbers were never written down.
2. **The reserve is spent last and only on winners.** Re-renders of a known gem are the highest-yield credits in the cycle, and they are also the ones a man forgets to save for.
3. **The cycle ends with questions, not conclusions.** Twenty-six days of draws is a screening exercise; the honest output is five questions with numbers attached, and the next cycle's budget.

---

## 14 What to do differently if the answer is "the credits were never the problem"

Three outcomes are likely from the first cycle, and only one of them is comfortable:

| Outcome | What it means | What changes |
|---|---|---|
| **A policy wins** | archive or bandit beats habit on gems per hour | the policy becomes the default; the paper gets a result |
| **The prior wins** | your taste sits near the population mode, so hill climbing is enough | stop writing search algorithms; write better lyrics |
| **The metrics fail** | ratings and repeat-play do not agree, and neither predicts recall | fix the instrument before fixing the search; a three-listen protocol is worthless if the rubric is noise |

The third is the one I expect, and the one worth paying for. A search policy is only as good as its yardstick, and every generative-music conversation I have seen skips the yardstick to argue about prompts.

---

## Appendix A · Prompt battery schema

Each battery entry is a single line, so a cycle's exploration is legible at a glance:

```
cell | tempo | syncopation | structure | device | voice | era | prompt (verbatim) | lyric id
A1   | 96    | moderate    | delayed   | choir  | sung  | 1970s | sparse one-drop, 96 BPM, ... | L-07
```

Rules: one descriptor changes between neighbouring cells; the lyric id is fixed within a cell and varies across the top three; the prompt string is stored verbatim and never paraphrased in the record.

## Appendix B · Gem rubric

| Criterion | 0 | 1 |
|---|---|---|
| Played again unprompted within 14 days | no | yes |
| Played a second time (any day) | no | yes |
| Still hummable/paraphrasable at day 30 | no | yes |

**Gem score = sum, 0–3.** A score of 2 with a strong refrain is worth more than a score of 1 with a beautiful mix, and the ledger should say so.

## Appendix C · Logging schema

```
date, cycle_day, credits_start, credits_end, phase, cell, prompt_hash, prompt, seed,
model_version, audition_min, rating_first, rating_walk, rating_day14, repeats_14d,
recall_day30, gem_score, verdict, notes
```

## Appendix D · Credit ledger template

| Phase | Draws | Credits | Reserve held | Gems found | Yield (gems/hour) | Decision |
|---|---|---|---|---|---|---|
| P1 | 120 | 1,200 | 600 | | | |
| P2 | 192 | 1,900 | 600 | | | |
| P3 | 160 | 1,600 | 600 | | | |
| Re-renders | 60 | 600 | 0 | | | |

---

## Appendix E · Twelve prompts to run first

Chosen from the 100 in `meloncave.github.io/lyrics/style_prompts.md` so that each tests a different cell of the grid rather than a different mood. Run them in this order, four draws each, and score on the gem rubric.

| # | From | Cell it tests | Why this one |
|---|---|---|---|
| E1 | style prompt 91, dub poetry | 68 BPM, low syncopation, spoken | the incumbent room; the control |
| E2 | style prompt 11, tintinnabuli | 60 BPM, no pulse, choir | does the lyric survive without a beat |
| E3 | style prompt 31, modal jazz | 132 BPM, moderate, instrumental-led | the entrainment band with no hook |
| E4 | style prompt 97, Muscle Shoals | 84 BPM, low-moderate, sung | participation at rung 1 |
| E5 | style prompt 100, doo-wop | 72 BPM, low, four voices | participation at rung 2, no instruments |
| E6 | style prompt 73, qawwali | 88 BPM rising, moderate, call-and-response | the build, rung 3 |
| E7 | style prompt 53, brass band street | 100 BPM, moderate, group shout | rung 4, room as instrument |
| E8 | style prompt 3, rockabilly | 168 BPM, low, slapback | the fast shoulder of the tempo band |
| E9 | style prompt 41, angular piano | 132 BPM, high syncopation, no vocal | the far shoulder of the inverted U |
| E10 | style prompt 45, player piano | impossible tempo, mechanical | the impossible cell; a floor test |
| E11 | style prompt 88, drone doom | 48 BPM, no pulse, no vocal | the slow shoulder |
| E12 | style prompt 34, hard bop | 176 BPM, high, horns | the top of both gradients at once |

**Read the result as a grid, not as a ranking.** The point of E1 and E12 is not to decide which is better; it is to find out whether the same lyric can survive both, and what it costs in re-rendering when it does.

---

## References

*All bracketed items marked **[verify]** need checking against the source before circulation. Titles and years are the parts most likely to be slightly wrong; the direction of each claim is what the design depends on.*

<a id="refs"></a>

- Blood, A. J., & Zatorre, R. J. (2001). Intensely pleasurable responses to music correlate with activity in brain regions implicated in reward and emotion. *PNAS*, 98(20), 11818–11823. **[verify]**
- Carbonell, J., & Goldstein, J. (1998). The use of MMR, diversity-based reranking for reordering documents and producing summaries. *SIGIR*. **[verify]**
- Floyd, S. A. (1995). *The Power of Black Music: Interpreting Its History from Africa to the United States.* Oxford University Press. **[verify]**
- Herholz, S. C., & Zatorre, R. J. (2012). Musical training as a framework for brain plasticity. *Neuron*, 76(3), 486–502. **[verify]**
- Huron, D. (2006). *Sweet Anticipation: Music and the Psychology of Expectation.* MIT Press.
- Hyde, K. L., et al. (2009). Musical training shapes structural brain development. *Journal of Neuroscience*, 29(10), 3019–3025. **[verify]**
- Janata, P., Tomic, S. T., & Haberman, J. M. (2012). Sensorimotor coupling in music and the psychology of the groove. *Journal of Experimental Psychology: General*, 141(1), 54–75. **[verify]**
- Large, E. W., & Snyder, J. S. (2009). Pulse and meter as neural resonance. *Annals of the New York Academy of Sciences*, 1169, 46–57. **[verify]**
- Lehman, J., & Stanley, K. O. (2011). Abandoning objectives: evolution through the search for novelty alone. *Evolutionary Computation*, 19(2), 189–223. **[verify]**
- Li, L., Chu, W., Langford, J., & Schapire, R. E. (2010). A contextual-bandit approach to personalized news article recommendation. *WWW*. **[verify]**
- Moelants, D. (2002). Preferred tempo reconsidered. *Proceedings of ICMPC 7*. **[verify]**
- Mouret, J.-B., & Clune, J. (2015). Illuminating search spaces by mapping elites. *arXiv:[1504.04909](https://arxiv.org/pdf/1504.04909)*. **[verify]**
- Salimpoor, V. N., Benovoy, M., Larcher, K., Dagher, A., & Zatorre, R. J. (2011). Anatomically distinct dopamine release during anticipation and experience of peak emotion to music. *Nature Neuroscience*, 14(2), 257–262. **[verify]**
- Southern, E. (1971). *The Music of Black Americans: A History.* W. W. Norton. **[verify]**
- Thompson, W. R. (1933). On the likelihood that one unknown probability exceeds another. *Biometrika*, 25, 285–294.
- Vuust, P., Dietz, M. J., Witek, M. A. G., & Kringelbach, M. L. (2022). Now you hear it: a predictive coding model for understanding rhythmic incongruity. *Annals of the New York Academy of Sciences* **[verify year/venue]**
- Witek, M. A. G., Clarke, E. F., Wallentin, M., Kringelbach, M. L., & Vuust, P. (2014). Syncopation, body-movement and pleasure in groove music. *PLoS ONE*, 9(4), e94446. **[verify]**
- Zajonc, R. B. (1968). Attitudinal effects of mere exposure. *Journal of Personality and Social Psychology*, 9(2, Pt.2), 1–27. **[verify]**
- Zatorre, R. J., & Salimpoor, V. N. (2013). From perception to pleasure: music and its neural substrates. *PNAS*, 110(Suppl. 2), 10430–10437. **[verify]**
- Zheng, L., et al. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. *NeurIPS Datasets and Benchmarks* **[verify]**

**Also cited in passing, from the operator's own notebooks rather than from the literature:** the operational definition of a gem, the 48-cell grid, the reserve policy, and the "credits are not the constraint" finding, all of which are personal measurements and should be labelled as such in any revision.
