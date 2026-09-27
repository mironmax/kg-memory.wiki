# Knowledge Graph memory for Claude Code and Codex

Gives a coding agent a persistent memory that survives across sessions — not flat notes, but a graph of distilled insights connected by typed relationships. Claude Code and Codex CLI run the same plugin against one local server, so what one learns the other recalls.

## Quick Install

**Claude Code**

```bash
/plugin marketplace add mironmax/claudecode-plugins
/plugin install knowledge-graph@maxim-plugins
```

Restart Claude Code.

**Codex CLI**

```bash
codex plugin marketplace add mironmax/claudecode-plugins
codex plugin add knowledge-graph@maxim-plugins
```

Then run `/hooks` in Codex, trust the knowledge-graph hooks, and start a new session. Codex keeps a plugin's hooks off until you approve them.

The bundled hooks do the rest: memory is preloaded before the first message, each prompt and each file the agent touches brings back the memory that fits, and knowledge re-derived again and again earns a capture nudge.

**Also do this:**
- Turn off the harness's own memory, or two systems write conflicting entries. Claude Code: ⚙ Settings → Memory → **Auto-memory off**. Codex: its `memories` feature is off by default; leave it off.
- Enable plugin auto-updates in Claude Code: `/plugin` → **Marketplaces** → `maxim-plugins` → **Enable auto-update** (off by default for third-party marketplaces). See [[Installation#enable-auto-updates-recommended]].
- Install the quota-aware status line (Claude Code): it persists your rolling 5h/7d usage to `~/.claude/last-limits.json`, the only channel through which the agent can read its own remaining budget. See [[Installation#session-limits-and-the-status-line-recommended]].

See [[Installation]] for full setup, [[Skills Reference]] for usage, or browse the full wiki.

---

## Is This For Me?

- You use Claude Code or Codex regularly across sessions
- You find yourself re-explaining the same context, patterns, or decisions
- You want the agent to remember your preferences and project quirks over time
- You use both harnesses and want them to share what they learn

A local Python server holds the memory. The plugin starts and manages it; you need Python 3.10+ installed.

The value depends on how well the agent captures useful knowledge rather than noise. It improves as the graph matures, and the graph tends itself.

---

## How It Works (brief)

A local MCP server (Python/FastAPI, port 8765) stores the knowledge graph as JSON files under `~/.knowledge-graph/`. Two levels hold the memory: **user** (cross-project wisdom) and **project** (codebase-specific). A third, **maintain**, is the maintenance agent's own craft memory. The agent reads and writes nodes and edges representing insights, patterns, and relationships.

**Memory arrives at three moments, none of them asked for.**
- *Session start:* a hook injects the top-scored nodes of both graphs before the first message: hubs first, related nodes clustered, within a character budget that keeps hook context inline (10K in Claude Code, 8K in Codex). The full graph is one `kg_read` away and never repeats what the preload showed.
- *Each prompt:* the prompt is matched against the graph server-side, and relevant unseen gists ride in with it.
- *Each file:* when the agent reads or edits a file, the nodes that name it arrive with the tool result.

In the other direction, the server counts what the agent reads and fetches; when the same uncovered file or URL is re-derived across sessions, a one-time nudge suggests writing the bottom line down.

**The memory tends itself.** Every read carries a per-graph `DEBT:` line: oversized gists, unconnected nodes, long or dated ids, touches that no longer resolve, episodes waiting to be lifted into a principle, and time since the last pass. If you switch chores on, the server pays that debt down while you work: small detached maintenance runs through Claude Code or Codex, each gated on its own subscription's limits.

**Key mechanics:** an in-memory graph with write-through persistence (every mutation saved to disk at once, atomically). A fixed character budget per level (17,500): active nodes are archived when the graph exceeds it and **refilled** when room frees up. Archival scoring blends recency, connectedness and **usefulness**: explicit `kg_useful` endorsements for the nodes that actually helped. Archived nodes stay searchable and are promoted back when read. Many sessions, from either harness, share one server.

**Stack:** Python, FastAPI, MCP over stateless HTTP, JSON file storage. No databases, no cloud, fully local.

---

## How It Compares

| | KG Memory (this plugin) | Claude Code Auto-Memory | MemPalace |
|---|---|---|---|
| **Structure** | Graph — nodes + typed edges | Flat markdown files + index | Spatial hierarchy (wings/rooms) |
| **Storage** | Compressed insights (gist + notes) | Short markdown summaries | Verbatim transcripts, never summarized |
| **Relationships** | First-class — explicit labeled edges | None | Implicit via spatial co-location |
| **Architecture/code patterns** | Yes — core use case | Explicitly excluded | Yes |
| **Recall timing** | Session start, each prompt, each file touched | Session start | On query |
| **Self-maintenance** | Yes — debt signal, background chores | No — manual curation | No — grows unbounded |
| **Harnesses** | Claude Code and Codex, one shared memory | Claude Code | Any MCP client |
| **Infrastructure** | Local Python server | Just files on disk | ChromaDB + SQLite |

- **Auto-Memory** bets on simplicity — flat files, low overhead. Good for preferences. No structural awareness of how knowledge relates.
- **MemPalace** bets on fidelity — store everything verbatim, organize spatially, let vector search find it. High recall accuracy, high storage cost.
- **KG Memory** bets on compression + connections — distill insights aggressively, compensate with explicit relationships. The only system where "component A depends on service B because of decision C" is a native representation, not text sitting in a file.

See [[Design Decisions]] for the full comparison.

---

## Wiki Pages

| Page | What's In It |
|------|-------------|
| [[Installation]] | Setup for Claude Code and Codex, permissions, troubleshooting |
| [[How It Works]] | Architecture, data flow, recall, compaction, maintenance, harnesses |
| [[Server Management]] | Start/stop/status, logs, systemd, troubleshooting |
| [[Knowledge Graph API]] | All MCP tools with inputs, outputs, examples |
| [[Skills Reference]] | Core, maintain, scout, extract, ops — when and how to use |
| [[Visual Editor]] | Setup, features, limitations |
| [[Data and Backup]] | File locations, crash protection, recovery, git auto-commit setup |
| [[Configuration]] | Environment variables, chores, what's tunable |
| [[Design Decisions]] | Why JSON, why stateless HTTP, why compress-on-entry |
| [[Research]] | What the 2026 agent-memory literature says, read against this system |
| [[Direction]] | Where the project stands and where it is going |

---
