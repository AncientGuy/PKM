# Roadmap

# **The Agentic BASB Architect: A 100-Day Plan for AI-Driven Personal Knowledge Management**

A 100-day plan to build a PKM system by directing an agent, not by writing the code yourself. The
skill being trained is task decomposition: state the goal, set the boundary, review the diff. Cline in
VS Code is the agent; GitHub is the ledger; mdBook in Rust is the product.

| Component | Role |
| :---- | :---- |
| **Cline** | The agent. Creates files, runs commands, executes multi-step tasks from a prompt. |
| **VS Code** | The workshop. |
| **GitHub** | Version control, Actions, Pages, Projects. |
| **mdBook** | The book. Static site from Markdown. |
| **FOAM** | The linking convention — `[[wikilinks]]`. |
| **Rust** | mdBook preprocessors. |
| **Python** | Search, NLP, indexing. |
| **OpenRouter** | One API for every model; compare cost per task. |
| **Docker** | A reproducible build environment. |
| **Google Jules** | An async, PR-driven agent, for comparison. |
| **Modular / Mojo** | Exploration only. |

## Phase I — Foundations (Days 1–20)

**Week 1 · Scaffolding.** New repo from `foam-template`. `mdbook init` in `/book`. Put the whole 100
modules on a GitHub Projects board, one issue per module, with status, type and complexity fields.
Then deploy once by hand: `mdbook build`, push `book/book` to `gh-pages`. Do it manually first so
you know what the automation will do.

**Week 2 · First contact.** Install Cline, add an OpenRouter key. Prompt it with one-line declarative
tasks. Learn Plan mode vs Act mode; find where auto-approve is worth the risk. Have it run `ls -R`.

**Week 3 · CI/CD.** Ask for the workflow rather than writing it: `.github/workflows/deploy.yml`,
on push to main, Rust toolchain, mdBook, `peaceiris/actions-gh-pages`. Feed any runner error back to
the agent. Set `output.html.site-url` in `book.toml` so the 404 page links correctly.

## Phase II — Rust preprocessors (Days 21–50)

A preprocessor is a bounded decision space: JSON in on stdin, JSON out on stdout, `cargo build` to
check. That boundary is why an agent can work in it.

**Week 4 · Rust and a no-op preprocessor.** Have Cline teach while it codes: a hello-world, a
`mdbook-nop` binary implementing the `Preprocessor` trait.

**Weeks 5–6 · Wikilinks.** Rename the crate `mdbook-wikilink`; regex the links into slugified
Markdown links; test with `mdbook build`. Then make it robust: check the target file exists, mark
missing targets with a `broken-link` class, and write `#[test]` unit tests for the slugifier.

**Week 7 · Knowledge graph.** Backlinks need two passes, the classic compiler trick.
1. `mdbook-link-collector` walks every chapter, builds `HashMap<String, Vec<String>>`, writes
   `link_graph.json`, modifies nothing.
2. `mdbook-backlink-injector` runs after it, reads the graph, appends a Backlinks list per chapter.

Then `mdbook-tag-indexer`: collect hashtags and frontmatter tags, generate a virtual `tags.md`.

## Phase III — Python and AI (Days 51–80)

**Week 8 · Full-text search.** A Whoosh indexer in `scripts/indexer.py` (fields: path, title,
content; index in `book/search_index`). A Rust preprocessor runs it during the build and fails the
build on non-zero exit. Client-side JS queries the index.

**Weeks 9–10 · NLP.** `scripts/nlp_processor.py` with spaCy: NER → YAML frontmatter tags; then a
one-paragraph summary and the top 5 keywords by TF-IDF or noun chunks. Inject via preprocessor.

**Week 11 · Extend the agent with MCP.** Build a `fastmcp` server exposing `search_pkm`, backed by
the Whoosh index, returning the top three hits. Then use it from chat. The agent now works through
the tools it built.

## Phase IV — Hardening and synthesis (Days 81–100)

**Week 12 · Reproducibility and comparison.** `docker init`, then a multi-stage Dockerfile (build
with full toolchain, ship only binaries and scripts) plus a `compose.yaml` running `mdbook serve`.
Then hand one task already done by Cline to Google Jules and write up the difference: async PR-driven
vs local in-editor.

**Week 13 · Forward.** Install Modular and write hello-world in Mojo — enough to see what
systems-level Python would buy the NLP and search work. Document the code the agent wrote, and write
a README and CONTRIBUTING that explain the architecture and the Docker dev loop. Open the last two
days as "Reflections on 100 Days of Agentic Development", then start a `PKM v2.0 Roadmap` board:
vector search, graph visualisation, a Mojo preprocessor. The project ends by opening the next one.

## What the 100 days are for

1. **Decomposition is the skill.** Progress is proportional to how cleanly a large goal splits into
   verifiable, self-contained tasks.
2. **The environment is the contract.** Version control, CI and containers are the guardrails that
   make autonomy safe.
3. **Collaboration is iterative.** Human states intent, agent proposes the plan, human reviews.
   Knowing when to specify and when to let go is the lesson.

#### **Sources**

[Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) ·
[Cline Wiki](https://github.com/cline/cline/wiki) ·
[mdBook](https://github.com/rust-lang/mdBook) ·
[mdBook preprocessors](https://rust-lang.github.io/mdBook/for_developers/preprocessors.html) ·
[mdBook CI](https://rust-lang.github.io/mdBook/continuous-integration.html) ·
[actions-gh-pages](https://github.com/peaceiris/actions-gh-pages) ·
[Foam](https://foambubble.github.io/foam/) ·
[Foam backlinks](https://foambubble.github.io/foam/user/features/backlinking.html) ·
[OpenRouter API](https://openrouter.ai/docs/api-reference/overview) ·
[Whoosh](https://whoosh.readthedocs.io/en/latest/quickstart.html) ·
[spaCy](https://spacy.io/) ·
[MCP server example](https://auth0.com/blog/build-python-mcp-server-for-blog-search/) ·
[Docker + Rust](https://docs.docker.com/guides/rust/develop/) ·
[Google Jules](https://blog.google/technology/google-labs/jules/) ·
[Mojo](https://docs.modular.com/mojo/manual/get-started/)
