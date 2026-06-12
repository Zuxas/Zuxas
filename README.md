# Hi, I'm Jermey Wallace (Zuxas) 👋

I build data- and AI-native tooling in Python — end to end, mostly solo: scrapers, databases, ML, desktop UIs, simulators, and agent integrations. Most of it targets competitive *Magic: The Gathering*, which turns out to be a deep systems problem — large-scale data, classification, simulation, and optimization.

*Career-changer with a U.S. Navy systems background. Open to backend / data / AI-engineering roles.*

---

### Featured projects

**[mtg-meta-analyzer](https://github.com/Zuxas/mtg-meta-analyzer)** — Tournament analytics over a **260k+ real-match** SQLite database (5 formats, scraped from melee.gg).
- PyQt6 desktop app: meta trends, NxN matchup matrices, field-weighted deck EV
- Hybrid archetype classifier — alias/fuzzy rules **+ a scikit-learn KNN over 768-dim ModernBERT card embeddings** (up to 91% held-out accuracy, 147 archetypes)
- An **MCP server** exposing the database as read-only, agent-callable tools with explicit data-provenance labelling (Claude Code integration)
- ~347 automated tests

**[mtg-sim](https://github.com/Zuxas/mtg-sim)** — A full **rules-engine Monte Carlo simulator** for Magic (~121k LOC, Python).
- Real engine — mana validation, combat resolution, the stack, keyword parsing — *not heuristics*
- 1,000–30,000 iterations per matchup; parallelized across CPU cores (`ProcessPoolExecutor`)
- A scikit-learn win-probability model + 90+ archetype decision-logic modules

**[claude-harness](https://github.com/Zuxas/claude-harness)** — A reusable scaffold that extends Claude Code with persistent knowledge blocks and session-state checkpointing.
- A documented planner / executor / evaluator agent pattern
- Local-default (Gemma via Ollama) / Claude-opt-in model setup
- The applied instance runs an unattended nightly pipeline (generate → simulate → validate) across my other repos

**[Team Resolve](https://zuxas.github.io/TeamResolve/)** — A **live**, data-driven strategy site (GitHub Pages).
- 93 deployed playbooks; vanilla HTML/CSS/JS, no framework
- A Python exporter feeds **live win-rates from the analyzer database** into the playbook tables — a pipeline spanning three of my repos

---

### Stack

`Python` · `SQLite` · `PyQt6` · `scikit-learn` · `pandas` / `numpy` · `gensim` · `MCP` / `Anthropic API` · web scraping · `Git`

---

**Find me:** [LinkedIn](https://www.linkedin.com/in/jermey-wallace-4a6297133/)
