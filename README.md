# Jermey Wallace — Zuxas

Navy FC transitioning into AI/tech. Most of what I build lives at the intersection of **agent infrastructure**, **data pipelines**, and **domain-specific simulation**.

## Featured work

### [claude-harness](https://github.com/Zuxas/claude-harness)

Reusable scaffold for Claude Code. Persistent knowledge blocks, dual-model routing (Claude for complex work, Gemma locally for bulk compilation), three-agent planner/executor/evaluator pattern, idempotent scaffolding scripts for both PowerShell and Bash. Published as a template after proving the pattern on my own daily workflow.

Convention-first: `CONVENTIONS.md` and a working pre-push secret-scan hook travel with the scaffold so forks inherit the discipline.

### [mtg-sim](https://github.com/Zuxas/mtg-sim)

Goldfish + Monte Carlo simulator for competitive Magic: The Gathering. Rules-correct game engine (mana, combat, keywords, turn structure), archetype-level Action Priority Lists, matchup gauntlets, AI-assisted tuning loops. ~45k lines of Python, built against real tournament data.

Uses my sibling repo `mtg-meta-analyzer` for card data; cross-repo coupling is tracked openly as an issue rather than swept under the rug.

### [mtg-meta-analyzer](https://github.com/Zuxas/mtg-meta-analyzer)

PyQt6 desktop tool for competitive MTG tournament analysis. Scrapes 262k+ real match records across 5 formats from MTGTop8, MTGDecks, and melee.gg; stores everything in local SQLite. ML-backed archetype classification via Card2Vec embeddings and KNN, cross-source dedup, optional Claude-powered analysis tab.

Active development for 18+ months. Primary daily-driver tool for my own competitive prep.

## Currently

- Career pivot into AI/tech. Some networking coursework done; Security+ on the list
- Extending `claude-harness` as a general pattern for agent-based workflow automation
- Captain of [Team Resolve](https://github.com/Zuxas/TeamResolve). Personally qualified for 5 Magic: The Gathering Regional Championships

## Interests

Agent infrastructure, local-model code generation, multi-repo tooling, CLI ergonomics, competitive gaming systems, anything where "how the human + AI + code interact" is the actual design problem.

Reach me via issues or discussions on any of the repos above.
