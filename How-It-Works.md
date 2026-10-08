# How It Works

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│     Agent sessions (Claude Code, Codex CLI)      │
│  Session A        Session B        Session C     │
└──────┬───────────────┬────────────────┬──────────┘
       │               │                │
       │  Stateless HTTP (MCP protocol) │
       └───────┬───────┘                │
               ▼                        │
    ┌──────────────────────┐            │
    │  MCP Streamable HTTP │            │
    │  Server (port 8765)  │◄───────────┘
    │                      │
    │  - MCP tools (/)     │
    │  - REST API (/api/*) │
    │  - WebSocket (/ws)   │
    └──────────┬───────────┘
               │
               ▼
    ┌──────────────────────┐
    │ MultiProjectGraphStore│
    │  - In-memory graphs  │
    │  - Write-through     │
    │  - Auto-compact      │
    └──────────┬───────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
~/.knowledge-graph/
├── user.json          (global)
├── maintain.json      (maintenance agent's lessons)
├── sessions.json
└── projects/
    ├── my-app/graph.json
    └── other/graph.json
```

## Two-Level Model

Knowledge is split into two levels, all stored centrally. A third level, `maintain`, holds the maintenance agent's own craft lessons; it is never preloaded, searched, or rendered with the other two, and only maintenance runs write to it.

| Level | What Goes Here | Storage Location |
|-------|---------------|-----------------|
| **user** | Cross-project wisdom: preferences, meta-learnings, architectural principles, personal patterns | `~/.knowledge-graph/user.json` |
| **project** | Codebase-specific: architecture decisions, dependencies, debugging discoveries, conventions | `~/.knowledge-graph/projects/<slug>/graph.json` |

The user graph is a singleton — one file, always loaded. Project graphs are loaded on demand when a session registers with a `project_path`.

## Nodes and Edges

The graph has two entry types:

**Nodes** — Named concepts, patterns, or insights:
```json
{
  "id": "auth-token-refresh",
  "gist": "JWT refresh uses sliding window; silent failure if session expired",
  "notes": ["discovered during auth debugging 2025-01"],
  "touches": ["src/auth/refresh.py"]
}
```

**Edges** — Relationships between nodes, files, or concepts:
```json
{
  "from": "auth-module",
  "to": "session-handler",
  "rel": "requires-init",
  "notes": ["token validation assumes active session"]
}
```

Edges can reference node IDs or file paths directly — you don't need a node for every file.

## Data Flow

1. **Session starts** → the SessionStart hook preloads a compact core (the top-scored nodes of both levels, within each harness's hook limit in the unit it counts: 9,500 UTF-16 units in Claude Code, 9,000 bytes in Codex, 10,000 bytes in Antigravity) plus a `session_id` into context before the first message — zero tool calls, and a user-visible one-liner confirms it. The preload names itself a partial view, and the system holds the agent to the follow-through: the server tracks whether the session has made the loud read — `kg_read(session_id)`, which renders the full graph without repeating the preloaded gists — and the per-prompt reminder hook keeps nudging until it happens. The "I have recalled KG Memories" announcement belongs to the full read, not the preload. If the server was still warming up, the agent falls back to calling `kg_read(cwd)` explicitly (in Codex, that same fallback often means the plugin's hooks are not trusted yet, and the read adds a hint when no Codex session in the project has reported hooks). Subagents never receive the preload; the main session puts the relevant gists or kg_* instructions in their dispatch prompts. Claude Code/Codex resume and fork recover KG identity from transcript markers. A fork copies state to its own KG session; `clear` starts fresh. On compaction the shared hook re-renders the core because the summary may have squeezed it out. This is harness-specific lifecycle behaviour; the experimental Antigravity adapter does not yet reconcile checkpoints.
2. **Every prompt** → the reminder hook posts the prompt to the server; until the loud read happens the answer is always the full-read nudge, and after it the server matches the prompt's terms against both graphs and injects up to 4 relevant hits with the prompt (see "Ambient Recall and Capture" below). Nothing to say → a staged reminder from the recall/capture/wrap-up pools.
3. **During work** → the agent calls `kg_put_node`/`kg_put_edge` to capture insights; meanwhile the tool-event hook reports each file the agent reads or edits (the server answers with the memory about that file) and what it fetches (the server nudges a capture when re-derivation is proven).
4. **Write-through** → Content changes and promotions trigger atomic saves; read timestamps and maintenance also use the periodic persistence thread
5. **Background maintenance** → Periodic thread (30s) runs compaction and orphan pruning; if chores are on, a prompt can also dispatch a small detached maintenance run (see "Chores" below)
6. **Multi-session** → `kg_sync(session_id)` gets surviving updates since the previous sync, or session start before the first sync; it does not report deletion/rename tombstones

All operations use the shared store. Failed saves are logged and remain dirty for retry; a crash can still lose unsaved work.

A first `kg_read` without a project directory opens user memory only. Home-directory and folderless Codex app sessions are also user-only unless an existing graph identifies them as a project. A later `kg_read(session_id, cwd)` can attach a project; an attached session cannot switch to another one. Recall and capture follow that registered scope.

## Ambient Recall and Capture

Since 0.9.24 the hooks are thin couriers and the server is the brain: each hook posts its raw payload and prints whatever ready-made hook output returns — bash parses nothing, and any failure silently falls back, so a hook can never break a session.

**Recall at the prompt** (`POST /api/prompt_context`): only the humanly-typed part of the prompt participates — harness records (task notifications, image-paste placeholders, dragged file paths) carry no user intent and inject nothing, while path tokens reduce to their basename, which can still legitimately match a node's touches. The remaining text's terms (stopword-filtered, length-floored) run through the same search core as `kg_search`: tokens contribute their `./_-` subtokens, terms match through a light stem (schedule ≈ scheduling), adjacent subtokens form bigram terms whose IDF reflects co-occurrence rarity, occurrences are field-weighted (a term in a node's id or gist outweighs a passing mention in notes), and IDF is sharpened so one term naming the right node isn't outvoted by several dull ones. The injection carries the search's whole neighbourhood: matching unseen nodes with full gists, already-seen nodes as bare `id (in context)` anchors (attention re-focus at near-zero budget), and the connection edges between them — recall reads as related knowledge, not isolated lines. Three gates keep precision: a corroboration threshold decides whether the match is strong enough, an evidence gate keeps lexical strays silent (a hit must be corroborated by a second term, near-unique in the graph, or named by the node's own id/gist — one moderately common word brushing somebody's notes stays quiet), and at least one *unseen* node must be present — an all-seen match set injects nothing. Hits inject in evidence-quality order, sharpest first. Node gists never inject twice (marked seen); edge lines dedup cite-once per injection only, by design — a repeated edge is a small trace refreshing focus an earlier render may have lost.

**Recall at the file** (`POST /api/tool_event`, since 0.9.41): when the agent reads or edits a file (Read, Edit, Write, MultiEdit, NotebookEdit, Codex's `apply_patch`, and shell commands that plainly read one: `cat`, `head`, `tail`, `less`, `sed -n`, `grep`, `jq`, `nl`, `rg` with explicit file operands. For Codex, relative operands require an explicit absolute workdir or an exact match to a completed command in the rollout; missing or ambiguous directory evidence is skipped), the server looks the file up in a reverse index of every node's `touches` (relative, `~`, absolute and `path:lines (anchor)` forms all normalise to the file) and returns the unseen nodes that name it, archived ones included and not promoted: at most 3, within 1,200 characters, at most 3 injections per session per 10 minutes. It arrives with the tool result, at the moment the agent is working on that file.

**Capture on re-derivation** (`POST /api/tool_event`, PostToolUse on `Read|WebFetch|WebSearch`, and under Codex, which has no Read tool, on shell reads): the server counts targets per project in `tool_events.json`. A nudge fires only when repetition proves a gap — a file read in a **second distinct session**, or the same URL/query hit twice — *and* no node references the target (touches, gists, notes all checked). First-time reads never nudge; noise paths (node_modules, venv, /tmp, .git…) never count; throttles cap it at one nudge per 10 minutes, three per session, one per target per day. The nudge arrives right after the tool result — while the distilled bottom line is still in working attention, capturable for the cost of one node write.

## Maintenance Debt

Since 0.9.25 every `kg_read` and preload renders a `DEBT:` line per graph after `HEALTH:`:

```
DEBT: HIGH (0.72) — 14 oversized gist(s), 7 unconnected, never maintained, active 4/7d — smeared: oxygen×48→oxygen-builder
```

The score is staleness × activity × deficit: days since the last *stamped* maintenance pass (saturating at 14), distinct active days in the last week (read stamps + tool-event traffic), and countable wear — oversized gists (>300 chars, the known compactor-stall cause), unconnected active nodes, long or dated ids (since 0.9.35), touches that no longer resolve and clusters of dated episodes waiting to be lifted into a principle (since 0.9.42), and **smeared terms** (since 0.9.31): an entity re-described in prose across many nodes' id+gist while one undated node plausibly owns it, rendered as `term×count→hub`. Smearing is what makes project-central vocabulary useless to search — IDF sees a saga, not a signal — and the maintain pass consolidates exactly one smeared entity per run (facts into the hub, satellites reworded to their delta plus an edge). Raw factors print next to the verdict so it can be sanity-checked at a glance. Debt factors are also how capture-doctrine changes reach old graphs: each rule lives as a factor, and chores propagate it automatically.

`/kg-maintain` is the pass that pays debt down — bounded (capped work categories, ~25 calls), resumable (`kg_progress` cursor), and self-stamping: the pass records `kg_progress` task `"maintain"`, and only that stamp resets staleness. `GET /api/maintenance_debt` surveys every graph on disk, neediest first — the hook for any dispatcher, from an in-session maintenance subagent (the skill ships the dispatch prompt) to a scheduled tick.

## Chores

Since 0.9.37 the server can pay debt down while you work, if you switch it on (`~/.knowledge-graph/chores.json`, `"enabled": true`; off by default because it spends quota). A prompt arriving is the trigger: it is the one signal that means "machine awake and this graph in use". The server picks one debt category and one or two targets itself, and launches a detached headless agent with only the kg tools, so the working session spends no context on it. A **chore** is that small unit; a **pass** is the full `/kg-maintain` runbook, dispatched the same way when a graph has gone 21 days without one and the week is running under its quota pace.

Guards: at most one run at a time, spacing and daily caps, a fresh quota reading required, never renaming or deleting a node a live session holds, never re-doing what an earlier pass declined, and never rewriting a node whose gist already changed twice in 30 days (repeated rewriting is the one maintenance pattern measured to degrade memory). Anchor chores repair `touches` whose files moved, using git's recorded renames; lift chores write the lesson several dated episodes share once, as a principle. Every decision, refusals included, lands in `chores.jsonl`.

Since 0.10.0 a chore runs through Claude Code or Codex (`"runner"`: `auto`, `claude`, `codex`), each gated on its own subscription's limits: Claude's status-line gauge, or the ChatGPT plan's windows, taken from the newest quota event across Codex's recently written session logs (a resumed old session counts). A missing, stale or inconsistent reading refuses the run, and the log says why. Since 0.11.0 `antigravity` is a third runner: gated on a live `agy -p /usage` reading, run as a tool-less agent that can reach only the kg tools your Antigravity settings grant, and refused while paid credits could be spent.

The same gauges drive **budget notices** (0.11.0): on hooks it already serves, the server tells a session once per window to plan its wrap-up at 80% of the five-hour window and to wrap up at 90%, and at 90/95% of the week. Claude Code's reading comes from the status-line file, Codex's from the session's own rollout, Antigravity's from `/usage`.

## Harnesses

The server makes every decision; a harness only carries events in and context out. Claude Code and Codex CLI use the same hooks, the same skills and the same `.claude-plugin/` manifest. What differs lives in one server module, `mcp_http/harness.py`: which harness sent an event (told from the hook's transcript path, or the MCP client's User-Agent), the preload budget, whether shell reads count as reads, whether the hook says where a shell command ran, and the hint a Codex session gets while the plugin's hooks are untrusted. The full survey behind this split, including Cursor and Antigravity, is in the repository under `docs/harnesses/`.

## Auto-Compaction

Maintenance runs after every write and on the periodic background tick. At most one of archive/refill acts per tick:

**Pass 1 — Archive** (when the active graph exceeds its character budget):
1. Score each eligible node using three percentile-ranked signals:
   - **Recency** — the latest of the last write, the last full read and the latest credit (an endorsement, a repeat or a maintenance credit). Any credit is recent use as of its stamp: a gist that works never needs the full read, and a right standing rule never gets rewritten.
   - **Connectedness** — Weighted in/out edges: `in_degree × 0.66 + out_degree × 0.33`. An edge to an **active** neighbour counts at full weight; an edge to an **archived** neighbour counts at 0.2 (so a cluster that archived together isn't scored as fully disconnected); edges to orphaned nodes count for nothing. A hub floor of `0.5 × log1p(total incoming + outgoing neighbours)` preserves structural credit while neighbours are archived.
   - **Usefulness** — decaying `kg_useful` endorsements (90-day half-life): at session wrap-up the agent marks the nodes that actually helped, judged against real results, and at the moment it notices one was missing when it was needed (about five a session, capped at ten). Reads don't count — a good gist never needs the full read. A repeat and a maintenance credit add the same stamps (see 5).
2. **Final score** = `0.25 × recency + 0.40 × connectedness + 0.35 × usefulness` (tie-aware percentile ranks)
3. Archive lowest-scoring nodes until graph is under `COMPACTION_TARGET_RATIO` (0.8) of the character budget
4. **Fresh tier** — The newest nodes by creation time are never archived while their render cost fits in 30% of the level's budget; a window by budget rather than days follows each project's pace. Between the fill ceiling and the budget, a rebalance swaps the best archived node for the worst active one when it wins by the resurrection margin.
5. **Maintenance is not use** — reads and rewrites by a maintenance pass or chore stamp no recency and promote nothing. A repeat (a new `instance-of` case under an older lesson) credits the lesson like an endorsement, dated on the case's day. A pass that judges a lesson should stay in view credits it deliberately (`kg_useful` with `credits=1-3`, 15 per pass); the credit fades like an endorsement, so the lesson stays only if sessions go on to find it useful. A credited orphan returns to the archive. The evaluator counts neither repeats nor maintenance credits as use.

Archived nodes get `_archived: true`. Their edges *to active nodes* remain visible as **memory traces** — strings you can pull. An edge between two archived nodes is hidden (you hold neither end), reappearing automatically once either end is promoted. Use `kg_read(session_id, id)` to promote a node back to active.

**Pass 1b — Resurrection** (runs after archiving):
Re-scores archived + active nodes together. If any pre-existing archived node outscores a just-archived node by ≥0.05, they swap — the better-scoring archived node is restored to active (bounded so a swap never pushes the graph back over the limit). This ensures archiving history doesn't permanently strand nodes that became well-connected after the fact.

**Pass 1r — Refill** (when the active graph sits *below* the fill ceiling):
The reverse of archiving. Whenever rendered characters are below `COMPACTION_TARGET_RATIO` (0.8) of the limit, the highest-scored archived nodes are promoted back to active until the ceiling is reached. Promotion is iterative — after each promotion the remaining candidates are re-scored, because the promoted node's edges just became live and raise its neighbours' connectedness. This lets a dense archived cluster lead itself back: pull the hub, its satellites re-rank to the top, pull them next. A candidate too large for the remaining headroom is skipped (it doesn't block smaller candidates behind it). Refill never runs on a tick that just archived, and the 0.8 ceiling sits safely below the 1.0 archive threshold — the two passes cannot thrash.

**Pass 2 — Orphan** (when the archived section exceeds 30% of the character budget):
1. Measure archived anchor lines — each costs exactly its rendered ID line in `kg_read` output
2. When archived chars exceed `ARCHIVED_BUDGET_RATIO` (30%) of the budget, demote the lowest archival-score nodes, including recency, connectedness and endorsements, to orphaned (`_orphaned_ts = now`)
3. Orphaned nodes are **invisible** in `kg_read` and `kg_sync` — they no longer consume context

## Three-Tier Node States

| State | In `kg_read` | In `kg_search` | Recovery |
|-------|-------------|----------------|---------|
| **active** | gist + its live edges visible | ✓ | — |
| **archived** | ID + edges *to active nodes* visible | ✓ | `kg_read(session_id, id)` → promotes to active (refill also promotes automatically when budget allows) |
| **orphaned** | invisible | ✓ flagged | search → `kg_read(session_id, id)` |

**Chain rescue:** reading an archived node promotes it to active AND rescues any of its orphaned neighbors back to archived — their IDs and edges reappear as crumbs to follow.

**Permanent deletion:** orphaned nodes with no recall after `KG_ORPHAN_GRACE_DAYS` (365 days) are permanently deleted from disk.

## Size Accounting (render == charge)

The system measures **exact rendered characters** to decide when to compact — it builds the same render plan `kg_read` shows and measures those very lines, so the budget and the visible output can never disagree:

| Component | Cost |
|-----------|------|
| Active node | its rendered `id: gist` line (notes/touches are on-demand, not charged) |
| Archived node | its rendered ID "anchor" line |
| Orphaned node | 0 (invisible) |
| Live edge | its citation line, charged once (cited under its first-rendered endpoint) |
| Archived–archived edge | 0 (suppressed — a string you can't pull) |

A single predicate, `core.utils.edge_is_live`, decides what counts as a live edge, and **both** the renderer and the estimator use it. The budgets are fixed: 22,000 rendered characters per level and a 50,000 target for the combined full-graph read. Active gists are preserved even when they alone exceed the target, and the fresh tier (up to 30% of a level's budget) is never archived. The figures were sized for measured Claude Code/Codex clients; oversized active graphs, full-node batches and other clients can exceed inline limits.

## Transport: Stateless HTTP

The server uses MCP's Streamable HTTP transport in **stateless mode**. Each request is independent — no session IDs preserved between HTTP requests by the MCP layer.

This is because Claude Code's MCP client doesn't preserve session IDs between requests (Codex's client works the same way against it). The server was tested with stateful mode and it failed — Claude Code simply doesn't send the `mcp-session-id` header back.

Session tracking for sync (`kg_sync`) is handled at the application level, not the transport level.

## Concurrency

- Thread-safe via a `threading.RLock` on the graph store; the session registry has its own lock (since 0.9.44)
- Every save is atomic (temp file, fsync, rename); a failed save keeps the graph marked unsaved, so it is retried and flushed at shutdown
- Multiple sessions, from Claude Code and Codex alike, can read and write simultaneously
- Two agents editing one node are arbitrated optimistically (since 0.10.1): `kg_put_node` refuses a write built on a stale view (the node changed since this session last saw it) or a partial one (it would replace notes or touches this session never read), and returns the node as it stands so the agent can merge and write again. Notes and touches you send replace the stored lists, so to add a note, read the node and send the full list
- Other sessions' writes are pushed: hook replies and `kg_put_node`/`kg_search` replies carry up to three gists of what other sessions wrote since this one last looked (never maintenance writes; user-level ones only from the same project). `kg_sync` returns the full diff
- The concurrent parts were modelled in Lean and reproduced against the real code (`formal/` in the repository)
