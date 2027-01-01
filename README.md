# mnemo

**Stop explaining your project to Claude Code every morning.**

mnemo reads your `CLAUDE.md` files, Claude's memory notes, your plans and your code. Before each prompt it gives Claude the few notes that matter, with a citation, in at most 800 tokens by default. The index stays on your computer.

For people who use Claude Code every day, on more than one project.

```bash
git clone https://github.com/mmct-jsc/mnemo && cd mnemo && ./install.sh   # Python 3.11+ and uv; .\install.ps1 on Windows
```

Then in Claude Code: `/plugin marketplace add mmct-jsc/mnemo`, `/plugin install mnemo@mnemo`, and restart. Every step is under [Quick start](#quick-start).

[![CI](https://github.com/mmct-jsc/mnemo/actions/workflows/ci.yml/badge.svg)](https://github.com/mmct-jsc/mnemo/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/mmct-jsc/mnemo)](CHANGELOG.md)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## How it fits together

Your notes and your code sit in one typed graph on your computer. A small local service searches it by words and by meaning, and the plugin hands the result to Claude. You can also open the graph and look around: the [live demo](https://mmct-jsc.github.io/mnemo/) shows the real viewer on made-up data.

```
[Claude Code plugin]   skills + hooks + slash commands
        |
        v   localhost HTTP
[mnemo daemon]         Python + FastAPI on 127.0.0.1:7373
        |
        +-- typed graph: memory_* nodes + code_* nodes + commit nodes
        +-- typed edges: applies_to / calls / routes_to / at_endpoint / touched_by / ...
        +-- per-edge confidence (0.0..1.0) for inferred inferences
        |
        v
[mnemo store]          SQLite + sqlite-vec  (~/.claude/mnemo/)
```

## Why

Claude's memory is scattered: `~/.claude/projects/<project>/memory/*.md`, a `CLAUDE.md` in each repo, design notes under `docs/plans/`, the global `~/.claude/CLAUDE.md`. Across projects the same lesson gets learned again, the same feedback gets given again, and the same design gets worked out again.

Your code stands in the same graph as your notes, so "where is this function called from?", "why was this commit made?" and "what did I ask for here last time?" are each one question.

When a session starts, mnemo gives Claude a map of what it knows. With each prompt it adds the notes and the code that fit. When Claude edits a file, mnemo updates its index in the background.

## What's new

Newest first. The full version-by-version diff is in [CHANGELOG.md](CHANGELOG.md).

### v6: finds more, and can hold an agent to your rules

- **The right note comes up more often (6.2.0).** Matches by word and matches by meaning are now merged by rank. On our own 80 test questions the right note was among the first five 55% of the time, up from 32.5%. Questions asked in plain prose are still the weak spot, at 18%.
- **Nothing is left out of the search by meaning (6.2.1).** In our own index 22% of the entries, every commit among them, could only be found by their exact words. A reindex now covers all of them, and `mnemo doctor` shows the coverage. The first reindex after the update can take longer than usual.
- **Rules, not only notes (6.1.0).** A rule file says what an agent must or must not do, and which command has to pass first. mnemo only warns by default; `MNEMO_GOVERNANCE_MODE=block` makes it stop the call.
- **Measured on tasks (6.0.0).** `mnemo eval-tasks` asks whether mnemo's tools can answer a question about your code and its history within a set number of calls.

### v5 — Mnem the prompt architect

- **MCP substrate reach (v5.5.0 + v5.7.0).** Five new 5-minute mount guides + smoke tests land alongside the Phase-1 flagships ([Cursor](docs/integrations/cursor.md) + [OpenAI Agents SDK](docs/integrations/openai-agents-sdk.md)): [Claude Desktop](docs/integrations/claude-desktop.md), [Continue](docs/integrations/continue.md), [Windsurf](docs/integrations/windsurf.md), [Zed](docs/integrations/zed.md), and now [Gemini CLI](docs/integrations/gemini-cli.md). One `mnemo mcp` stdio server, seven documented hosts, one tool surface — `docs/integrations/PICKS.md` is the rubric for the next pick.
- **Type a quick prompt into the dock; paste a polished prompt into any IDE.** The companion analyses your raw input against the typed Graph-RAG memory + code graph and emits a sectioned-markdown block (Problem / Context / Files / Acceptance / Anti-patterns / Prompt) ready to drop into Cursor / Claude Code / Continue / Copilot. The host LLM receives the same context Mnem has — without needing mnemo's MCP server itself.
- **`local_only` node flag + retrieval filter** — frontmatter `local_only: true`, any `_private` path segment, or a `[LOCAL ONLY]` body marker auto-flags a node. The prompt-architect skill passes `exclude_local_only=true` so paste-bound output never references locally-scoped notes. The dock surfaces a pre-emit warning whenever a flagged node was dropped before paste.
- **T9 in the open agent-memory benchmark** locks `mnemo.answer_correctness > vanilla.answer_correctness` in CI — the mirror of T1's `vanilla > mnemo` on rederivation. Both invariants together pin the typed-Graph-RAG substrate wedge.
- **v4.7.0 substrate** (the foundation v5 builds on) — locked 26-tool MCP contract test, Cursor + OpenAI Agents SDK 5-minute mount guides, flag-gated hosted `/v1/query` with API-key auth + metering + 429 quota enforcement, ROI dashboard card, and the published CC-BY-4.0 [agent-memory benchmark spec v0](docs/benchmark/agent-memory-spec-v0.md) with a reference MIT harness at `bench/`.

### v4.x — Nebula custom graph engine + design-system + responsive

- **The Nebula at `/graph` is now a custom WebGL galaxy.** The whole third-party renderer stack (cytoscape, then sigma + graphology) is gone. The layout is computed **server-side in Python** — a deterministic, community-separating spectral embedding sheared into a face-on **log-spiral galaxy**, cached by `scope_key + fingerprint + LAYOUT_VERSION` (the browser is a pure renderer). It is drawn by a purpose-built single-file regl renderer (`nebula-gl.js`): crisp extension-free SDF star points graded by galactic radius, a rendered barred core-glow + full-viewport deep-space dust, length/zoom-graded curved edge filaments, every-node labels (frame-budgeted), a slow GPU-only galactic drift, and click-to-focus that flies + freezes on the node. Scales to 11k+ nodes; idle costs zero.
- **C1 design-system contract** — every primitive value single-sourced in `app.css :root` + a guard test; a documented page-shell contract so the v3.2-class layout bug can't return.
- **Fully responsive / adaptive layout** — breakpoint tokens, off-canvas drawers, collapse primitives, a strict no-overflow rule, responsive-contract tests.
- Provider registry, a dedicated settings surface, and chat-surface/backlog refinements.

### v3 — Mnem, the agentic companion

- **A tool-using agent over your own memory + code graph**, not a pre-canned RAG box. Four providers behind one abstraction (Anthropic / OpenAI / Google / Ollama), BYO API keys (env > repo `.env` > OS keychain > 0600 fallback; never in `settings.json`).
- **Permission protocol** — risk-tagged tools; `confirm`/`danger` calls pause for `POST /v1/chat/<id>/permit`; `allow_always` persists per-project.
- **Conversations are first-class** SQLite rows with an SSE event stream; a `/chat` page + a **Mnem companion dock on every page**, plus the `mnemo:doc` skill (` ```mnemo-draft ` fences → one-click Save as memory).
- **MCP server** (`mnemo mcp`, stdio) — the same tool surface, so Cursor / Claude Desktop / Codex / Windsurf get mnemo for free.

### v2 — Code Intelligence + language parity + Workspaces

- **Typed code graph** — every `code_repo` becomes `code_module` / `code_function` / `code_class` / `code_method` / `code_route` / `code_component` / `code_endpoint` nodes with `imports` / `defines` / `method_of` / `calls` / `routes_to` / `at_endpoint` edges, plus commit provenance (`touched_by`) from git history.
- **Tier 1 tree-sitter ingestion** with full structural extraction at Python parity for **Python, JavaScript, TypeScript, Go, and Django**.
- **Tier 2 call-graph resolver** — scope resolution with constructor + `self`/`this` lookups (same-file 0.95, cross-file via imports 0.8).
- **Tier 3 framework extractors** — FastAPI / Flask / Express (backend) + React (frontend) emit routes/components anchored on a shared `code_endpoint` URI so cross-stack sitemap queries work.
- **Source auto-router** (`mnemo source add` classifies kind + dry-run preview + 50k-file guard), the **`/code` UI family**, **7 code skills**, and **named Workspaces** — switchable bundles of `project_keys` + filter prefs; with no active workspace the UI drops into BASE-only mode.

### v1.2 — Learning to Listen (carried forward)

- **Feedback events** (thumb up/down per hit; auto-detected re-queries flag missed hits), **MMR re-rank** to de-duplicate paraphrases, and a **coordinate-descent auto-tuner** over the 6-term scoring weights (MRR objective, threshold-gated).

## Quick start

Requires Python 3.11+ and [uv](https://github.com/astral-sh/uv).

```bash
# Install
git clone https://github.com/mmct-jsc/mnemo.git
cd mnemo
./install.sh    # or .\install.ps1 on Windows

# First index of your existing memory
mnemo reindex

# Add a code repo (auto-router proposes the kind)
mnemo source add ~/code/my-project   # picks code_repo when it sees .git/ + source files

# Open the UI
mnemo ui
```

The install script:

1. Syncs the daemon dependencies via `uv sync` (incl. tree-sitter + 8 bundled grammars).
2. Drops a `mnemo` shim onto your PATH (`~/.local/bin/mnemo`).
3. Registers the `mnemo mcp` server with Claude Code, wires a one-line status line (non-clobbering), and prints the two `/plugin` commands that install the plugin (commands + hooks + skills).

Then, inside Claude Code, run `/plugin marketplace add mmct-jsc/mnemo` and `/plugin install mnemo@mnemo`, and restart. The `/mnemo-*` commands appear immediately; the SessionStart memory banner + per-prompt auto-injection begin next session. Run `mnemo doctor` to confirm every link is green.

## Use mnemo from any MCP-capable agent

mnemo's MCP server (`mnemo mcp`, stdio) is provider-neutral — same 30-tool surface, any agent. Phase 1 of the substrate roadmap ships two flagship 5-minute mount guides:

- **[Cursor](docs/integrations/cursor.md)** (IDE-embedded) — one block in `~/.cursor/mcp.json`, window reload, done.
- **[OpenAI Agents SDK](docs/integrations/openai-agents-sdk.md)** (agent-loop) — Python + TypeScript snippets wiring `MCPServerStdio` directly to mnemo.

See **[docs/integrations/](docs/integrations/README.md)** for the full index, the selection rubric, and the deferred picks (Continue, Zed, Gemini CLI, LangGraph) with the rationale for each defer.

## Benchmark

The [**agent-memory benchmark**](docs/benchmark/agent-memory-spec-v0.md) (CC-BY-4.0) is mnemo's reproducible eval for typed Graph-RAG agent memory — the missing layer every modern AI coding agent reinvents in private. v0 defines 8 tasks (T1 follow-up → T8 budget compliance), 4 metrics (re-derivation rate, tokens-to-answer, citation precision, answer correctness), and 2 reference baselines (vanilla no-memory + reference mnemo).

- Spec: [docs/benchmark/agent-memory-spec-v0.md](docs/benchmark/agent-memory-spec-v0.md)
- Harness (MIT): [`bench/`](bench/README.md) — `Memory` Protocol, `run_task`, fixtures, baseline agents.
- First case study: [docs/case-studies/2026-05-mnemo-self-host.md](docs/case-studies/2026-05-mnemo-self-host.md) — real numbers from the dogfooded mnemo install.
- Live ROI on every install: `GET /v1/roi/summary` + the dashboard "ROI summary" card.

External implementations welcome — open an issue with a new task / metric / non-mnemo agent.

## Slash commands

- `/mnemo-query <text>` — ad-hoc memory query
- `/mnemo-add` — capture an insight as a new memory node
- `/mnemo-reindex` — full rescan of all sources
- `/mnemo-ui` — open the web UI
- `/mnemo-status` — daemon health, node counts
- `/mnemo-hooks <on|off>` — toggle automatic injection

## Skills

### v1 workflow skills (7)

| Skill | Phases |
|---|---|
| `mnemo:implement-platform` | requirements → analysis → design → decision → planning → specs → implementation → verification → docs |
| `mnemo:debug` | reproduce → hypothesize → instrument → bisect → fix → verify → RCA |
| `mnemo:refactor` | measure → propose → atomic commits → verify behavior + perf |
| `mnemo:add-knowledge` | novelty check → categorize → write → graph-link → reindex |
| `mnemo:query-knowledge` | intent classify → hybrid retrieve → budget-compress → cite |
| `mnemo:onboard-project` | scan → extract conventions → build initial nodes → user-confirm |
| `mnemo:review` | pull project review memory → checklist → review → capture lessons |

### v2 code skills (7)

| Skill | What it does |
|---|---|
| `mnemo:explore-codebase` | shape-of-the-codebase tour: top modules, central functions, route surface, lessons |
| `mnemo:trace-call` | walks Tier 2 `calls` edges from a target function; surfaces callers + callees with line ranges |
| `mnemo:trace-route` | the cross-stack sitemap walker: Component → Endpoint → Route → Handler → Service |
| `mnemo:explain-design` | synthesizes a design narrative from plan_doc + memory_project nodes |
| `mnemo:debug-with-code` | adds a phase-3 code-graph overlay to `mnemo:debug` (stack-trace → hypothesis chain) |
| `mnemo:why-is-this-here` | decision provenance: code → commits that touched it → memory_feedback that motivated them |
| `mnemo:impact-analysis` | blast radius via reverse `calls` + `routes_to` + `at_endpoint`, with `memory_feedback` warnings overlaid |

## Architecture

- [docs/architecture.md](docs/architecture.md) — three tiers, data model, retrieval algorithm, and what we deliberately don't do.
- [docs/plans/2026-05-09-mnemo-design.md](docs/plans/2026-05-09-mnemo-design.md) — full v1 design.
- [docs/plans/2026-05-11-mnemo-v2.0-design.md](docs/plans/2026-05-11-mnemo-v2.0-design.md) — full v2.0 (Code Intelligence) design.
- [docs/plans/2026-05-14-mnemo-v3-design.md](docs/plans/2026-05-14-mnemo-v3-design.md) — full v3 (Mnem agentic companion) design.
- [docs/plans/2026-05-16-mnemo-v4-design.md](docs/plans/2026-05-16-mnemo-v4-design.md) — full v4.x (design-system contract) design.
- [docs/plans/2026-05-17-mnemo-v4.6-custom-graph-engine-design.md](docs/plans/2026-05-17-mnemo-v4.6-custom-graph-engine-design.md) — the custom Nebula graph engine (server layout + WebGL renderer) design.
- [docs/workflows/index.md](docs/workflows/index.md) — guided summaries of the workflow skills.
- [docs/examples/sample-queries.md](docs/examples/sample-queries.md) — real queries against a real `~/.claude/` memory, with the actual scored hits.
- [CHANGELOG.md](CHANGELOG.md) — version-by-version diff.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

Hard rules:

- **No `Co-Authored-By` trailers** on commits. Ever.
- **No emojis** in code, docs, or commit messages unless explicitly requested.
- Conventional commit prefixes (`feat:` / `fix:` / `chore:` / `docs:` / `test:` / `refactor:` / `perf:`).
- HEREDOC for multi-line commit messages.
- Daemon binds to `127.0.0.1` only; never `0.0.0.0`.

## Support

mnemo is free. If it saves you an hour, you can [buy me a coffee](https://ko-fi.com/quoctrantrung).

## License

MIT — see [LICENSE](LICENSE).
