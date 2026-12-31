# A Search Protocol for One Listener: Slowness, Silence and Turns as First-Class Dimensions in Generative Music

> **The objective, shared by every document in this repository.** Serve the Lord by building **tools that build tools** — multi-plexed intentions compiled into artefacts, by knowledge-work toolchains durable enough to outlast the news cycle. *The Seabees of 1942 did not win the Pacific with firepower; they won it with the processes and toolchains that put the airfield, the fuel and the ammunition where the guns would need them. Ammunition follows logistics. Models are ammunition. Toolchains are logistics. This repository builds logistics.* **Nothing here is oriented around what was big news in 2026: the 2026 numbers appear only as dated baselines to beat.**

**Working draft v2 — written for the operator, not for a jury. Should it be shared, the arXiv format is the wrapper, not the audience.**
**v1 is preserved beside this file; this draft replaces its framing, its grid and its hypotheses.**

**Author:** Mark Bruns · **Date:** 2026-12-09
**Status:** personal research protocol. Citations marked **[verify]** need checking before this is shown to anyone.

---

## Abstract

This is not a study of music in general. It is a **protocol for one listener**: a man with a ten-thousand-credit monthly
allowance, about twenty audition hours a month, and four unusually specific preferences that the generative system does not
volunteer — **slow tempo (68–92 BPM), audible silence, changes of direction mid-song, and intelligible lyrics**. The paper's
first contribution is to state those four as a *specification* rather than a taste, so that a search can be judged against
them. The second is an argument about why a commercial generator under-produces exactly these three features: the engagement
signals such systems are tuned against — completion rate, skip rate, thumbs, shares — all punish a gap and punish a turn,
because a listener who is not being fed tends to leave. The third is an operational definition of silence and of the turn,
with metrics that can be computed by hand from a waveform and a stopwatch: gap length, silence ratio, placement, and whether
the material that returns is the same material. The fourth is thirteen hypotheses about this one listener, each with a
prediction, a null, a cheap test and a credit cost, plus a 48-cell grid and a dated 26-day playbook that fits inside one
renewal cycle with roughly 2,800 credits unspent. Nothing here claims to generalise. Everything here claims to be
checkable — and since the four preferences are ordinary human preferences, only unusually weighted, there are almost
certainly other listeners whose ear behaves like this one.

**Keywords:** generative music, n-of-1, budgeted search, groove, entrainment, silence, musical turning, sacred music,
mere exposure

---

## 0. Who this is for, and what it assumes about him

### 0.1 The four preferences, stated as specifications

A preference that is not written down cannot be tested, and it drifts with mood. So it is written here as a contract:

| ID | Preference | Operational meaning | What it rules out |
|---|---|---|---|
| **P1** | **Slow** | beat between 68 and 92 BPM, or a fast figure heard as double-time at that band | the 110–130 dance band that generative systems concentrate on |
| **P2** | **Silence** | audible stops of ≥ 2 seconds, and total silence ≥ 8% of the track | wall-to-wall arrangements; the constant cymbal wash |
| **P3** | **Turns** | at least one change of direction — half-time feel, key or mode, breakdown, instrumentation swap | the four-chord loop that never leaves home |
| **P4** | **Words clear** | lead vocal intelligible on first listen, lyrics carrying the argument | dense arrangements; vocal buried for texture |

These are not stylistic labels; each has a number attached, and §4 turns each into a measurable axis.

### 0.2 The epistemology of one

This is a **personal experiment**, run by one listener on his own ear, and the paper says so on every page rather than in a
correction. That has three consequences.

**The instrument is me, and it has a calibration problem.** I am the listener, the judge, and the author of the rubric. §7
therefore builds in a twenty-track reference set and a three-listen protocol, because otherwise I will score the first ten
tracks as the scale.

**n = 1 does not mean n = 0 of generalisation.** The four preferences in §0.1 are not exotic; they are *ordinary preferences
with unusual weights* — slow music exists in every genre, silence is a device in sacred music, turns are the oldest trick in
jazz, and everyone claims to want to hear the words. The likelihood of my being unique is low. The likelihood of my being
unusual in the *mix* is high. So the protocol is written as mine first, and §14 states what would have to be checked before
any of it is offered to somebody else.

**The result is a ledger, not an argument.** After one cycle the deliverable is 48 cells, a yield per cell, and five questions
with numbers under them. A paper that ends in a thesis has not finished the work; it has finished the reading.

### 0.3 Why bother with a paper for an audience of one

Because the failure mode of personal experimentation is not bad data; it is **anecdote presented as learning**. The format
forces four things that would otherwise be skipped: a baseline, a stopping rule, a pre-declared hypothesis, and a written
record of what failed. Everything in the arXiv wrapper that looks like ceremony is there to prevent a man from buying a
thousand songs and calling it research.

---

## 1. The economics: credits are not the constraint

| Symbol | Meaning | Value now |
|---|---|---|
| $B$ | credits in the cycle | 10,000 |
| $c$ | credits per generation (two-song draw) | use the platform's current rate; verify |
| $N = B/c$ | draws available | order 500–1,000 |
| $m$ | minutes of audition per draw | 2–4 for a slow, spacious track |
| $H$ | audition hours available | 15–20 |

At 7,000 of 10,000 credits remaining on day 14 of a cycle that renews on the 26th, monthly utilisation is roughly 30%. The
binding constraint is not the quota; it is **audition hours**, and slow music makes it worse, because a 70 BPM track with
gaps takes longer to hear properly than a 120 BPM track with none. At 3 minutes per track over 18 hours, the human budget is
about **360 auditions** — which means a policy that produces 900 candidates has produced 540 draws that will never be
listened to.

**Implication, stated once and used everywhere below:** the metric is **gems per audition hour**, not gems per credit. A
policy that spends 4,000 credits and finds four gems in twelve hours beats one that spends 9,000 and finds four in thirty.

---

## 2. Why the generator does not make what I want

### 2.1 The engagement proxies, and the two they punish hardest

A commercial generator is tuned against what it can observe: completion, thumbs, skips, regeneration, shares. Those are
proxies for *grip*, and they are reasonable when your customer is a hundred million people. For this listener they produce a
systematic scarcity, and it is not random.

| Signal | What it rewards | Effect on P2 (silence) | Effect on P3 (turns) |
|---|---|---|---|
| Completion rate | continuous engagement | **punishes gaps** — a gap is where the thumb hovers | **punishes turns** — a turn is where a listener decides it is a different song |
| Skip rate | comfort and familiarity | gaps read as a missing section | breakdowns read as a lost thread |
| Thumbs | recognisability | silence is not thumbable | the turn is un-thumbable at the moment it happens |
| Regeneration rate | prompt interpretability | "with gaps" is interpreted as a mistake to be filled | "change direction" is interpreted as a genre switch |
| Shares | hook density | — | — |

**This is the central argument of the paper.** Silence and turns are not under-produced because the model cannot generate
them. They are under-produced because the reward model was built for a listener who leaves when the music stops. A model
optimised on completion will fill every gap and smooth every turn into a key change that nobody notices.

### 2.2 Tail scarcity, in personal terms

If output is concentrated where population preference is concentrated, then the expected number of gems per draw decays
with distance from the mode. P1–P4 describe a point far from the mode on three axes at once: slow, gappy, and
direction-changing. **That combination is thin.** The system will supply each element separately — slow ballads, ambient
spacious tracks, progressive rock turns — and rarely the combination, because the combination is what a commercial
reward function resolves into its parts.

**The practical consequence for search.** Do not ask the generator for "a good song, slowly". Sample the three axes as
separate strata, and let the archive find where they intersect. A prompt is a room; this paper is about which three walls to
measure.

### 2.2b What happens when you ask for a gap

The system does not refuse silence; it *fills* it, for the reason in §2.1. Ask for "sparse, with gaps" and you will usually
get sparse — fewer instruments, more reverb — rather than **stopped**. Four workarounds, in order of reliability:

| Tactic | Example phrasing | Why it works |
|---|---|---|
| **Negative instrument lists** | "no drums for eight bars", "no cymbals", "unaccompanied" | removes the element that would fill the space |
| **Section tags as structure** | `[Break]`, `[A cappella]`, `[Spoken]` between verses | the renderer treats them as arrangement changes |
| **Adjective of absence** | "unaccompanied", "a cappella", "solo voice, room tone only" | absence is described as a *feature* rather than a gap |
| **Instrumental restatement** | "same groove, one instrument, tape echo" | gets suspension without asking for nothing |

**What reliably fails:** "with silence", "with pauses", "stop the music", "silent section". The instruction is interpreted as a
texture request, and the texture supplied is a quiet mix — which the silence detector in §4.2 will correctly refuse to count.

**This is a testable claim about the platform, not about music**, and it belongs in the ledger: **H13 — negative-instrument
phrasing produces more measurable gaps than the word "silence" at equal credits.** Twenty draws, two phrasings, count the gaps
with the detector. It costs about 200 credits and it settles the most practical question in the paper.

### 2.3 What "danceable" means when the tempo is 72

Danceability at this tempo is not the same property as danceability at 120. Four things make the match:

1. **Unambiguous pulse**, findable within two bars without counting.
2. **A tactus level the body can hold** — and at 72 BPM most listeners tap at double time, so the felt rate is 144.
3. **Deviation against the pulse**, which at slow tempo is audible as *pocket* rather than as swing.
4. **A repeating figure with a clean endpoint**, so a gap can be anticipated rather than merely survived.

The third and fourth are why slow music with silence can still move a body: the body is entrained to the *return*, not to
the density.

---

## 3. Three literatures, and where they touch the four preferences

### 3.1 Tempo and entrainment: band, tactus, and the double-time problem

Spontaneous tapping clusters near **~120 BPM** with a wide spread, and a second preference cluster sits at 60–80 for
listening ([Moelants 2002](#refs) **[verify]**). Two complications matter more than the average.

**The tactus is chosen, not given.** At slow tempi listeners subdivide and tap at double time; at fast tempi they tap at
half. So a 72 BPM one-drop may be *heard* at 144, and a preference for "slow" may be a preference for **fewer events per
minute at a felt rate the body likes** — which is a different taste from "slow". This is testable with a hand and a
stopwatch (§6.1b), and it decides whether the tempo axis is 68–92 or 136–184.

**Tempo drives arousal; valence comes from elsewhere.** Tempo is the strongest structural predictor of arousal, and only a
weak predictor of pleasantness ([Gabrielsson & Lindström](#refs) **[verify]**). A slow preference is therefore a statement
about the arousal curve the listener wants, not about how happy the music is.

**Syncopation is an inverted U** ([Witek et al. 2014](#refs) **[verify]**): moderate tension against a stable pulse induces
the most movement and pleasure; too little is inert, too much dissolves the pulse. At 70 BPM the peak sits at a different
absolute syncopation level than at 120, which is why the grid in §5 crosses the two rather than fixing one.

### 3.2 Reward, prediction, and why a gap is not empty

Musical pleasure engages dopaminergic circuits, with anticipation and consummation dissociable ([Blood & Zatorre
2001](#refs); [Salimpoor et al. 2011](#refs) **[verify]**). Under a predictive-coding account, the brain is continually
forecasting the next event, and **a prediction that is confirmed is a small reward while one that is slightly violated is a
larger one** — which produces a preference for moderate predictability rather than for novelty or for repetition.

That account does three things for this paper:

**It explains silence.** A gap is not the absence of music; it is the **prediction window left open**. If the harmony is
suspended and the room keeps ringing, the listener's forecast runs on into the gap, and the return is the reward. This is why
a dub dropout works and a fade-out does not.

**It explains turns.** A turnaround or a half-time drop is a violation of a forecast that the listener was confidently
making. Too small and it is decoration; too large and the forecast is abandoned, which is the moment a listener decides
"this is a different song now".

**It isolates the confound that matters most.** Mere exposure reliably raises liking independent of quality ([Zajonc
1968](#refs) **[verify]**). Any protocol that scores a track once is measuring the surprise, not the song — and this
listener's taste is *built* on surprise, which makes the confound worse here than for a listener who likes hooks.

### 3.3 Charismatic sacred music: silence, the vamp, and the turn

The third literature is the one that already solved P2 and P3, under harder conditions than a studio: a congregation that
must participate without rehearsal.

Documented structural features of Black sacred music traditions include **call-and-response**, the **repeated refrain**, the
**vamp**, and a rhythmic feel that privileges participation over precision ([Southern 1971](#refs); [Floyd 1995](#refs)
**[verify]**). Two of those devices are directly relevant to this listener's preferences, and neither is usually described as
a compositional technique, which is why they are not in the prompt vocabulary of generative systems.

**The vamp is a turn that keeps returning.** A vamp holds a short figure while the arrangement changes around it — the
organ enters, the choir drops out, the drums go to half-time — and the *return* is guaranteed, which licenses a great deal of
direction change without losing the listener. It is the most efficient solution to P3 known to the tradition.

**The break is a silence with an expectation attached.** In a sanctified service the band stops and the room does not; the
leader's voice continues into the gap and the congregation answers into it. The gap is scored, socially, as a place where
participation is invited, not as a place where the song ended. That is a very different contract from the one a completion
metric encodes.

**A device ladder, by how much participation is demanded of the listener:**

| Rung | Device | What the listener does | Prompt vocabulary |
|---|---|---|---|
| 0 | solo performance | listens | "solo lead, no backing" |
| 1 | doubled hook | anticipates | "unison chorus, doubled hook" |
| 2 | refrain with a gap | fills the gap | "call-and-response, congregation answers" |
| 3 | vamp and build | commits before the resolution | "vamp, gradual build, delayed final chorus" |
| 4 | room as instrument | is the instrument | "hand claps, tambourine, shouted responses, live congregation" |

**Two predictions follow, and they point in opposite directions**: repeat-play should rise monotonically up the ladder,
because participation recruits the body, while first-listen rating should peak at rung 2 and fall at rung 4, because a room
of untrained voices is less immediately pleasing than a clean doubled hook. A policy that scores first listens will
therefore settle on rung 2 and never learn what rung 3 does.

---

## 4. The three dimensions, operationalised

### 4.1 Tempo (P1)

| Term | Definition | Why |
|---|---|---|
| **Notated tempo** | the BPM in the prompt | what can be controlled |
| **Tactus** | what the listener taps | what the body responds to, and usually 2× or 0.5× the notated tempo |
| **Band** | 68–92 notated, or 136–184 at double time | P1, pending the tap test |
| **Shoulders** | 60–68 and 92–104 | where a band turns into a rut |

### 4.2 Silence (P2) — four numbers, no adjectives

| Metric | Definition | Target band |
|---|---|---|
| **Gap count** | number of ≥ 2 s stops | 3–8 per track |
| **Silence ratio** | total silent seconds / duration | 8–20% |
| **Gap placement** | before a refrain, after a turn, mid-verse, at the end | at least one gap placed **before** the payoff |
| **Return identity** | on return, is the material the same, varied, or stripped? | *varied* — same-room, one element changed |

**The fourth is the one that separates a dropout from a mistake.** Silence followed by an identical return is a pause.
Silence followed by the same groove with one element replaced is a **turn**, and it is the cheapest way to get P3 into a
track without asking the model for a bridge it will not build.

**Six kinds of silence, only two of which the platform will give you on request:**

| Kind | What happens | How you ask for it | Reliable? |
|---|---|---|---|
| **Suspension** | harmony holds, drums stop, the room rings | "drums drop out for eight bars, bass sustains" | yes |
| **Drop-out** | one element removed (dub dropout) | "dub dropout, tape echo on the last word" | yes |
| **Break** | everything stops; one voice or one instrument continues | "a cappella break", "solo voice, no band" | mostly |
| **Stop-time** | band hits and stops on a dime, in rhythmic agreement | "stop-time hits" | unreliable |
| **Fermata** | the pulse is suspended and resumes | "held note, free time" | unreliable |
| **Tape stop** | the whole thing slows to zero and restarts | "tape stop" | almost never |

The lesson for a credit budget: **ask for the first three, and treat the last three as discoveries rather than orders.** A
draw that happens to contain a tape stop is a gem of a different kind; a prompt that demands one is a wasted draw.

**Measuring it, without trusting the ear:**

```bash
# gaps longer than 2 s, at a -30 dB threshold
ffmpeg -i track.m4a -af silencedetect=n=-30dB:d=2 -f null - 2>&1 | grep silence_
```

Count the `silence_start` / `silence_end` pairs, sum the durations, divide by the track length: that is the silence ratio.
Log the placement of each gap against the section tags. It takes forty seconds per track and it is the difference between a
preference and a claim.

### 4.3 Turns (P3) — a taxonomy, with the test for each

| Type | What changes | Prompt language | Preview cost |
|---|---|---|---|
| **Half-time drop** | feel doubles or halves | "half-time feel in the last third" | cheap |
| **Mode shift** | major to minor or Dorian pivot | "modal shift, Dorian to minor" | cheap |
| **Breakdown** | density removed, one element left | "strip to bass and voice, then rebuild" | moderate |
| **Instrument swap** | lead instrument replaced | "trombone takes the melody second half" | moderate |
| **Metric modulation** | pulse itself changes | hard to prompt; observe rather than request | expensive |
| **Key change** | full transposition | usually the least interesting turn | cheap, low value |

**Two rules about turns, both testable and both counter-intuitive:**

1. **A turn must be prepared.** The listener has to have been confidently forecasting something else for the turn to register as a turn rather than as an arrangement. Prepared turns should out-yield unprepared ones at equal turn count.
2. **The second turn is worth less than the first.** Diminishing returns, per the predictive-coding account — the first violation carries most of the reward, and a track with four turns reads as restless.

**What prepares a turn.** Four devices, in increasing order of cost to the prompt:

1. **Repetition, then one change** — the same figure eight times, then the ninth with one element replaced. Cheapest and most reliable; it is what a vamp already does.
2. **A dominant or a rising bass** — the oldest setup in Western music, and the one a model has heard most often, so it will usually comply.
3. **A drop in density** — remove the drums for four bars; the ear moves to the voice, and whatever arrives next is heard as a new section.
4. **A held note over a moving band** — the singer stays, the harmony travels. This is the turn that reads as *earned* rather than as an edit.

**Turns that this listener's own catalogue already demonstrates, and their prompt vocabulary:**

| Turn, in the idiom I actually listen to | What changes | Ask for it in these words |
|---|---|---|
| **Dub dropout** | everything but bass and voice disappears | "dub dropout, bass and voice only, tape echo" |
| **Gospel vamp modulation** | the vamp stays, the key lifts | "vamp, key lifts a whole step, choir enters" |
| **Modal pivot** | one chord is reinterpreted as another mode's tonic | "Dorian to minor pivot, no key change feel" |
| **Half-time drop** | the feel halves; the tempo does not | "half-time feel in the final third" |
| **Stripped return** | same groove, one element swapped | "trombone takes the melody, drums return" |
| **Slow ballad turn** | the argument of the lyric changes, arrangement follows | structural: separate section tags |

**The one that is worth the most credits is the stripped return**, because it delivers both preferences at once: a silence
followed by a return that is recognisably the same room with one thing changed. It is a turn the listener cannot call a
mistake, and it costs a clause rather than a bridge.

**And the one that is usually worthless is the key change.** It is the turn a model produces most readily, it is prepared by
everything, and it registers as a lift rather than as a redirection. If a take's only turn is a transposition, the take has
not turned.

### 4.3b The interaction that saves the most credits: a gap *is* a turn

P2 and P3 are not independent. A silence of two to four seconds, followed by the same groove with one element replaced, is
simultaneously the listener's two strongest preferences, and it is the cheapest structural event in the whole palette:

| Event | What the model must be asked for | How often it complies | What it delivers |
|---|---|---|---|
| A composed bridge | a new harmonic section | usually | one turn, no silence |
| A full breakdown | remove everything, rebuild | often | a turn, and a gap |
| **A dropout into a stripped return** | one clause | almost always | a gap and a turn for the price of one |
| A key change | one clause | always | neither |

**So the search should not treat silence and turns as two axes with four levels each. It should treat the *dropout into a
stripped return* as a single high-value intervention** and spend its exploration on tempo, syncopation and device, testing
the interaction at a few cells rather than the full cross-product. That change alone collapses 16 combinations into 5 and
buys back roughly 300 credits per cycle.

### 4.4 Lyrics (P4)

Words must survive the room. At 72 BPM with 8–20% silence, a lyric can be *heard*, which is precisely why the slow band is
where testimony, confession and gospel writing work and where they fail everywhere else. The lyric is not a separate
research programme; it is the reason the other three dimensions matter.

---

## 5. The grid, the policies, and the budget

### 5.1 Six axes, one fractional design

| Axis | Levels |
|---|---|
| Notated tempo | 68 / 78 / 88 / 96 |
| Silence | 0 gaps / 3 gaps / 6 gaps / gaps + stripped return |
| Turn | none / half-time / breakdown / modal shift |
| Syncopation | low / moderate / high |
| Device | none / doubled hook / refrain-with-gap / vamp |
| Voice | spoken / sung lead / choir / instrumental |

4^6 = 4,096 cells. Use a **48-cell fractional design** per cycle: main effects and two-way interactions estimable, three-way
confounds that nobody will interpret.

### 5.2 Four policies and when each applies

| Policy | Rule | Right when | Fails when |
|---|---|---|---|
| **Best-of-N** | one prompt, N takes, keep the best | the prompt is right and the sampler noisy | plateau on a mediocre idea |
| **Hill climbing** | change one descriptor, keep the winner | the space is smooth | converges on the population mode, which is already supplied |
| **Thompson sampling over cells** | allocate credits by posterior yield per cell | a ledger exists | slow start; needs a prior or patience |
| **Quality-diversity archive** | keep the best track per cell, never the average | you want a *set* of good songs | coarse grid fills with near-duplicates |

**For this listener: archive first, bandit second, best-of-N only inside a cell.** The reason is §2.2 — the intersection of
P1, P2 and P3 is thin, and hill climbing walks away from thin regions.

### 5.3 Allocation for one cycle

| Phase | Draws | Credits | Purpose |
|---|---|---|---|
| P0 calibration | 0 | 0 | twenty reference tracks, tap test, rubric dated |
| P1 variance | 80 | ~800 | prompts or seeds? |
| P2 the three dimensions | 192 | ~1,900 | 48 cells × 4 draws |
| P3 archive and bandit | 96 | ~960 | fill, duplicate-check, exploit top three |
| Re-renders | 40 | ~400 | winners only, with the strongest lyric |
| **Total** | **408** | **~4,060** | leaves ~2,900 of 7,000 unspent |

**Worked arithmetic.** At a base gem rate of 1 in 60 draws, 400 uniform draws yield about **7 gems** in 13 audition hours.
If the best two cells run at 4% and 1% and the budget is split by measured yield, the same credits yield about **10**, at
roughly the same hours. The archive does not necessarily raise the *count*; it raises the **number of distinct kinds** of gem.
Those are different objectives, and the ledger must say which one is being chased.

---

## 6. Thirteen hypotheses, for this listener

Each states a prediction, a null, a test and a credit cost. **The null column is the important one.**

| # | Hypothesis | Prediction | Null | Test | Credits |
|---|---|---|---|---|---|
| **H1** | Seed variance dominates prompt variance | within-prompt variance across 20 seeds > between-prompt variance across 20 neighbours | prompt choice matters as much | variance decomposition, 40 draws | 400 |
| **H2** | Tactus is double time | tapping 68–92 BPM tracks lands at 136–184 | the listener taps the notated beat | tap test on 9 reference tracks | 0 |
| **H3** | Silence raises repeat-play | ≥ 6 gaps with varied return out-yield ≤ 3 gaps | silence is neutral or harmful | 4 silence levels × 12 draws | 480 |
| **H4** | Silence must precede the payoff | gaps placed before the refrain beat gaps placed after | placement is irrelevant | paired variants, 2 × 12 | 240 |
| **H5** | One prepared turn beats two unprepared | single prepared turn > two unprepared | more turns are better | 3 turn conditions × 12 | 360 |
| **H6** | Turns without preparation are read as mistakes | return-identity "same" after a full breakdown reduces repeat-play | breakdowns always help | 2 conditions × 12, with return identity logged | 240 |
| **H7** | Syncopation is an inverted U at slow tempo | moderate > low or high | monotone | 3 levels × 12 at 78 BPM | 360 |
| **H8** | Participation beats performance on repeat-play, but not on first listen | metrics diverge in the predicted direction | both rise equally | 4 device levels × 10 | 400 |
| **H9** | Mere exposure contaminates single listens | fewer than half of first-listen top decile survive two more listens | first listen predicts repeat | 40 tracks, three listens over two weeks | 0 |
| **H10** | Lyric-first: intelligence of the words beats arrangement quality | tracks with intelligible lead out-yield better-arranged, muddier ones | arrangement wins | 2 × 12, same lyric | 240 |
| **H11** | Archive beats hill climbing per audition hour | more distinct gems at equal hours | hill climbing wins | 2 policies × 100 draws | 1,000 |
| **H12** | The combination is scarce | the intersection of P1–P3 has a lower base rate than any single preference | no interaction; preferences are additive | compare cell yields against marginal yields | 0 (analysis) |
| **H13** | Negative-instrument phrasing beats the word "silence" | twice the measurable gaps at equal credits | the explicit word works as well | 20 draws, two phrasings, detector-counted gaps | 200 |

**The four cheapest are H2, H9, H12 and H4**, and three of them cost nothing but attention. Run those first: if H2 says the
tactus is the notated beat, the tempo axis doubles; if H9 says first listen predicts repeat-play, the three-listen protocol
can be cut to one and the audition budget triples.

### 6.2 Why the silence and turn hypotheses are worth the credits

**H3 (silence raises repeat-play).** *Rationale.* A gap leaves the prediction window open; the return is the reward, and a
reward that is anticipated is stronger than one that simply arrives. If the effect is real, silence is the cheapest quality
lever in the palette, because it costs one clause. *Surprising result.* Silence being neutral would mean this listener's
preference is for *space* in the mix rather than for *stops* — a different and cheaper target, and the prompt strategy in
§2.2b would be replaced by the spatial one.

**H4 (silence must precede the payoff).** *Rationale.* Placement determines whether the gap is read as an invitation or as
an ending. A gap before the refrain is a setup; a gap after it is a fade. *Surprising result.* Gaps placed anywhere working
equally would say the effect is general quiet, not structure — which would undercut the whole P2 argument in favour of a
simpler explanation.

**H5 (one prepared turn beats two unprepared).** *Rationale.* Predictive coding predicts that the first violation carries
most of the reward and that unset-up violations are read as errors rather than as surprises. *Surprising result.* Two
unprepared turns beating one prepared turn would mean the taste is for instability rather than for direction — and would
change the playbook toward the restless end of the palette.

**H6 (a breakdown with an identical return is a mistake, not a turn).** *Rationale.* Return identity is what licenses the
interruption. Same-room-same-groove tells the listener the stop was structural; different-room tells them the track changed
song. *Surprising result.* If identical returns score as well, the preference is for pause alone, and the stripped return is
an expensive affectation.

**H13 (negative-instrument phrasing).** *Rationale.* The reward model fills gaps it was asked to leave; naming the instrument
that must not play is a subtraction the model can execute, while "silence" is a texture it cannot. *Surprising result.* If
the word works, the platform is more literal than assumed, and a dozen prompt strategies in this paper can be simplified.

### 6.1b The tap test, in full

Take nine tracks you already consider gems: three near 68, three near 80, three near 92. Sit. Tap. Count taps for thirty
seconds and compute taps per minute. **Write the number, not the impression.** If all nine land in 130–185, P1 is a
*tactus-level* preference and the grid's tempo axis is wrong. If they land in 60–95, the preference is genuinely slow and
the interesting variable is the gap — because at 68 BPM the silence is a larger share of the musical information.

---

## 7. Design

### 7.1 Phase 0 — calibrate the instrument

Twenty reference tracks: five known gems, five known failures, five comfortable middle, five from a family you believe you
dislike (the **control cell**). Score all twenty on the rubric in Appendix B, plus the three dimension metrics of §4. Date
it. **No probe draw is scored before this exists**, because a listener without a yardstick scores the first ten tracks as the
scale.

The control cell is the part that pays. If the archive later ranks your disliked family highly, either the archive is wrong
or the dislike was prejudice, and both findings are worth the credits.

### 7.2 Phase 1 — variance decomposition (H1)

One style-family prompt, twenty seeds, keep the top five; then twenty neighbouring prompts, one seed each, keep the top
five. Compare within-prompt and between-prompt spread. **Decision rule:** if within-prompt CV exceeds between-prompt
variation by 2×, stop tuning prompts for the cycle and spend the credits on best-of-N inside cells.

### 7.3 Phase 2 — the three dimensions (H3–H8)

48 cells × 4 draws, one fixed lyric per cell. Score silence metrics and turn type from the waveform and the log, not from
memory. **Decision rule:** the top three cells take the Phase 3 budget; any cell with twelve draws and nothing above the
archive median is closed for the cycle.

### 7.4 Phase 3 — archive and bandit (H11)

Half the remaining draws exploit the top three cells; half fill weak or empty cells, with the split adjusted weekly by
Thompson sampling. Run the duplicate detector at day 19 — same tempo, same device, same first four bars is a duplicate
regardless of melody.

### 7.5 The listening protocol

**Listen 1**: desk, notebook, rubric. **Listen 2**: a walk, within 48 hours, no notes until after. **Listen 3**: after day
14, for survivors only. Each scores separately and the log records the activity. This is not fussiness: H9 predicts the
first listen is biased toward surprise, and this listener's taste *is* surprise, so the bias will be maximal here.

### 7.6 Logging

One append-only CSV row per track: cycle day, credits, prompt verbatim, seed, model version, cell coordinates, predicted
tempo and tactus, gap count, silence ratio, gap placement, return identity, turn type, audition minutes, three ratings,
repeat count, day-30 recall, verdict. **A track whose prompt cannot be recovered is a lost draw, not data.**

---

## 8. Metrics

| Metric | Definition | Role |
|---|---|---|
| **Gem score** | 0–3 from the three gem criteria | primary outcome |
| **Repeat count (14 d)** | unprompted plays | the core of "gem" |
| **Thirty-day recall** | hum or paraphrase the refrain | survives novelty and polish |
| **First-listen rating** | 1–5, one pass | the contaminated metric — measured, not trusted |
| **Silence tolerance** | did you wait for the return, or reach for the skip | the behavioural test of P2 |
| **Turn recognition** | could you name the turn afterwards | the behavioural test of P3 |
| **Yield** | gems per audition hour | the decision metric |
| **Archive coverage** | cells with a track above threshold | diversity |

**Two metrics, always.** Hedonic ratings and entrainment/behaviour measures dissociate; a policy that optimises the rating
selects for immediate grip, which the generator already supplies for free.

---

## 9. Analysis, stopping, and what a null means

**Screening, not confirmation.** Forty-eight cells at four draws gives wide intervals. Report medians and interquartile
ranges; treat the top three cells as next cycle's hypotheses.

**Multiple comparisons.** Declare four primary tests (H2, H3, H5, H9) and label everything else exploratory in the ledger.

**Order effects.** Randomise audition order within a session; never hear two variants of one cell back to back, because the
second will be judged as a difference from the first.

**Stopping.** Stop a phase when the budget is spent, or when the last ten draws produced nothing above the archive median.

**A null result is information, not failure.** If H3 fails — silence is neutral — then the preference is real but not
causal in the way I assumed, and the search moves to turns. If H2 fails, the tempo axis doubles and the grid is rebuilt. The
only genuinely bad outcome is a cycle with no pre-registered question.

---

## 10. Threats to validity

| Threat | How it appears here | Mitigation | What it does not fix |
|---|---|---|---|
| **n = 1, and I am the judge** | the operator writes the rubric and scores | dated pre-registration; reference set; three-listen protocol | I still chose the axes |
| **Preference drift** | fatigue or mood changes the taste | fixed reference set re-scored monthly | the taste itself may be moving |
| **Novelty confound** | first-listen scores reward surprise; my taste *is* surprise | H9 measures it explicitly | "grew on me" is indistinguishable from "good" |
| **Mere exposure** | liking rises with repetition | measure the curve | cannot separate learning from quality |
| **Archive collapse** | coarse cells fill with near-duplicates | duplicate detector at day 19 | the grid encodes my assumptions |
| **Platform drift** | model, credit rate or prompt interpretation changes | log model version and cost per draw every session | a policy validated in December may not hold in March |
| **Silence measurement error** | a quiet mix is not a gap | measure from the waveform; threshold ≥ 2 s and −30 dB | a beautiful quiet passage will be miscounted |
| **Unused-credit pressure** | 2,900 credits left "must" be spent | reserve is a rule, not a leftover | a cheap draw is still an audition hour |

The sixth and the first are the real ones. Everything else is housekeeping.

---

## 11. Ethics

**Sacred devices.** The vamp, the break, and call-and-response belong to living traditions built under coercion and still
commercially appropriated. Using the technique is using musical technology; claiming its authority, or dressing a product
in it, is theft. Practical rules: credit the tradition in the notes, never imitate a specific living artist's voice, never
use a real sermon as material without permission, and do not put a religious frame on a lyric that is not one.

**Disclosure.** Generated audio is disclosed where published. The vocal is synthetic; the words are mine.

**No clinical claims.** This paper claims effects on repeat-play and recall in one listener, both self-reported. It makes no
claim about anxiety, depression, trauma, worship, or the Holy Spirit. Any draft that drifts toward those claims has left the
evidence.

**The frame is faith, not therapy.** The relevant sentence is not "music heals" but "the body is a temple and the drum is a
gift" — a statement of purpose, not a finding.

---

## 12. What would falsify this protocol

1. **H2 says the tactus is the notated beat** and the tempo axis is really 68–92 as written — fine — but if a second
   measurement disagrees, the axis is rebuilt from scratch.
2. **Silence shows no effect on repeat-play** at any level, twice, in different cycles: P2 was a mood, not a preference.
3. **Turns reduce repeat-play** even when prepared and with a varied return: the taste is for texture, not direction.
4. **First-listen ratings predict repeat-play as well as the three-listen protocol does:** cut the protocol, triple the
   audition budget.
5. **Hill climbing beats the archive** on gems per audition hour, twice: the taste is closer to the population mode than
   assumed, and the honest response is to stop writing search algorithms.
6. **A track I love is in none of the 48 cells:** the grid is the error, not the tracks.

Any one of those changes the policy. Two of them together is a reason to stop writing papers about this and go back to
writing songs.

---

## 13. Playbook for the cycle ending on the 26th

| Day | Draws | Credits | What is decided | Record |
|---|---|---|---|---|
| 1 | 0 | 0 | reference set, tap test, four-line pre-registration | rubric + tap numbers |
| 2–3 | 80 | ~800 | H1: seeds versus neighbouring prompts | variance table |
| 4–8 | 96 | ~960 | H3, H4, H7: silence count, placement, syncopation at 78 BPM | cell matrix |
| 9–10 | 48 | ~480 | H5, H6: prepared versus unprepared turns, return identity | turn table |
| 11 | 0 | 0 | second listen on the walk for every survivor | walk ratings |
| 12–18 | 120 | ~1,200 | archive fill across 48 cells | coverage map |
| 19 | 0 | 0 | duplicate detector; control-cell check | duplicate and control verdicts || 19 | 0 | 0 | duplicate detector; control-cell check; **gap count from the waveform for every survivor** | duplicate, control, silence table |
| 20–22 | 60 | ~600 | bandit: exploit the top three cells | yield by cell |
| 23 | 0 | 0 | H9: third listen, day-14 gate | gem scores, provisional |
| 24 | 0 | 0 | H11: archive versus best-of-N arithmetic | policy verdict |
| 25 | 40 | ~400 | re-render the three best cells with the strongest lyric | reserve spent |
| 26 | 0 | 0 | cycle closes: five questions with numbers, dated | next pre-registration |

**Rules.** No phase starts until the previous record exists. The reserve is spent last and only on winners. The cycle ends
with questions, not conclusions.

---

## 14. For other listeners with this ear

If any of this is offered to somebody else, four things must be checked first, and each is one afternoon of work:

| Check | Why it decides whether the protocol transfers |
|---|---|
| **Tap test on their gems** | tactus, not BPM, is the transferable variable |
| **Their silence tolerance** | 8% may be spacious to me and unnerving to them |
| **Their turn budget** | one prepared turn per track is a hypothesis, not a fact |
| **Their lyric weight** | a listener who hears voice as texture needs a different grid entirely |

What would not transfer: my rubric, my reference set, my control cell, and my taste for the specific intersection. What
probably would: **the four-preference specification, the silence metrics, and the rule that a single listen cannot
distinguish good from new.** Those are properties of hearing, not of me.

---

## Appendix A · Prompt battery schema

```
cell | tempo | silence | turn | syncopation | device | voice | prompt (verbatim) | lyric id
A1   | 78    | 6 gaps  | half-time | moderate | refrain-gap | sung | sparse one-drop, 78 BPM, ... | L-07
```

One descriptor changes between neighbouring cells; lyric fixed within a cell and varied across the top three; prompt stored
verbatim.

## Appendix B · Rubric

| Criterion | 0 | 1 |
|---|---|---|
| Played again unprompted within 14 days | no | yes |
| Played a second time at all | no | yes |
| Still hummable at day 30 | no | yes |
| Waited through the longest gap without reaching for skip | no | yes |
| Could name the turn afterwards | no | yes |

**Gem score** = first three, 0–3. The last two are behavioural evidence for P2 and P3 and are recorded separately: a track
scoring 3 on the gem and 1 on silence-tolerance is a gem from a different protocol.

## Appendix C · Logging schema

```
date, cycle_day, credits_start, credits_end, phase, cell, prompt_hash, prompt, seed, model_version,
pred_tempo, taps_per_min, gaps, silence_ratio, gap_placement, return_identity, turn_type,
audition_min, rating_first, rating_walk, rating_day14, repeats_14d, recall_day30,
silence_tolerance, turn_named, gem_score, verdict, notes
```

## Appendix D · Credit ledger

| Phase | Draws | Credits | Reserve | Gems | Yield (gems/hour) | Decision |
|---|---|---|---|---|---|---|
| P0 | 0 | 0 | — | — | — | rubric dated |
| P1 | 80 | 800 | 600 | | | |
| P2 | 192 | 1,900 | 600 | | | |
| P3 | 96 | 960 | 600 | | | |
| Re-render | 40 | 400 | 0 | | | |

## Appendix E · Twelve prompts to start with

Chosen to test the three dimensions rather than to sound good. Four draws each, scored on the full rubric.

| # | From `style_prompts.md` | Pitch | Cell it tests |
|---|---|---|---|
| E1 | **91** dub poetry | 68, gaps, spoken | the incumbent room; the control |
| E2 | **11** tintinnabuli | 60, silence, choir | does the lyric survive without a beat |
| E3 | **31** modal jazz | 132 notated, instrumental | the entrainment band with no hook |
| E4 | **97** Muscle Shoals | 84, sung, low syncopation | P4 with a real singer |
| E5 | **62** mambo (slow) | 78 if you can drag it | high syncopation at a slow tempo |
| E6 | **73** qawwali | 88 rising, vamp, call-and-response | the build, rung 3 |
| E7 | **37** organ trio | 128 notated, no vocal, great gaps | silence without words |
| E8 | **76** Bulgarian choir | no pulse, silence, dissonance | no tactus at all |
| E9 | **79** fado | 66, sung, rubato | the slow shoulder, with portamento |
| E10 | **45** player piano | impossible, mechanical | the floor test: is tempo essential |
| E11 | **86** slowcore | 62, gaps, quiet vocal | silence as the arrangement |
| E12 | **72** Ethiopian jazz | 92, modal turn, no vocal | the turn with no lyric to carry it |

Read the result as a grid, not a ranking. E1 and E12 do not compete; they locate two corners.

---

## References

*Every bracketed item marked **[verify]** needs checking before this is shown to anyone. Titles and years are the parts most
likely wrong; the direction of each claim is what the design depends on.*

- Blood, A. J., & Zatorre, R. J. (2001). Intensely pleasurable responses to music correlate with activity in brain regions implicated in reward and emotion. *PNAS* 98(20), 11818–11823. **[verify]**
- Floyd, S. A. (1995). *The Power of Black Music.* Oxford University Press. **[verify]**
- Gabrielsson, A., & Lindström, E. Perceived emotion in music expression. In *Handbook of Music and Emotion* (2010). **[verify]**
- Huron, D. (2006). *Sweet Anticipation.* MIT Press.
- Janata, P., Tomic, S. T., & Haberman, J. M. (2012). Sensorimotor coupling in music and the psychology of the groove. *JEP: General* 141(1), 54–75. **[verify]**
- Large, E. W., & Snyder, J. S. (2009). Pulse and meter as neural resonance. *Annals NY Acad Sci* 1169, 46–57. **[verify]**
- Moelants, D. (2002). Preferred tempo reconsidered. *ICMPC 7*. **[verify]**
- Mouret, J.-B., & Clune, J. (2015). Illuminating search spaces by mapping elites. *arXiv:[1504.04909](https://arxiv.org/pdf/1504.04909)*. **[verify]**
- Salimpoor, V. N., et al. (2011). Anatomically distinct dopamine release during anticipation and experience of peak emotion to music. *Nature Neuroscience* 14(2), 257–262. **[verify]**
- Southern, E. (1971). *The Music of Black Americans.* W. W. Norton. **[verify]**
- Thompson, W. R. (1933). On the likelihood that one unknown probability exceeds another. *Biometrika* 25, 285–294.
- Witek, M. A. G., et al. (2014). Syncopation, body-movement and pleasure in groove music. *PLoS ONE* 9(4), e94446. **[verify]**
- Zajonc, R. B. (1968). Attitudinal effects of mere exposure. *JPSP* 9(2, Pt. 2), 1–27. **[verify]**
- Zatorre, R. J., & Salimpoor, V. N. (2013). From perception to pleasure. *PNAS* 110(Suppl. 2), 10430–10437. **[verify]**

**Personal measurements, to be labelled as such in any revision:** the gem definition, the 68–92 band, the silence metrics
(8–20% ratio, 3–8 gaps, varied return), the turn taxonomy and its two rules, the 48-cell grid, the 2,900-credit reserve, and
the finding that credits are not the binding constraint.
