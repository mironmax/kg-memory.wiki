# Knowledge Graph Plugin for Claude Code

Gives Claude a persistent memory that survives across sessions — not flat notes, but a graph of distilled insights connected by typed relationships.

## Quick Install

```bash
/plugin marketplace add mironmax/claudecode-plugins
/plugin install knowledge-graph@maxim-plugins
```

Restart Claude Code. The plugin's bundled hooks auto-load on session start: memory is preloaded into context before the first message, each prompt surfaces matching memory automatically, and repeated re-reading of uncaptured knowledge earns a capture nudge.

**Also do this:**
- Disable built-in auto-memory — ⚙ Settings → Memory → toggle **Auto-memory off**. Without this, two memory systems run in parallel and write conflicting entries.
- Enable plugin auto-updates — `/plugin` → **Marketplaces** → `maxim-plugins` → **Enable auto-update**. Third-party marketplaces are off by default. See [[Installation#enable-auto-updates-recommended]].
- Install the quota-aware status line — it persists your rolling 5h/7d subscription usage to `~/.claude/last-limits.json`, the only channel through which Claude can read its own remaining budget and pace a long session against it. See [[Installation#session-limits-and-the-status-line-recommended]].

**Optional:** for `kg-memory` / `kg-visual` shell commands (manage the server from your terminal), see [[Installation]].

See [[Installation]] for full setup, [[Skills Reference]] for usage, or browse the full wiki.

---

## Is This For Me?

- You use Claude Code regularly across sessions
- You find yourself re-explaining the same context, patterns, or decisions
- You want Claude to remember your preferences and project quirks over time

A local Python server holds the memory — the plugin starts and manages it automatically; you just need Python 3.10+ installed.

The value depends on how well Claude captures useful knowledge vs. noise — this improves as the graph matures.

---

## How It Works (brief)

A local MCP server (Python/FastAPI, port 8765) stores a knowledge graph as JSON files at `~/.knowledge-graph/`. Two storage levels: **user** (cross-project wisdom) and **project** (codebase-specific). Claude reads and writes nodes and edges representing insights, patterns, and relationships.

**Memory arrives preloaded** (0.9.17+, compact core since 0.9.19): a session-start hook injects the top-scored nodes of both graphs into Claude's context before the first message — related nodes clustered together, hubs first, zero tool calls, under a 10K-char budget that keeps hook context inline. A user-visible one-liner confirms the load. The full graph is one `kg_read(session_id)` away, and it never repeats what the preload already showed.

**Memory works ambiently** (0.9.24–25): each prompt is matched against the graph server-side, and relevant unseen gists ride in with the prompt — recall at the moment of relevance, no tool calls. In the other direction, the server counts what Claude reads and fetches; when the same uncovered file or URL is re-derived across sessions, a one-time nudge suggests capturing the bottom line. And every read carries a per-graph `DEBT:` line, so the memory itself says when it needs tending — `/kg-maintain` runs the bounded pass that pays it down.

**Key mechanics:** In-memory graph with write-through persistence (every mutation saved immediately to disk). Self-balancing memory within a fixed character budget (17,500 per level): active nodes are archived when the graph exceeds it, and **refilled** — the highest-scored archived nodes promoted back automatically — whenever budget frees up; long-unused archived nodes are orphaned when they exceed 30% of the budget. Orphaned nodes vanish from the graph view but remain searchable and can be chain-recalled. Archival scoring blends recency, connectedness, and **usefulness** — explicit `kg_useful` endorsements the agent gives at session wrap-up to the nodes that actually helped. Malformed nodes are healed automatically on load. Multi-session aware — parallel Claude Code instances share the same server.

**Stack:** Python, FastAPI, MCP over stateless HTTP, JSON file storage. No databases, no cloud, fully local.

---

## How It Compares

Three memory approaches exist for Claude Code — each with a different philosophy:

| | KG Memory (this plugin) | Claude Code Auto-Memory | MemPalace |
|---|---|---|---|
| **Structure** | Graph — nodes + typed edges | Flat markdown files + index | Spatial hierarchy (wings/rooms) |
| **Storage** | Compressed insights (gist + notes) | Short markdown summaries | Verbatim transcripts, never summarized |
| **Relationships** | First-class — explicit labeled edges | None | Implicit via spatial co-location |
| **Architecture/code patterns** | Yes — core use case | Explicitly excluded | Yes |
| **Auto-compaction** | Yes — scores by recency/connectedness (+ resurrection pass) | No — manual curation | No — grows unbounded |
| **Multi-session sync** | Yes — shared server + `kg_sync()` | No | No |
| **Infrastructure** | Local Python server | Just files on disk | ChromaDB + SQLite |

- **Auto-Memory** bets on simplicity — flat files, low overhead. Good for preferences. No structural awareness of how knowledge relates.
- **MemPalace** bets on fidelity — store everything verbatim, organize spatially, let vector search find it. High recall accuracy, high storage cost.
- **KG Memory** bets on compression + connections — distill insights aggressively, compensate with explicit relationships. The only system where "component A depends on service B because of decision C" is a native representation, not text sitting in a file.

See [[Design Decisions]] for the full comparison.

---

## Wiki Pages

| Page | What's In It |
|------|-------------|
| [[Installation]] | Full setup steps, permissions, troubleshooting |
| [[How It Works]] | Architecture, data flow, compaction, two-level model |
| [[Server Management]] | Start/stop/status, logs, systemd, troubleshooting |
| [[Knowledge Graph API]] | All MCP tools with inputs, outputs, examples |
| [[Skills Reference]] | Scout, extract, memory skills — when and how to use |
| [[Visual Editor]] | Setup, features, limitations |
| [[Data and Backup]] | File locations, crash protection, recovery, git auto-commit setup |
| [[Configuration]] | Environment variables, defaults, what's tunable |
| [[Design Decisions]] | Why JSON, why stateless HTTP, why compress-on-entry |

---

