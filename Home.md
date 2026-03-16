# Knowledge Graph Plugin for Claude Code

A persistent knowledge graph for Claude Code that lets the AI remember things between sessions.

## What It Does

Runs a local MCP server (Python/FastAPI on port 8765) that stores a knowledge graph as JSON files in centralized storage at `~/.knowledge-graph/`. Claude Code connects to it and can read/write nodes and edges representing insights, patterns, and relationships discovered during work. Two storage levels: **user** (cross-project wisdom) and **project** (codebase-specific knowledge).

**Key mechanics:** In-memory graph with write-through persistence (every mutation saves immediately to disk). Auto-compaction archives low-value nodes when the graph exceeds ~10000 tokens. Archived nodes leave "memory traces" (edges remain visible) and can be recalled. Multi-session aware — parallel Claude Code instances share the same server.

**Includes:** A D3.js visual editor for browsing/editing the graph, "scout" and "extract" skills for mining chat history and mapping codebases, and a `CLAUDE.md` template that instructs Claude to auto-load the graph each session.

**Stack:** Python, FastAPI, MCP protocol over stateless HTTP, JSON file storage. No databases, no cloud, fully local.

## Is This For Me?

- You use Claude Code regularly across sessions
- You find yourself re-explaining context, patterns, or decisions
- You want Claude to learn your preferences and project quirks over time
- You're comfortable running a local Python server

The value depends on how well the LLM captures useful knowledge vs. noise — that's prompt-driven and improves as the graph matures.

## Wiki Pages

| Page | What's In It |
|------|-------------|
| [[Installation]] | Step-by-step setup, permissions, common gotchas |
| [[How It Works]] | Architecture, data flow, compaction, two-level model |
| [[Server Management]] | Start/stop/status, logs, systemd, troubleshooting |
| [[Knowledge Graph API]] | All MCP tools with inputs, outputs, examples |
| [[Skills Reference]] | Scout, extract, memory skills — when and how to use |
| [[Visual Editor]] | Setup, features, limitations |
| [[Data and Backup]] | File locations, backup tiers, recovery, git sharing |
| [[Configuration]] | Environment variables, defaults, what's tunable |
| [[Design Decisions]] | Why JSON, why stateless HTTP, why compress-on-entry |

## Version

Current: **0.7.0**
