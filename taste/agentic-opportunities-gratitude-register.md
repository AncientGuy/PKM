# Agentic opportunities: a gratitude register

**Mark Bruns · 2026-12-24 · working draft, updated monthly**

**Cross-reference:** the standard these opportunities serve is in [100-taste-measures.md](100-taste-measures.md); the folder entry point is [README.md](README.md); and the leash thesis these opportunities are aimed at breaking is [the 2026-12-29 journal entry](../journal/2026-12-29.md).

A standing survey [and will be update every week or so] of what now exists in agentic systems that I can be grateful for and exploit: the pi.dev and herdr ecosystem, Omarchy, OpenRouter and open-weight models, Hugging Face releases, and the consequential arXiv pre-prints. Gratitude here is not a feeling; it is an inventory taken with a ledger. Each entry says what exists, what it simplifies, the move to make, and whether the move is now or watch.

**100 areas, in five parts.** Implement now (1–48), watch and harvest this quarter (49–65), watch the research (66–85), and build or contribute in the open (86–100). The verdict line is the only part that is a promise. Verify tool names and versions before relying on them; the register records the direction, not a warranty.

---

## I · Implement now — the harness and the local stack

**1. One-command session bootstrap.**
The harness can be made to arrive ready: herdr layout, pi configuration, the day's card, the repo on the right branch, the ledger open. Write one script that sets the workspace, opens the panes, loads the rules file and prints the first-block line. Then the cost of beginning a session is zero and the decision about what to do was made the night before. The script is fifteen lines and it pays for itself every morning. The failure mode it kills is the ten-minute warm-up: the wander through tabs and the "where was I". The win compounds because the bootstrapper can also refuse to start on a dirty tree. **Verdict: now — one block.**

**2. The nightly batch sweep.**
One scheduled run at 22:00 does what never deserves a focus block: link checks, hash seals, inbox filing, calendar audit, spend totals, stale-loop listing, and the diff of what changed since yesterday. One wake-up, one log, one thing to read in the morning. Batching converts ten small interruptions into one unattended job, and unattended jobs are the only work that happens while you sleep. The batch must be idempotent and print what it declined to do. **Verdict: now — one block.**

**3. Session traces as a queryable ledger.**
Every agent session is a row, not a scrollback buffer: when, which model, tokens in, tokens out, cache hits, cost, artifact, outcome. One SQLite file answers the questions that matter — which model pays for itself, which task class is expensive, which prompt keeps failing. Without the ledger you are guessing from memory and memory favours the last session. With it, the monthly cost chart is computed instead of eyeballed. Write the insert in the wrapper so no session can omit it. **Verdict: now — one block.**

**4. Cost per artifact.**
The number that makes an agentic budget real: total spend divided by shipped artifacts, per week and per task class. A model that is cheaper per token and dearer per artifact loses, and only the ledger shows it. Compute it monthly from the trace table and put the single number on the morning card. The discipline is the point: work that consumes tokens and ships nothing is visible as the waste it is, in the only unit that cannot be argued with — dollars per finished thing. **Verdict: now — half a block.**

**5. Prompt-cache discipline.**
Cached input tokens are a fraction of the cost of fresh ones, so the prefix must be stable: the system prompt, the rules file, the repo map, and nothing volatile above the cut. No timestamps, no churn in the first thousand tokens, one canonical section order. Measure cached-to-input ratio daily and flag the day it drop. A cache miss is a quiet tax on every turn of the loop. Rewriting the prompt prefix for cosmetic reasons is the most expensive edit in the repo. **Verdict: now — one block.**

**6. Local model for the cheap calls.**
Summarising, classifying, tagging, titling and deduplicating belong on a local model, not the paid key. The local model is free per call, private, and fast enough for a queue; the paid key is for the hard generation. Route by task class in the wrapper and report the split monthly. The test is simple: if a task class never appears on the paid key again, the routing worked. This is the single largest cost reduction available without changing what gets produced. **Verdict: now — one block.**

**7. Model whitelist and task-class routing.**
One file lists the models allowed for which class of task, and the wrapper refuses anything outside it by default. Closed-weight models stay out of the startup scope and out of the cycle, one deliberate search away. Routing by task class also makes the cost model legible: cheap drafts, strong reviews, and no accidental flagship call for a title. Print the session's cost line so an expensive choice is loud when made. A whitelist is friction, not a prohibition: the search is one command. **Verdict: now — one block.**

**8. Tool allowlists and sandboxing.**
An agent should hold the smallest set of abilities that finishes its task: read the repo, run one test command, write one file. Everything else is denied by default, and a tool that needs a password or the network asks first. Run untrusted or experimental work in a scratch directory or a container so a bad command cannot reach the house. This is martial arts for the desk: move first, keep distance, control the grip. It costs one config file and removes a class of story you never want to write. **Verdict: now — one block.**

**9. One worktree per agent, one branch per experiment.**
Git worktrees let four agents work on one repo without stepping on each other: each gets its own branch, its own directory, its own log. Merging becomes a review of a diff instead of a rescue. The house rule — never let two writers touch the same file at once — becomes a mechanism rather than a hope. Cleanup is a script: prune merged worktrees weekly. This turns parallel agents from a hazard into a bench that actually fits the way a day already works. **Verdict: now — one block.**

**10. Spec first, then the run.**
Every task begins as a small spec file: the artifact, the path, the constraints, the check, and "done when". The agent implements against the spec and cannot renegotiate it mid-run. A spec is the difference between an agent that ships a file and one that holds a conversation. Write specs in one block on Sunday, run them through the week, and review the diff rather than the transcript. The habit is cheap; the payoff is that the cost of a wrong turn is a deleted worktree, not an afternoon. **Verdict: now — one block.**

**11. Generated repo map for retrieval.**
The agent's first read of any session is a generated map: every file, its purpose, its last change, its owner task. Building it is a script, and it costs almost nothing to keep current. A repository without a map is searched by filename, which is how an agent rediscovers what you wrote last month. With the map, "where does this go" is answered before the question is asked. Keep the map generated, never hand-edited, and print it to the context on every run where it is needed. **Verdict: now — half a block.**

**12. Hooks as quality gates.**
Pre-commit runs the build, the link check, the linter and the test for whatever changed; a failure stops the commit cold. Hooks are the machine's conscience: they do not get tired, do not negotiate and do not have a mood. The cost is a few seconds per commit, the return is that defects are caught where they are cheap instead of where a reader finds them. Write each hook once, never think about it again, and add a hook every time a defect slips through. **Verdict: now — one block.**

**13. Automation inventory with an owner and a price.**
Every cron job, hook, script and standing agent gets one line: what it does, when it runs, the minutes it saves per month, the last time it did anything. A cron nobody can explain is a running cost with no return, and it is the first thing to delete. The inventory prints the total minutes saved so a bad trade is visible next to a good one. Review it monthly; delete whatever has not fired or has no owner. This is the pruning shears of the whole harness. **Verdict: now — half a block.**

**14. Secrets in one place, rotated on a schedule.**
Keys live in one manager outside every repo, never pasted into a note, never printed in a log. A nightly scan looks for things that look like keys in the tree and fails loudly when it finds one. Rotation has a calendar entry and the old key dies the same day the new one is issued. The gratitude is real: one place to look, one place to revoke, one date to remember. A secret in a plain file is an armed mine, and the cheapest security is not having anything to dig up. **Verdict: now — one block.**

**15. Backup and restore drill for agent state.**
The harness, the rules file, the ledger and the skills are the working machine; a backup you have never restored is a rumour. On a schedule, archive the config and data, then restore it into a scratch directory and run one real task from the restored copy. Time the restore and write the number down. The point is not the disaster; it is that a man who knows the restore works will try bolder things. One page: what is backed up, where, how often, how to restore, and the date it was last tested. **Verdict: now — one block.**

**16. Timeout, retry and fallback wrapper.**
Every call gets a timeout, one logged retry, one fallback model, and a recorded failure if all three fail. A hung session is waiting made literal, and waiting is one of the eight wastes. The wrapper is written once and used everywhere, so no future script has to re-invent the boundary. A failure that recurs gets a different fallback rather than a longer patience. The metric is the logged failure rate and the longest wait in a week. **Verdict: now — half a block.**

**17. Structured output as a schema.**
Notes, ledger rows, cards and specs are defined by a small schema and the wrapper validates every write against it. A malformed note is refused at capture instead of being discovered in the week it is needed. Front matter carries the date, the home, the verdict and the source; a row carries its columns. The win is compounding: structured data can be queried, diffed and regenerated, while prose can only be read and forgotten. Start with three schemas — note, ledger row, task — and refuse everything that does not validate. **Verdict: now — one block.**

**18. A local retrieval layer over the corpus.**
Your own books, papers, notes and repos are the highest-value corpus you will ever own; the job is making them answerable in thirty seconds. Grep plus a generated index covers most of it; a local embedding store adds the fuzzy hits. The agent cites the file and line it came from, so the answer is checkable. Build the index with a script, keep a manifest of what is included, and keep the raw files as the source of truth. Retrieval speed is the only real test of a second brain. **Verdict: now — one block.**

**19. Fetch once, cache with provenance.**
Anything read from the web is saved locally with its URL, its date and a hash; the agent reads the local copy from then on. A cache directory with a manifest makes stale sources visible and re-fetches auditable. This kills transport — the re-download of a page that was already paid for — and it gives every claim a citation that can be re-checked. Prune anything unused in six months. The rule is simple: if the agent cites it, the copy is on disk and the date is on the copy. **Verdict: now — half a block.**

**20. Logs as JSONL, not prose.**
Every run appends structured rows: timestamp, stage, tool, duration, tokens, status, error class. Structured logs can be queried, plotted and diffed; prose logs can only be read, once. The first question of any slow month — where did the wall clock go — is answered by a query instead of a memory. Keep one file per month, rotate, never overwrite. It is the cheapest observability there is, and it is the foundation for the latency and failure reports. **Verdict: now — half a block.**

## II · Implement now — cost, routing and evaluation

**21. Per-task budgets and a kill switch.**
Each task carries a dollar allowance set before it starts, from the ledger's own history for the task class. The wrapper counts up, warns at half, and stops at the limit unless the task is explicitly raised. A budget turns "how much is this costing" from a monthly surprise into a setting. Put the allowance in the spec so the number is visible before the work begins. A kill switch follows the same principle: one flag that stops every agent run and every cron, rehearsed once so it is not a rumour. **Verdict: now — half a block.**

**22. Draft cheap, review strong.**
The pattern that pays for itself on any task with a cheap draft and a checkable result: the small model drafts, the strong model reviews the draft for errors rather than producing from scratch. Review is cheaper than generation and the review is where the taste lives. Apply it to code, to prose, to tables and to extracted data. Log which model did which pass so the monthly ledger can show what the split saved. The combination beats either alone on cost and usually on quality. **Verdict: now — one block.**

**23. A fixed eval set with pass/fail.**
Twenty prompts, each with a checkable expected output, run against a model or prompt change before it is adopted. No leaderboard, no vibes: your twenty, your tasks, your pass/fail. Keep the set in the repo with the version and rerun it whenever the wrapper, prompt or model changes. Any improvement that does not move the score is a hunch; any regression is caught in a minute. Grow the set every time a real failure is found, so the eval becomes the history of your corrections. **Verdict: now — one block.**

**24. Regression tests from past corrections.**
Every correction you have given twice becomes a test case: the input, the wrong output, the right output, the rule it violates. The eval set is then the institutional memory of your taste. Run it on every prompt change and on every model upgrade; a new model that fails your old corrections is not an upgrade. This is the mechanism that makes "a correction given twice becomes a standing rule" enforceable rather than aspirational. Start with ten cases; the list grows itself from the work. **Verdict: now — one block.**

**25. Token accounting in the loop.**
Per-run accounting of input, cached input, output and total tokens by task, printed at the end of each session. Without it, the cache discipline, the routing and the budgets are all guesses. Put the number on the card as a trend, not a wall of numbers. The monthly view shows which task class is eating the spend and whether a cheaper model is actually cheaper for that work. The accounting is sixty lines of wrapper code and it changes behaviour the day it is switched on. **Verdict: now — half a block.**

**26. Batch the off-peak and the cheap.**
Anything that does not need an answer this minute should be batched: the nightly sweep, the summarising, the tagging, the eval runs and the cost reports. Batch jobs get the cheaper tier, the longer timeout and the unattended window. Interactive calls are reserved for the things where the answer shapes the next step. The rule: if you would not read the answer for two hours, it is a batch job. This is scheduling as waste elimination — the eight wastes do not care which hour they happen in. **Verdict: now — half a block.**

**27. A model swap bench.**
One bench, fixed prompts, N models, one table: cost, latency, pass rate, and a short note on where each failed. Run it when a new open-weight release appears or when a price changes. The point is not the leaderboard; it is your numbers for your tasks. Keep the winner and one runner-up per task class and put the rest in the file. The bench is what lets you wait rather than chase: the news says a model is good, the bench says whether it is good for your work. **Verdict: now — one block.**

**28. Context compression policy.**
Long sessions pay for old tokens; a policy for what stays and what is summarised cuts cost and drift. Keep the rules file, the spec, the current file contents and the last few tool results at full fidelity; summarise the exploration, the dead ends and the conversation. The summary is written by the agent at a checkpoint, not left to the window. Measure tokens per session and quality per eval together, so compression is adopted only when the eval holds. Three policies — fresh, checkpoint, long — and a rule for when to use each. **Verdict: now — one block.**

**29. Determinism and settings in the trace.**
Record the temperature, top-p, seed where supported, model version, prompt hash and tool list for every run. Reproducibility is not a luxury in a system that writes your book and your ledger; it is how a result can be trusted and a regression can be found. A run with unknown settings is a story, not an experiment. The manifest goes in the artifact's own metadata so the page knows how it was made. When a result is wrong, the manifest is the first file opened and the whole debugging is shorter. **Verdict: now — half a block.**

**30. Prompt version control with diffs.**
Prompts live in files with versions, not in a chat window. A change is a diff, a diff is reviewed, and the eval set is the judge. Keep the last three versions of each prompt in the repo; deleting one is a decision with a reason. A prompt is code that happens to be English, and it should have the same discipline: an owner, a version, a test. The directory of prompts under version control is the most portable asset the harness has; it survives a model change. **Verdict: now — half a block.**

**31. Traces as spans, one tool call at a time.**
Instrument each tool call with a start, an end and a status, and the session becomes a timeline instead of a wall. The timeline answers the questions that matter: which step is slow, which call failed, which loop repeated. It is also what makes latency findings actionable, because a slow task is a slow span with a name. Start with the JSONL log you already write and a one-screen summary of the worst ten spans; adopt a full tracing tool only when the timeline does not fit on a page. **Verdict: now — half a block.**

**32. A failure taxonomy.**
Every failed run gets one label from a fixed short list: timeout, wrong format, hallucinated fact, wrong tool, bad spec, refused, looped. Counts by class per month name the fix without any prose. Format failures become schema validation; hallucinated facts become the citation check; loops become a turn limit. A taxonomy turns a pile of irritation into a queue of work. Start with seven classes, add one only when the eighth cannot be described by the seven. **Verdict: now — half a block.**

**33. Tool-result caching.**
Repeated identical tool calls — the same file read, the same status, the same fetch — are paid for in time and sometimes in tokens. A small cache keyed by tool and arguments, invalidated by the working tree hash, removes the repeat. This is the same discipline as the fetch cache, one level down. Print cache hits in the session summary so the saving is visible. It matters most in long loops where the agent re-reads the same file ten times to satisfy itself. **Verdict: now — half a block.**

**34. Budget alarms and a monthly spend review.**
The budget cap is set; the alarm is what makes it live: at 50 percent of the month's allowance, a warning line on the card; at 80 percent, a requirement to look. With the allowance goes a monthly table: spend by task class, cost per artifact, the three most expensive runs and whether each was worth it. A spend review of one page, once a month, is the whole financial discipline the agents need. No dashboards, no per-call anxiety — one page and an alarm. **Verdict: now — half a block.**

**35. A reproducibility manifest per artifact.**
Every published artifact carries the recipe: the model, the version, the settings, the prompt hash, the source files and the date. A page with a manifest can be re-derived, corrected and audited; a page without one is a memory. This is the same habit as the date and the source on a claim, applied to the machine that made the claim. Store it next to the artifact, one small file, generated by the wrapper. When a model is retired, the manifest is the only thing that tells you what used to be true. **Verdict: now — half a block.**

## III · Implement now — knowledge, memory and bookkeeping

**36. An agent-maintained index, regenerated nightly.**
One `INDEX.md` covering pages, decisions, receipts, numbers and their locations, rebuilt by a script and never hand-edited. A grep alias sits beside it so a question becomes a hit in seconds. The index is the retrieval layer that makes a second brain actually second: a place where the answer is found rather than reconstructed. Print the index's date on every query result so stale is visible. Regenerate, do not maintain, and keep the manifest of what is indexed next to the index. **Verdict: now — half a block.**

**37. The journal drafted from the ledger.**
The day's entry is assembled by the agent from the block ledger, the artifact list and the one joy line; the man edits for three minutes. This is the difference between a journal built from evidence and a novel written from memory. It also means the day is legible in outline before it is written about, so the writing is a judgement rather than an act of recall. Keep the diff between draft and published entry — it teaches the agent your voice faster than any prompt. **Verdict: now — one block.**

**38. Notes with a verdict schema.**
Every paper read ends with four fields: claim, source, strength of evidence, rank. The agent generates the skeleton and files it in the right folder, and the agent refuses a note that has no verdict. A bookmark without a verdict is a debt, not knowledge; the four fields are what convert reading into a position you can defend or discard. Search then returns positions, not links. The schema is the difference between a clipping service and a mind. **Verdict: now — half a block.**

**39. Duplicate and near-duplicate check at capture.**
Before a note is written, the agent checks the corpus for a near-duplicate — filename, exact match, shingle similarity — and names the existing home it found. The new text goes there; the decision is visible and reversible. Duplicates are the only true defect in a knowledge system: everything else is a matter of taste. The check is a script, it runs at capture, and it ends the slow rot that makes a book unsearchable. **Verdict: now — half a block.**

**40. A retrieval test suite.**
Ten questions you know the answers to, timed: how fast can the agent find them and does it cite the right file and line. Run it monthly and record the number of seconds and the hit rate. Retrieval speed is the only real test of a second brain, and a test suite is the only way to know whether a change made it better or worse. Add a question every time you catch yourself hunting for something that should have been findable. **Verdict: now — half a block.**

**41. One-hop filing of the inbox.**
The inbox is drained by the agent at the end of every block: each item promoted to a home, linked, scheduled or killed. One hop from capture to home, no staging folders, no "later" piles. The inbox has a size limit, and above it the agent refuses new captures until it files — a mechanic that keeps the door a door. A daily filing report of one line names what moved and what died. **Verdict: now — half a block.**

**42. The weekly pruning proposal.**
Once a week the agent proposes ten stale items — pages, tasks, subscriptions, tools, repos — for archive or deletion, and the man answers yes or no in one line each. Nothing is deleted before it is archived. Pruning is the maintenance that makes the rest of the system usable, and a proposal is the only form of maintenance that reliably happens: the decision is pre-chewed, the answer is one line, the tree gets smaller. **Verdict: now — half a block.**

**43. Citation verification.**
For any claim that goes public, the agent opens the cited source, extracts the exact line, and stores it beside the claim. A quote that cannot be found is a quote that does not ship. This is the cheapest possible quality gate on prose that carries numbers and verses: machine-checkable, and it runs before publication rather than after an objection. Store the excerpt with its date and URL in the fetch cache so the check is repeatable and free. **Verdict: now — half a block.**

**44. Contradiction detector across notes.**
The agent reads the corpus for statements that cannot both be true: two numbers for the same measure, two dates for the same event, two positions on the same question. It reports pairs with their locations and leaves the decision to the man. A growing book accumulates contradictions the way a garden accumulates weeds; a monthly pass keeps them countable. Not a semantic search — a specific query for the same fact with different values. **Verdict: now — one block.**

**45. The questions ledger.**
Every question asked is written down with its answer, its date and its source; every agent run checks the ledger before asking a human. A question asked twice is the waste of NotListening with a token bill attached. The ledger is append-only and it doubles as the FAQ source and the onboarding document for any new agent. When the same question appears from three different people, the answer becomes a page. **Verdict: now — half a block.**

**46. Reading queue capped at three.**
Three open books or papers at most, each with a one-line purpose and a date started; a fourth cannot enter until one closes. The agent keeps the queue, refuses the fourth, and ages the items out if a month passes without a page turned. A queue that only grows is a shelf of guilt; a queue of three is a reading practice. When one closes it earns its four-field verdict in the note schema. **Verdict: now — half a block.**

**47. Published numbers checked against tables.**
A nightly job compares every figure in published prose against the table it came from, and reports drift by line and by file. Retyped numbers go stale silently; the checker makes the silence loud. The fix is never to edit the prose number by hand but to regenerate it from the table. Run the check on every build and fail the build on a mismatch. This is the cheapest lie-detector a publication can have, and it costs one script. **Verdict: now — half a block.**

**48. A decision log with predictions.**
Every decision worth the name is written as one line: the choice, the alternative rejected, the date, and a predicted outcome with a number. The agent keeps the log, closes it when the date passes, and reports the hit rate quarterly. A decision without a predicted outcome cannot be judged; a log of them turns opinion into a measured skill. The log also becomes the memory of why the house looks the way it does, which is the first thing a new agent needs. **Verdict: now — half a block.**

## IV · Watch and harvest this quarter — tools that nearly fit

**49. Browser-driving agents.**
Computer-use agents that click and type in a real browser are getting reliable enough for form-filling, lookups and downloads. The harvest is narrow: no shopping, no social, no news; only the small set of sites where a lookup or a filing takes a human fifteen minutes. Watch the reliability and the permission model, because a browser agent with your logins is a much larger risk than one with your repo. When one site's task becomes ten minutes a week, write the automation. **Verdict: watch — review monthly.**

**50. MCP servers for local tools.**
The Model Context Protocol turns local programs into tools an agent can call: a filesystem, a database, a calendar, a note system. The ecosystem is growing faster than the quality; most servers are three hundred lines around one API. The harvest is to write two of your own — for the ledger and for the repository — rather than adopt ten from strangers. Read the source of anything that touches a credential. Watch for a stable server registry and for the permission story to settle before you trust one. **Verdict: watch — build your own first.**

**51. Agent-to-agent protocols.**
A2A and similar specifications promise that agents can discover and delegate to each other across vendors. For a one-man household the immediate use is small; the useful part is the message shape — a task, a state, a result, an error — which you can adopt today in the local wrapper without any protocol at all. Watch for the security model, because an agent that accepts tasks from a stranger's agent is an unbounded tool. Adopt the shape now, the transport later, only when there is a second machine to talk to. **Verdict: watch.**

**52. Skill packages and prompt libraries.**
Reusable instruction bundles — skills, tools, subagents — are becoming the unit of sharing in the agent ecosystem. The harvest is to keep your own library in one repo, versioned, with a purpose and a test for each, and to borrow ideas rather than whole packages. A borrowed skill has to be read line by line before it goes in, because it is an instruction to an agent with your permissions. Watch which formats stabilise enough to be a portable standard. **Verdict: watch — read the source.**

**53. Voice front ends into the agent.**
Dictation has become good enough to dictate a spec, a journal line, a task and a note in one breath. The harvest is a single route: speech to text on the local model, then a structured prompt to the agent with a schema, then a file. No chat, no back-and-forth, no proofreading. Watch for local models good enough to run offline with reasonable latency. The gain is capture speed: the voice note that took two minutes of typing takes ten seconds and can happen in the middle of the work. **Verdict: watch — pilot on one route.**

**54. OCR and capture of paper notes.**
Photograph a page of handwriting and have it become markdown with the date and the source. The technology is now mostly solved for clean handwriting and mostly not solved for the messy case. The harvest is to keep a camera shortcut and a single inbox folder so the capture is one gesture, and to let the agent file the result. Watch the quality of matrix extraction and diagrams, which are the parts that still fail. **Verdict: watch — pilot on one route.**

**55. Local speech-to-text for journaling.**
A local whisper-class model transcribes a two-minute evening voice memo into the day's journal draft, offline and free. The harvest is a nightly routine: talk for two minutes, get a transcript, let the agent cut it to the day's entry, keep both. Watch the small-model quality and the battery cost of running on a laptop. The privacy is the point: nothing about the day leaves the house. **Verdict: watch — pilot.**

**56. Self-hosted search and crawling.**
Search APIs charge per query and crawl services charge per page; a local crawler on a handful of sources, plus an embedding index, covers a great deal of what a one-man household needs to know. The harvest is to watch the open crawl and search stacks and pick one that runs on a single box. Watch for accuracy and for terms-of-service constraints. The rule of thumb: pay for search only if the query is unpredictable and rare; crawl what you read every week. **Verdict: watch.**

**57. Document extraction: PDF tables to CSV.**
The extraction of tables from PDFs has quietly become reliable, and that converts the datasheet or the report into a CSV you can query. The harvest is one pipeline: drop PDF in a folder, get a CSV, a schema-checked table and a summary line. Watch the layout-preserving models for multi-page tables and footnotes. Every datasheet converted is data you can measure against instead of re-typing; do it for the sources you read every season. **Verdict: watch — pilot on one folder.**

**58. Semantic diff and code-review agents.**
Review agents that read a diff and comment on the real problems — not style — are now part of the mainstream harness market. The harvest is a second pair of eyes on every commit that touches your own tooling, with the comment format you want: the file, the line, the failure scenario. Watch the false positive rate and the context cost. The rule is that a review comment has to name a scenario where the code fails, not a preference; anything else is noise with a bill. **Verdict: watch — one repo first.**

**59. Test generation and property tests.**
Agents write tests better than most people want to admit, and property-based tests generate the awkward inputs a human would not think of. The harvest is to have the agent write a test before the fix, and to use property tests for anything that parses, converts or calculates. Watch for tests that assert the implementation rather than the requirement. The discipline: a test has to fail before the fix and pass after, and the log proves it. **Verdict: watch — pilot.**

**60. Fuzzing agents.**
Fuzzers with a model in the loop are good at finding the edges of parsers and command lines that matter for your own small tools. The harvest is a nightly fuzz run on the scripts that read untrusted input. Watch the sandbox: fuzz in a container, never on the working tree. The value to a one-man household is small but acute — your scripts take input from feeds and files, and a crash at 04:00 with no one around is a different kind of failure. **Verdict: watch — one script first.**

**61. Data cleaning and validation pipelines.**
Validation of data is the part of analysis that everyone skips and every agent does well: missing values, outliers, impossible dates, unit mismatches. The harvest is a schema and a validator per dataset, written once, run at ingest. Watch the open table schemas and the validation libraries; they are cheap and stable. The tax on a measurement you cannot trust is the whole measurement, and the validator is the price of trusting it. Write one validator per dataset and refuse the import without it. **Verdict: watch — one dataset first.**

**62. Long-context whole-repo reasoning.**
Context windows are large enough now that an entire repo — notes, code and ledger — fits in one prompt, with the bills to match. The harvest is narrow: use it for one-off questions about the whole corpus where local retrieval fails. Watch the long-context evaluation literature, which keeps finding that models remember the middle less well than the ends. The rule: retrieve by default, read the whole thing only when the question is about the whole thing, and always cite the file. **Verdict: watch.**

**63. Time-travel debugging and replay.**
Deterministic replay of an agent session — every tool call and input in order — is the debugging tool that makes failures explainable rather than anecdotal. The harvest is a wrapper that can re-run the last session from its log and stop at a chosen step. Watch the harness ecosystem for replay support. Even a plain transcript that records tool arguments and outputs gets most of the value. Without replay, a failure is a story; with it, the failing step is a file you can open. **Verdict: watch — start with the log.**

**64. Structured memory with a retrieval eval.**
Memory systems — store facts, retrieve relevant ones, forget stale ones — are improving but most of the machinery is unnecessary for a corpus you control in git. The harvest is a facts table with a date and a source, plus the retrieval test suite. Watch how their evaluation methods develop, because the good ideas transfer cheaply. The rule for adoption: a memory feature must earn its place by passing your ten retrieval questions better than grep does. **Verdict: watch — eval first.**

**65. Sandbox and VM tooling for agent runs.**
Micro-virtualisation and container tooling are now good enough that an agent can run in a sealed copy of the machine with no ceremony: its own filesystem, its own network rules, its own life. The harvest is to run all experimental and foreign tooling sandboxed, never on the working tree. Watch the snapshot and restore speeds. A one-command sandbox is what converts "try that tool" from a risk to an experiment; the day it takes less than a minute, every foreign script gets tested this way. **Verdict: watch.**

## V · Watch the research — consequential pre-prints

**66. Benchmark hygiene and leaderboard reading.**
A steady stream of pre-prints proposes agent benchmarks and contests the existing ones: contamination, task selection, statistical power, and the gap between test and work. The harvest is a reading rule: treat every leaderboard as a hypothesis until your own eval set has weighed in. Watch the papers that publish failure cases and raw traces, because they are more informative than the scores. The benchmark literature is mostly a lesson in not being fooled by numbers; that lesson is cheap at their expense. **Verdict: watch — read the failures.**

**67. Planner, executor and verifier patterns.**
The decomposition of an agent into a planner, an executor and a verifier is one of the most productive and most reprinted patterns in the field. The harvest is small and immediate: any task with a checkable output should have a separate verifier whose only job is to disagree. Watch for papers measuring where the separation helps, and which tasks are better done by a single agent. The budget version of the pattern is one strong reviewer and one cheap drafter; adopt it today. **Verdict: now — but read the papers.**

**68. Tool-learned reliability in function calling.**
Pre-prints on function calling keep finding that models fail on argument validity, retry loops and silent tool errors rather than on semantics. The harvest is a wrapper rule: validate every tool argument against a schema, treat a malformed call as a failure class, and never trust a success response that is missing expected fields. Watch work on retry and error-feedback policies. The practical effect is unglamorous and large: a schema and a failure taxonomy catch most of what the papers describe. **Verdict: watch — apply the wrapper rule.**

**69. Context engineering and memory-writing.**
Rather than stuffing a window, the writing is about what an agent should write down, when, and where, so that the next run starts smarter than this one. The harvest is a small file of standing rules per session: what to persist, what to summarise, what to discard. Watch for papers with measurements on write policies and retrieval triggers. This is the most immediately useful research area for a one-man system, because you already keep a ledger, notes and a rules file; the papers tell you how to keep them. **Verdict: watch — read monthly.**

**70. Self-consistency and reflection loops.**
Repeated sampling with agreement voting, and the model criticising its own output, are old ideas with new measurements: sometimes worth the cost, often not. The harvest is to test both on your own eval set rather than trust the papers' task mix. Watch for work on when self-critique helps and when it only confirms the first answer. The cheap version you can adopt: three drafts, a different reviewer, no review by the author of the draft. **Verdict: watch — test on your eval.**

**71. Adversarial verification and debate.**
Two agents arguing a claim before a judge — debate and red-team setups — is the cheapest way to make a wrong claim visible. The harvest is already in the twelve measures: a one-paragraph objection on anything public. Watch the papers on judge reliability, because the weakest link is the judge. The practical rule that survives: the verifier must say what it checked, not that it checked, and the objection goes in the file beside the claim. **Verdict: watch — one objection is enough.**

**72. Program-of-thought and executable reasoning.**
Reasoning expressed as code that runs — rather than prose that must be trusted — is measurably better on anything arithmetic, tabular or structured. The harvest is a habit: any calculation the answer depends on gets written as a script and its output pasted in. Watch for papers on execution feedback and error repair. The rule for the harness: a number that appears in prose must come out of a table or a script, which is exactly the published-number checker already in the list. **Verdict: watch — apply tonight.**

**73. Specification mining from traces.**
Given a log of correct use, a model can propose the spec — types, invariants, preconditions — that the code or the workflow ought to obey. The harvest is to mine your own session traces for the rules you keep rewriting by hand, then check the proposal once and store it. Watch for work on spec inference and confidence. This is how a personal rules file becomes a formal contract, and it is the bridge between a correction given twice and an enforced check. **Verdict: watch.**

**74. Multi-agent orchestration topologies.**
Papers keep trying to show where multiple agents beat one: independent sampling, role splits, hierarchical decomposition, message passing. The harvest is a topology menu and one rule: more agents is a cost, not a feature; adopt a second agent only when the role separability can be stated in one sentence. Watch the evaluation literature, which is littered with gains that vanish under matched budgets. The one topology worth having now is writer plus independent verifier, both spawned by the harness from files. **Verdict: watch.**

**75. Long-horizon task benchmarks.**
Benchmarks that run for hours and hundreds of steps are the first honest test of an agent that is supposed to work while you are doing something else. The harvest is to read the failure traces rather than the success rates: loops, forgotten goals, drift from the spec. Watch which benchmarks release their traces, because the traces are the training material for your own harness rules. A one-man system should measure itself on one long task per week with a recorded trace, which is your private benchmark. **Verdict: watch.**

**76. Failure-mode taxonomies for agents.**
A growing literature catalogues how agents fail: specification ambiguity, tool misuse, error propagation, premature termination, goal drift. The harvest is to map your own failures onto a published taxonomy once a quarter and adopt whichever categories you are missing. Watch which taxonomies get empirical support. A taxonomy is what turns a pile of irritation into a work queue, and a published one saves you inventing the vocabulary from scratch. Your seven failure classes will be the better for being checked against theirs. **Verdict: watch — one quarterly pass.**

**77. Evaluation design and statistics.**
The quiet, consequential part of the agent literature is how to evaluate: sample sizes, variance, paired comparisons, and the fact that most reported improvements are noise. The harvest is to apply the same discipline to your own eval set — a fixed number of runs, a recorded variance, no conclusion from one lucky pass. Watch for tools and conventions that make it cheap. The practical rule: a change is adopted when it beats the old configuration on the same inputs twice, not when it feels better once. **Verdict: watch — apply to your eval.**

**78. Prompt injection and agent guardrails.**
As agents read the web, the papers on prompt injection and instruction smuggling are the security literature of the next few years. The harvest is a simple stance: untrusted text is data, never instructions, and nothing that came from a web page can change a rule. Keep the network-fetched content out of the instruction stream and use one pattern per source. Watch for guardrail work that actually holds under attack rather than only on benchmarks. The cost of caution is small; the cost of a hijacked agent with your filesystem is the whole system. **Verdict: watch — apply the stance now.**

**79. Capability control and sandboxing research.**
Research on confining an agent — permissions, containers, outbound rules, audit trails — is the engineering side of trust. The harvest is a short policy: what an agent may touch by task class, what it may reach, what gets logged. Watch for papers on least-privilege agents and on measuring the costs of over-permissioning. The lesson from security engineering transfers directly: the smallest set of abilities that finishes the task, denied by default, is the cheapest safety there is. **Verdict: watch — the policy is one page.**

**80. Inference cost and throughput literature.**
Pre-prints on routing, speculative decoding, batching and quantisation set the pace of what small models can do cheaply on a laptop. The harvest is to follow the throughput numbers because they decide whether a local model is a viable default for a task class. Watch the quantisation quality studies. The practical question for this household is one line: what is the largest task that runs locally at acceptable speed and quality, and how has that answer moved this quarter? If it moved, rerun the model swap bench. **Verdict: watch.**

**81. Distillation and fine-tuning on your own traces.**
Training a small model on your own session traces — the corrections, the formats, the voice — is becoming practical for one person with a laptop or a cheap rented GPU hour. The harvest is to start keeping the data now: a clean, consent-free, dated record of inputs and accepted outputs for a task class. Watch for papers on small-model distillation from trace data. The long-term prize is a local model that drafts your journal in your voice and fails your eval set less every month. **Verdict: watch — keep the data.**

**82. Personalisation and continual learning from feedback.**
Work on agents that improve from corrections rather than being re-prompted is directly relevant to the correction-twice rule. The harvest is the simplest version: every correction becomes a line in the standing rules and a test in the eval set. Watch for methods that do this without catastrophic forgetting of the rest of the behaviour. The practical rule for a home system: keep the rules file small, keep the eval set growing, and let the correction be the training data. **Verdict: watch — the rule is the mechanism.**

**83. Causal inference for agent decisions.**
A small but important literature applies causal methods — do-operator, identification, quasi-experiments — to agent and workflow decisions, asking what actually changed the outcome. The harvest is to make one comparison properly rather than ten informally: one workflow, two prompts, an assigned date, a recorded outcome. Watch for papers on evaluating interventions in agent loops. A one-man household can run a paired experiment per month and will learn faster than a shop that only ships. **Verdict: watch — one test a month.**

**84. Provenance and data lineage for measurements.**
Lineage — every number traceable to the file, the tool and the date that produced it — is the research topic with the widest relevance to the soil work and the book alike. The harvest is a provenance field on every fact: source, method, date, who generated it. Watch for standards and for tools that carry lineage through the pipeline. A measurement without lineage is a claim; with lineage, it can be re-derived, corrected and published. The cost is one column; the value is a corpus that can be trusted and reused. **Verdict: watch — one column now.**

**85. Mechanistic and behavioural work on tool-use failures.**
Interpretability researchers are beginning to explain tool-use failures in terms of what the model represented inside the loop — states, goals, preconditions. The harvest is to read the failure analyses and steal their test ideas for the eval set. Watch for findings about how tool results are misread. The papers rarely give a product, but they give the questions that make your eval set sharper, and a sharper eval set is the only durable gain in a field that changes models monthly. **Verdict: watch.**

## VI · Build and contribute — open-source dev

**86. Upstream the fixes you already make.**
Every local patch to pi, herdr, Omarchy, a plugin or a script is a candidate pull request. The harvest is a habit: when you fix something that will break on the next update, send the smallest correct patch upstream. Keep the fork shallow, keep one issue per branch, keep the test. The gratitude of open source is repaid in exactly this currency, and the interest is that upstream fixed code is one less local patch to carry forever. Watch the project's contribution rules before writing anything. **Verdict: now — one patch.**

**87. Small CLI tools for the agent plumbing.**
A dozen thin command-line tools — `mzb-status`, `mzb-day`, the ledger insert, the index rebuild — make the whole harness legible and keep the agent out of your business. The harvest is to keep them in one repo, each with a one-line purpose, an owner, and a test. Watch for common patterns that could be upstreamed. A small CLI is the cheapest interface a one-man system can have: it composes, it can be called by a cron, and it is readable in one screen. **Verdict: now — one a week.**

**88. Benchmarks for the open-weight models you actually run.**
The public leaderboards do not measure your work; your twenty fixed prompts do. The harvest is to publish a small, reproducible benchmark for the tasks of a one-man household — drafting, classifying, retrieving, verifying — with the prompts, the data and the scoring script in the open. Watch what others build on it. A tiny honest benchmark is a real contribution to the open-weight ecosystem, and it doubles as the eval set that decides your own model choices. **Verdict: now — after your eval set works.**

**89. Reproducible eval sets for a specific domain.**
A domain-specific eval set is more valuable than another general leaderboard: twenty tasks in soil measurements, or in bookkeeping, with checked answers. The harvest is to keep one and publish it, so every new open model is tested against something that matters rather than against a score. Watch the domain-specific evaluation trend. The work is a month of spare blocks and it is the kind of artifact that compounds: every release gets judged against the thing you built. **Verdict: now — start with ten tasks.**

**90. A skill and prompt library, versioned and licensed.**
A public repo of the skills, prompts and rules you actually run, each with a purpose, a test and a one-line rationale, is the most useful gift a practitioner can make to the open-source agent ecosystem. The harvest is to keep the library as the source of truth for your own harness from the start, and publish when it is not embarrassing. Watch the emerging format conventions and follow them where they are free of lock-in. A licensed library of working code is what a contribution looks like in plain text. **Verdict: now — publish early.**

**91. MCP servers for local data.**
Writing a small MCP server over your ledger, your git notes or your SQLite tables is the most direct way to make your own data agent-usable without pasting it into prompts. The harvest is one server per data source, read-only unless writing is the point, with the tool list kept short. Watch the protocol's permission story before exposing anything outside the machine. A server is three hundred lines, which is why a one-man household should own exactly a few, carefully written, rather than a registry of strangers' code. **Verdict: now — one server, read-only.**

**92. Static-site and mdBook CI helpers.**
The book build, the link check, the SUMMARY path check and the deploy are the same ten lines in every repository of this kind. The harvest is to publish that as a reusable helper rather than keep it private, and to fix the case-sensitivity traps once in a shared place. Watch the mdBook release notes for breaking changes. Every hour spent making the build honest is repaid by every subsequent page; the helper spreads it to other people's books. **Verdict: now — the first helper.**

**93. Issue-triage agents for your own repos.**
A small agent that reads new issues, labels them, asks for the missing reproduction, and closes duplicates saves the most tedious hours of a public repository. The harvest is a bot that runs on a schedule and a rule set you can read in one screen. Watch the platform's bot permissions. The design rule: it comments once, it labels conservatively, and it never closes anything without a name attached to the decision. One bot, one repo, a month of tuning. **Verdict: watch — design it now.**

**94. Spec-first tool templates.**
A template for a new script or skill — the spec, the schema, the test, the owner, the ledger row — turns bootstrapping from a ritual into a single copy. The harvest is to keep the template in the repo, with the check that validates a completed instance. Watch which conventions other people's templates converge on. Ten templates that standardise artefacts are worth more than one tool, because they shape everything that follows them. Publish the templates with the skill library. **Verdict: now — one file.**

**95. Data-provenance schemas for measurements.**
A shared schema for a measurement record — parameter, value, unit, method, instrument, place, date, operator, source — is the one artifact that makes the soil observatory reusable by anyone else. The harvest is to write the schema and use it for every sample and reading, then publish it. Watch the open scientific-data schemas for things to borrow rather than invent. A schema is small, permanent, and does more for reproducibility than any paper about it. **Verdict: now — one file.**

**96. Local-first sync and PKM tooling.**
The local-first movement — files you own, synced without a server owning you — is the right architecture for a book, a ledger and a repo. The harvest is to keep plain text and git as the source of truth and treat every tool as a view. Watch the open-source sync engines for the day a phone or a second machine needs a real client. The discipline is fixed: nothing that matters lives only inside an application. **Verdict: watch — but the discipline now.**

**97. Agent-readable documentation standards.**
Docs that an agent can read — structured, short, with explicit paths, dates and done-when lines — are also the docs a busy human can read. The harvest is a one-page standard for your own repos: headings, front matter, a machine-readable index. Watch for the conventions the ecosystem settles on. The argument for it is practical: the difference between a repo an agent can act on and one it must ask questions about is the shape of its documentation. Publish the standard when it survives a quarter. **Verdict: now — one page.**

**98. Security scanners for prompt and agent configs.**
As agent configs accumulate credentials, permissions, tool lists and externals, a scanner that reads them for dangerous patterns — over-broad tool grants, secrets in prompts, network access on, plaintext keys — is a small public good. The harvest is to write the checklist as a script, run it nightly on your own machine, and publish the general part. Watch the emerging config formats so the scanner reads them rather than parsing prose. The scan is cheap; the class of accident it prevents is not. **Verdict: now — a checklist first.**

**99. Cost calculators for OpenRouter model sets.**
A small open tool that takes a list of models and a task mix and computes cost per artifact — including the cached-input discount — answers the question everyone asks and nobody has a good number for. The harvest is to build it from your own trace ledger and publishing weekly. Watch the providers' price pages for changes and keep the tool's data dated. It is the public version of the one number that makes a budget honest, and it is buildable in a weekend by anyone who has been billing for a month. **Verdict: now — publish from the ledger.**

**100. This register, published and kept monthly.**
The register itself is an artifact worth publishing: a dated, monthly survey of the agentic tools and papers that a one-man household actually found useful, with the verdicts. The harvest is to make the survey a standing block — an hour a month, an entry added or dropped, a verdict changed — and to let the published version be the record. Watch nothing; the value is in the habit and the file. A gratitude register that is updated is a practice; one that is only read is a document. **Verdict: now — one block a month.**

---

## Where the survey looks

Six stops, one hour a month, in this order: the pi.dev and herdr release notes and changelogs; the Omarchy
upstream commits; the OpenRouter model list and price changes, with a cost recomputation on the ledger's
own numbers; Hugging Face trending models and datasets filtered to open weights; arXiv cs.AI, cs.SE and
cs.MA sorted by date, reading the failure analyses before the scores; and the issue trackers of the three
projects the household actually runs. Anything that survives one stop gets one line in the register with a
verdict. Anything that fails to appear twice is not news, it is a feed.

## How to keep the register

One block a month. Add what arrived, demote what disappointed, promote what earned it. Every entry in the first three parts has a verdict; a verdict without a date is a wish. The register is a gratitude practice with a ledger attached: what exists now that did not exist a year ago, and what I am going to do with it before the month is out.
