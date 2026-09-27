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

**Trade-off accepted:** No transactions, no concurrent write safety beyond file locking. Mitigated by in-memory store with write-through persistence (every mutation saves immediately) (temp file + fsync + rename).

## Why Compress on Entry, Not Retrieval

The previous iteration had sophisticated retrieval: inverted indexes, TF-IDF scoring, Steiner tree path-finding for "surprising connections." It didn't work well enough.

**The insight:** Even clever retrieval algorithms can't fix poor storage. If you store verbose, uncompressed knowledge, no search algorithm reliably surfaces what matters.

**Current approach:**
- The LLM compresses knowledge at capture time — it's best at distillation during creation, not during search
- Store only what truly matters (curated by AI)
- Preload a compact core into context every session — the SessionStart hook injects the top-scored nodes under a hard 10,000-char budget (hook context stays inline only to ~10K, measured; tool results tolerate ~50K). The loud `kg_read` renders the full graph within its own 40,000-char budget, collapsing preloaded gists to id-only anchors so nothing is rendered twice — two delivery channels, one render==charge doctrine
- No query language, no retrieval algorithms — just `kg_read()` → full context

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
- MCP tools: explicit sync via `kg_sync()` (polling)
- Visual editor: implicit updates via WebSocket (push)
- Same underlying store, different transport needs

## Why Two Levels (User vs Project)

Not all knowledge has the same scope or lifetime.

**User level** — "I tend to over-engineer error handling" or "pytest fixtures > manual setup." These apply across all projects and are personal to the developer.

**Project level** — "Auth module requires session handler init first" or "Rate limiting uses Redis sliding window." These are codebase-specific and potentially shareable with a team.

Separating them means:
- Project graph can be git-committed and shared (if desired)
- User graph stays private, always
- Switching projects doesn't lose personal learnings
- Different compaction rates — project graphs can be larger if needed

## Why Edges Can Reference Non-Existent Nodes

You can create an edge like `src/auth.py --requires--> src/session.py` without creating nodes for those files. This is deliberate.

**Rationale:** Most file references don't need a node. A node is for capturing an insight or concept. The edge itself encodes the relationship. Creating a node for every file would bloat the graph with low-value entries.

A file/artifact endpoint is treated as **always present** — you can open the file directly — so an edge from an active node to a file is always a live "string" and is always shown. (In practice, file references usually live in a node's `touches` list rather than as standalone edges, and `touches` travel with the node, surfaced only when you read it.)

Edges from active nodes to archived nodes become memory traces — visible hints that related knowledge exists, ready to pull via `kg_read(session_id, id)`. An edge between two *archived* nodes is hidden (you hold neither end); it reappears the moment either end is promoted. This is a feature, not a bug.

## Why Percentile Scoring for Compaction

Nodes are scored for archival using: `0.33 × recency_pct + 0.66 × connectedness_pct`.

**Why percentiles instead of raw values:**
- Raw values have different scales (timestamps vs. edge counts)
- Percentile ranking normalizes everything to 0.0–1.0
- A node that's average on both dimensions gets ~0.5

**Why weighted sum, not product:**
- Product would zero out a well-connected node with stale recency — unfair to durable foundational concepts
- Weighted sum lets high connectedness compensate for low recency

**Why connectedness is weighted 0.66:**
- It's the most objective structural signal — how many active nodes depend on or reference this one
- In-degree (others point here) weighted higher (×0.66) than out-degree (this points elsewhere, ×0.33): incoming edges indicate the node is a dependency; outgoing edges indicate it's a consumer
- An edge to an active neighbour counts at full weight; an edge to an archived neighbour counts at 0.2 — reduced, but not zero, so a cluster that archived together isn't scored as fully disconnected and can be refilled. Edges to orphaned nodes count for nothing.

**Why richness was dropped:**
- Content length is a proxy for effort, not value — a crisp 80-char gist is better than a verbose one
- It rewarded verbosity and was easy to game

**Why recency tracks reads, not just writes:**
- `_last_read_ts` is stamped on every `kg_read(id=...)` call
- A node that's frequently consulted but rarely rewritten stays fresh in the scorer

## Why a Grace Period Before Archival

Newly created nodes are protected from archival for a configurable period (see `KG_GRACE_PERIOD_DAYS`). This prevents the "capture then immediately archive" problem where compaction runs right after a batch of new nodes.

The grace period is based on `_created_ts` only — subsequent updates and reads do not reset it. The grace period gives knowledge time to accumulate connections (edges) that will protect it longer-term. Once the grace period expires, the node competes on its merits permanently.

## Why Resurrection After Archiving

When compaction archives a node, it may displace a node that was well-connected at archive time. If that archived node has since accumulated more edges than a newly-archived candidate, it deserves to come back.

After each archiving pass, a resurrection pass re-scores archived and active nodes in a unified pool. Any pre-existing archived node that outscores a just-archived node by ≥0.05 is swapped back to active. The margin prevents thrashing on near-equal scores.

## Why Refill (Reverse Compaction)

Archiving only ever moved knowledge *down*; the only way back up used to be an explicit `kg_read(cwd, id)`. In practice graphs settled far below budget with their most valuable knowledge stranded archived — headroom existed, but nothing used it.

Refill is the symmetric pass: whenever the active graph sits below the fill ceiling (0.8 × limit), the highest-scored archived nodes are promoted back until the ceiling is reached. Three details matter:

- **Single threshold.** Refill triggers below the same 0.8 ceiling it fills to. (An earlier design used a separate 0.6 trigger "for hysteresis" — that created a dead band where graphs at 0.6–0.8 of budget never refilled at all. The real no-thrash guarantee is the gap between the 0.8 ceiling and the 1.0 archive threshold, plus skipping refill on any tick that just archived.)
- **Iterative re-scoring.** Promoting a node makes its edges live, which raises its archived neighbours' connectedness — so candidates are re-scored after every promotion. A dense cluster that archived together leads itself back: hub first, satellites re-rank to the top, satellites next.
- **Skip, don't stop.** A top-scored candidate too large for the remaining headroom is set aside and smaller candidates behind it still promote — one oversized node can't block the whole pass.

## Why Disable Built-in Auto-Memory and Avoid Project CLAUDE.md Files

Claude Code has two built-in memory mechanisms that interact poorly with the knowledge graph:

**Built-in auto-memory** (`~/.claude/projects/*/memory/`) — runs in parallel, captures its own entries. The result is two competing memory systems with no coordination. Nodes appear in both, instructions can contradict, and every session loads context from both sources. Disabling auto-memory makes the knowledge graph the single, intentional source of truth.

**Project-level CLAUDE.md files** — Claude Code loads all CLAUDE.md files it finds (global + per-project). Each one adds to the instruction set. When multiple files exist, instructions tend to contradict or duplicate. The knowledge graph is designed to carry project-specific knowledge (architecture decisions, patterns, non-obvious constraints) precisely so project-level config files aren't needed. One global `~/.claude/CLAUDE.md` containing the KG template is the recommended setup.

The design goal: one memory system, one instruction source. Everything else is noise.

## Why No Embeddings

The first iteration used Gemini embeddings (3072-dimensional vectors) for semantic retrieval. Abandoned because:

1. **Cost per write** — External API call for every memory operation
2. **Latency** — Network round-trip for embedding generation
3. **Marginal value** — Semantic similarity doesn't reliably surface "important" knowledge. A node about Docker networking and a node about container orchestration are semantically similar, but that doesn't mean both are relevant to the current task.
4. **The active graph is small** — Within its fixed character budget, the model scans the entire thing in milliseconds. No retrieval algorithm needed — and the format compounds with model capability: sharper models extract more from the same compressed gists and edges.

For larger graphs (10k+ tokens), embeddings might become valuable again. But at current scale, direct loading beats semantic search.

The 2026-07 search-quality work reaffirmed this from live data: when search misses a fact the graph provably holds, the root cause is usually **storage shape, not retrieval power**. Chronicle-style capture had re-described entities in prose across dozens of dated event nodes ("oxygen" appeared in 48 node texts while its hub held 4 edges), flattening the term's IDF until no lexical statistic — and no embedding — could tell the owning node from the saga. The fix went to the root instead: a *name-things-once* capture rule, a hub-mention nudge on write, and a **smeared** debt factor that has the maintenance pass consolidate one entity at a time (facts into the hub, satellites reduced to their delta plus an edge). Better storage keeps making cheap retrieval sufficient.

## Why One Server for Every Harness

Claude Code and Codex CLI run the same plugin against the same local server, and the server makes every decision: what to preload, what a prompt or a file should recall, what maintenance is due. A harness only carries events in and context out. That is why the hook scripts, the skills and the manifest are shared unchanged, and why everything that genuinely differs fits in one module (`mcp_http/harness.py`): how to tell which harness sent an event, how much context its hooks may carry, and how it reads files. A memory that lives in the server rather than in one harness's config is also what lets two harnesses share it: a lesson captured in Codex is recalled in Claude Code.

The survey that set this line, with Cursor and Antigravity as well, is in the repository under `docs/harnesses/`. Its deciding question was whether Codex can add context on every prompt; it can, and a real Codex session confirmed the rest.

## Why Maintenance Fires on a Prompt, and Who Pays

A graph wears: gists grow, nodes lose their edges, file pointers go stale, episodes pile up without their lesson written down. A timer on a laptop reaches each graph about once every three weeks, because the moment it needs (machine awake, quota readable, usage low) rarely arrives. A prompt arriving is the one signal that means the machine is awake and this graph is in use, so that is when the server considers one small chore.

Chores spend quota, so they are off until switched on, and a run is gated on the quota of the harness that runs it, never on the one that sent the prompt: a chore run through Codex is gated on the ChatGPT plan's windows, one run through Claude Code on Claude's. Two rules come from measurement rather than taste: a chore never renames or deletes a node a live session holds (its next read would come back NOT FOUND), and nothing rewrites a node whose gist already changed twice in 30 days, because repeated in-place rewriting is the one maintenance pattern measured to degrade memory (see [[Research]]).

## Why the Concurrent Parts Were Modelled

Many sessions share one process, and a background thread, a chore dispatcher and request handlers all touch the same state. Reading the code finds some races; small Lean models with an exhaustive search over bounded interleavings find the ones reading misses, and print the shortest trace to the bad state. Every trace was then reproduced against the real code before it counted as a finding, and each fix ships with a test that fails on the old code. Ten findings came out of the first pass; the models also caught one candidate fix that was incomplete. The models and reproductions live in `formal/` in the repository.

## Comparison with Other Memory Systems

Three persistent memory systems exist for Claude Code. Understanding how they differ clarifies where KG Memory sits and what trade-offs it makes.

### Storage model

| Aspect | KG Memory | Claude Code Auto-Memory | MemPalace |
|---|---|---|---|
| Structure | Graph — nodes + typed edges | Flat markdown files + MEMORY.md index | Spatial hierarchy — wings/rooms/halls |
| Granularity | Compressed zettelkasten-style insights (gist + notes + touches) | Short markdown files with frontmatter | Verbatim transcripts, never summarized |
| Backend | MCP server, in-memory + write-through JSON | Plain filesystem | ChromaDB (vector) + SQLite (graph triples) |
| Relationships | First-class — explicit labeled edges between nodes | None — flat list | Implicit via spatial co-location; cross-wing tunnels |

### What gets stored

| | KG Memory | Auto-Memory | MemPalace |
|---|---|---|---|
| Architecture / code patterns | Yes — core use case | Explicitly excluded | Yes |
| User preferences / profile | Yes (user-level nodes) | Yes | Yes |
| Decisions + rationale | Yes (nodes + edges) | Yes | Yes |
| Debugging insights | Yes | Excluded ("fix is in the code") | Yes |
| Verbatim conversations | No — compressed to insights | No — short summaries | Yes — raw transcripts |
| File paths, git history | Yes (touches on nodes) | Explicitly excluded | Yes |
| Cross-project wisdom | Yes (user level) | Partially (user + feedback types) | Yes (tunnels across wings) |

### Retrieval

| | KG Memory | Auto-Memory | MemPalace |
|---|---|---|---|
| Primary method | Preload at session start; recall per prompt and per file touched; `kg_read` for the full graph, `kg_search` for full-text | MEMORY.md index loaded into context every conversation | Semantic search with structural filtering (wing/room/hall) |
| Filtering | By level (user/project), node ID, full-text | By memory type | Hierarchical: wing → room → hall narrows search space |
| Context cost | Graph overview loaded; full nodes read on demand | Entire MEMORY.md always in context (capped at 200 lines) | Relevant verbatim chunks loaded from ChromaDB |
| Recall benchmark | Not benchmarked; a replay harness scores recall decisions against logged endorsements | Not benchmarked | 96.6% on LongMemEval |

### Multi-session and maintenance

| | KG Memory | Auto-Memory | MemPalace |
|---|---|---|---|
| Multi-session sync | Yes — shared server, `kg_sync()` for coordination | No | No |
| Subagent support | Yes — shared server, sync after writes | No | No |
| Compaction | Automatic — scores by recency, connectedness and usefulness (+ resurrection and refill) | Manual — user/agent must update or delete | None — grows unbounded |
| Maintenance | Debt signal on every read; optional background chores | Manual | None |
| Harnesses | Claude Code and Codex CLI, one shared memory | Claude Code | Any MCP client |
| Staleness handling | Recency factor in scoring; archived nodes preserved | Instructions say "verify before acting on memory" | No explicit mechanism |
| Self-evolution | Explicitly designed — plugin captures improvements to its own approach | No | No |

### Philosophy

**KG Memory** — Compressed meaning + relationships. Value is in connections between concepts: "nodes gain meaning through edges." Zettelkasten for AI. Trade-off: high signal density but lossy — requires good judgment on what to compress and what's worth an edge.

**Auto-Memory** — Lightweight persistence. Simple key-value notes, minimal overhead. Deliberately narrow scope (excludes code patterns, architecture, debugging). Trade-off: low maintenance but shallow — no relationships, no architecture knowledge.

**MemPalace** — Verbatim fidelity + spatial organization. Never summarize; structure compensates for volume. Ancient memory palace metaphor applied to AI. Trade-off: high recall accuracy but high storage cost; raw text scales poorly without the supporting infrastructure.

**The key split:** MemPalace bets that raw data + good search = recall. KG Memory bets that compressed insights + explicit connections = understanding. Auto-Memory bets that simplicity + minimal scope = good enough for most cases.
