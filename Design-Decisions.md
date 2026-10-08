# Design Decisions

This page explains the "why" behind the major architectural choices. The project went through three iterations before landing on the current design.

## Why JSON Files, Not a Database

Previous iterations used Neo4j (graph DB) and Qdrant (vector DB). They were abandoned.

**The problem with databases:**
- Docker containers for 3+ services (PostgreSQL, Qdrant, Neo4j)
- Container orchestration, health checks, startup ordering
- External API calls for embeddings (cost per write)
- Maintenance burden far exceeded the benefit for a single-user tool

**Why JSON works here:**
- Human-readable — inspect or edit with any text editor
- Version controllable — meaningful git diffs
- No dependencies — no services to manage
- LLM-native — a model reads it (and the text rendered from it) fluently, no transformation needed
- Portable — copy the file to backup or share

**Trade-off accepted:** no database transactions. The graph store and session registry use locks, saves use temp file + fsync + rename, and optimistic view guards refuse stale or partial node writes. Failed saves remain dirty for retry; this does not make unsaved work crash-proof.

## Why Compress on Entry, Not Retrieval

The previous iteration had sophisticated retrieval: inverted indexes, TF-IDF scoring, Steiner tree path-finding for "surprising connections." It didn't work well enough.

**The insight:** Even clever retrieval algorithms can't fix poor storage. If you store verbose, uncompressed knowledge, no search algorithm reliably surfaces what matters.

**Current approach:**
- The LLM compresses knowledge at capture time — it's best at distillation during creation, not during search
- Store only what truly matters (curated by AI)
- Preload a compact core into context every session — the SessionStart hook injects top-scored nodes under the harness ceiling, in the unit each client counts (9,500 UTF-16 units in Claude Code, 9,000 bytes in Codex, 10,000 bytes in Antigravity). The loud `kg_read` renders the full graph within its own 40,000-char budget, collapsing preloaded gists to id-only anchors so nothing is rendered twice — two delivery channels, one render==charge doctrine
- Direct reads for the bounded graph; shared lexical RRF search and a touches index for deeper and file-triggered recall

**Why this scales:** Auto-compaction keeps the active graph under the character budget, and a reverse refill pass keeps it from sitting needlessly far *below* it. Archived nodes stay on disk with memory traces — edges to active nodes — pointing to them. When needed, `kg_read(session_id, id)` retrieves their full content and promotes them back to active.

## Why Stateless HTTP, Not SSE/WebSocket for MCP

MCP supports Streamable HTTP with stateful sessions and server-sent events. The server was tested with stateful mode. It failed.

**What happened:**
```
Stateful mode:
  Client → POST / (initialize)
  Server → Response with mcp-session-id: abc123
  Client → POST / (next request)
  ❌ No mcp-session-id header sent
  Server → ERROR
```

Claude Code's MCP client simply doesn't preserve session IDs between requests. This isn't a bug in the plugin — it's how the client works as of late 2025.

**Current approach:**
- Stateless HTTP: each MCP request is independent
- Session tracking done at application level — the first `kg_read(cwd)` call registers a session and returns a `session_id` that Claude passes back in subsequent tool arguments (the old standalone `kg_register_session` tool was absorbed into `kg_read` in 0.9.0)
- WebSocket exists separately for the visual editor (browser clients handle it natively)

**Two transports coexist:**
- MCP tools: other sessions' writes pushed on hook and tool replies; full diff via `kg_sync()`
- Visual editor: live user-graph updates via WebSocket; project changes still need Refresh
- Same underlying store, different transport needs

## Why Two Levels (User vs Project)

Not all knowledge has the same scope or lifetime.

**User level** — "I tend to over-engineer error handling" or "pytest fixtures > manual setup." These apply across all projects and are personal to the developer.

**Project level** — "Auth module requires session handler init first" or "Rate limiting uses Redis sliding window." These are codebase-specific and potentially shareable with a team.

Separating them means:
- Project graph can be git-committed and shared (if desired)
- User graph has a separate storage scope; its text still reaches the model when the agent reads it
- Switching projects doesn't lose personal learnings
- Independent archival within the same fixed character budget for each level

## Why Edges Can Reference Non-Existent Nodes

You can create an edge like `src/auth.py --requires--> src/session.py` without creating nodes for those files. This is deliberate.

**Rationale:** Most file references don't need a node. A node is for capturing an insight or concept. The edge itself encodes the relationship. Creating a node for every file would bloat the graph with low-value entries.

A file/artifact endpoint is treated as **always present** — you can open the file directly — so an edge from an active node to a file is always a live "string" and is always shown. (In practice, file references usually live in a node's `touches` list rather than as standalone edges, and `touches` travel with the node, surfaced only when you read it.)

Edges from active nodes to archived nodes become memory traces — visible hints that related knowledge exists, ready to pull via `kg_read(session_id, id)`. An edge between two *archived* nodes is hidden (you hold neither end); it reappears the moment either end is promoted. This is a feature, not a bug.

## Why Percentile Scoring for Compaction

Nodes are scored using `0.25 × recency_pct + 0.40 × connectedness_pct + 0.35 × usefulness_pct`, with tie-aware percentile ranks.

**Why percentiles instead of raw values:**
- Raw values have different scales (timestamps vs. edge counts)
- Percentile ranking normalizes everything to 0.0–1.0
- Equal raw values share a percentile; contributions are comparable across all three factors

**Why weighted sum, not product:**
- Product would zero out a well-connected node with stale recency — unfair to durable foundational concepts
- Weighted sum lets high connectedness compensate for low recency

**Why connectedness gets 40% of the score:**
- It's the most objective structural signal — how many active nodes depend on or reference this one
- In-degree (others point here) weighted higher (×0.66) than out-degree (this points elsewhere, ×0.33): incoming edges indicate the node is a dependency; outgoing edges indicate it's a consumer
- An edge to an active neighbour counts at full weight; an edge to an archived neighbour counts at 0.2 — reduced, but not zero, so a cluster that archived together isn't scored as fully disconnected and can be refilled. Edges to orphaned nodes count for nothing.

Connectedness is the larger of the weighted edge value and a hub floor:
`0.5 × log1p(total incoming + outgoing neighbours)`. Hubs keep structural
credit while their neighbourhood is archived. Orphan selection now uses
the full archival score too, including endorsements.

**Usefulness gets 35%:** explicit `kg_useful` endorsements decay with a
90-day half-life. Reads affect recency but do not count as endorsements.

**Why richness was dropped:**
- Content length is a proxy for effort, not value — a crisp 80-char gist is better than a verbose one
- It rewarded verbosity and was easy to game

**Why recency tracks reads, not just writes:**
- `_last_read_ts` is stamped on every `kg_read(id=...)` call
- A node that's frequently consulted but rarely rewritten stays fresh in the scorer

## Why a Fresh Tier Instead of a Grace Period

New nodes need protection from the "capture then immediately archive" problem, where compaction runs right after a batch of new nodes. Until 0.13.0 that protection was five days from creation. Days fit no real pace: in a project touched twice a month the grace protected nothing, and in a busy week it held half the active slots (12 of 24 on one graph). Now the newest nodes stay active while their render cost fits in 30% of the level's budget, so the window follows each project's own pace. Once newer work pushes a node out of the tier, it competes on its merits.

## Why Resurrection After Archiving

When compaction archives a node, it may displace a node that was well-connected at archive time. If that archived node has since accumulated more edges than a newly-archived candidate, it deserves to come back.

After each archiving pass, a resurrection pass re-scores archived and active nodes in a unified pool. Any pre-existing archived node that outscores a just-archived node by ≥0.05 is swapped back to active. The margin prevents thrashing on near-equal scores.

## Why Refill (Reverse Compaction)

Archiving only ever moved knowledge *down*; the only way back up used to be an explicit `kg_read(cwd, id)`. In practice graphs settled far below budget with their most valuable knowledge stranded archived — headroom existed, but nothing used it.

Refill is the symmetric pass: whenever the active graph sits below the fill ceiling (0.8 × limit), the highest-scored archived nodes are promoted back until the ceiling is reached. Three details matter:

- **Single threshold.** Refill triggers below the same 0.8 ceiling it fills to. (An earlier design used a separate 0.6 trigger "for hysteresis" — that created a dead band where graphs at 0.6–0.8 of budget never refilled at all. The real no-thrash guarantee is the gap between the 0.8 ceiling and the 1.0 archive threshold, plus skipping refill on any tick that just archived.)
- **Iterative re-scoring.** Promoting a node makes its edges live, which raises its archived neighbours' connectedness — so candidates are re-scored after every promotion. A dense cluster that archived together leads itself back: hub first, satellites re-rank to the top, satellites next.
- **Skip, don't stop.** A top-scored candidate too large for the remaining headroom is set aside and smaller candidates behind it still promote — one oversized node can't block the whole pass.

## Keep standing instructions and memory distinct

Built-in auto-memory can duplicate or contradict the knowledge graph. The
recommended setup disables Claude Code auto-memory and leaves Codex's
`memories` feature off.

Standing instructions still have a role. Keep repository conventions and
commands in versioned `CLAUDE.md` or `AGENTS.md` guidance; keep accumulated
insights and personal memory in KG. The
[recommended setup](https://github.com/mironmax/kg-memory/tree/main/recommended-setup)
loads one v3 working style through the harness's supported instruction
channel. Remove duplicate copies of that same style when migrating.

## Why No Embeddings

The first iteration used Gemini embeddings (3072-dimensional vectors) for semantic retrieval. Abandoned because:

1. **Cost per write** — External API call for every memory operation
2. **Latency** — Network round-trip for embedding generation
3. **Marginal value** — Semantic similarity doesn't reliably surface "important" knowledge. A node about Docker networking and a node about container orchestration are semantically similar, but that doesn't mean both are relevant to the current task.
4. **The active graph is bounded** — The model reads its compressed overview directly. Lexical search and file matching reach content below that surface, without embedding calls.

Embeddings remain a possible future experiment. The current implementation uses direct loading plus lexical retrieval; it has not established a general advantage over semantic search.

The 2026-07 search-quality work reaffirmed this from live data: when search misses a fact the graph provably holds, the root cause is usually **storage shape, not retrieval power**. Chronicle-style capture had re-described entities in prose across dozens of dated event nodes ("oxygen" appeared in 48 node texts while its hub held 4 edges), flattening the term's IDF until no lexical statistic — and no embedding — could tell the owning node from the saga. The fix went to the root instead: a *name-things-once* capture rule, a hub-mention nudge on write, and a **smeared** debt factor that has the maintenance pass consolidate one entity at a time (facts into the hub, satellites reduced to their delta plus an edge). Better storage keeps making cheap retrieval sufficient.

## Why One Server for Every Harness

Claude Code and Codex CLI run the same plugin against the same local server, and the server makes every decision: what to preload, what a prompt or a file should recall, what maintenance is due. A harness only carries events in and context out. That is why the hook scripts, the skills and the manifest are shared unchanged, and why everything that genuinely differs fits in one module (`mcp_http/harness.py`): how to tell which harness sent an event, how much context its hooks may carry, and how it reads files. A memory that lives in the server rather than in one harness's config is also what lets two harnesses share it: a lesson captured in Codex is recalled in Claude Code.

The survey that set this line, with Cursor and Antigravity as well, is in the repository under `docs/harnesses/`. Its deciding question was whether Codex can add context on every prompt; it can, and a real Codex session confirmed the rest.

## Why Maintenance Fires on a Prompt, and Who Pays

A graph wears: gists grow, nodes lose their edges, file pointers go stale, episodes pile up without their lesson written down. A timer on a laptop reaches each graph about once every three weeks, because the moment it needs (machine awake, quota readable, usage low) rarely arrives. A prompt arriving is the one signal that means the machine is awake and this graph is in use, so that is when the server considers one small chore.

Chores spend quota, so they are off until switched on, and a run is gated on the quota of the harness that runs it, never on the one that sent the prompt: a chore run through Codex is gated on the ChatGPT plan's windows, one run through Claude Code on Claude's. Two rules come from measurement rather than taste: a chore never renames or deletes a node a live session holds (its next read would come back NOT FOUND), and nothing rewrites a node whose gist already changed twice in 30 days, because repeated in-place rewriting is the one maintenance pattern measured to degrade memory (see [[Research]]).

## Why the Concurrent Parts Were Modelled

Many sessions share one process, and a background thread, a chore dispatcher and request handlers all touch the same state. Reading the code finds some races; small Lean models with an exhaustive search over bounded interleavings find the ones reading misses, and print the shortest trace to the bad state. Every trace was then reproduced against the real code before it counted as a finding, and each fix ships with a test that fails on the old code. Ten findings came out of the first pass; the models also caught one candidate fix that was incomplete. The models and reproductions live in `formal/` in the repository.

## What the design trades

The graph preserves decisions, explanations and relationships rather than
whole conversations. That reduces context volume and gives recall useful
anchors, but capture is selective and can miss or distort a fact. Session
history remains a separate recovery source.

A shared local server supports concurrent agents and read-only visual
inspection. It requires a running Python service and client hooks for ambient
recall. Stored JSON is portable, while delivery limits and lifecycle behaviour
remain harness-specific. Antigravity's queued transport is still experimental.

Replay checks can establish that retrieval reproduces logged decisions.
They do not establish how much memory improves task quality: the controlled
with/without benchmark is still pending.
