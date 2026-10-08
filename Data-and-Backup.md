# Data and Backup

## File Locations

Graph and session data is stored in `~/.knowledge-graph/`, or `KG_STORAGE_ROOT`
when configured. Files are JSON plus append-only JSONL logs:

| Data | Path | Scope |
|------|------|-------|
| User graph | `~/.knowledge-graph/user.json` | Global, all projects |
| Project graphs | `~/.knowledge-graph/projects/<slug>/graph.json` | Per-project |
| Sessions | `~/.knowledge-graph/sessions.json` | Active session tracking |
| Maintenance memory | `~/.knowledge-graph/maintain.json` | Maintenance agent's isolated craft memory |
| Chore configuration/state | `~/.knowledge-graph/chores.json`, `chore_state.json` | Opt-in switch, runner settings and dispatch spacing |
| Decision logs | `~/.knowledge-graph/recall.jsonl`, `useful.jsonl`, `chores.jsonl` | Recall, endorsements and maintenance audit history |
| Tool-event counters | `~/.knowledge-graph/projects/<slug>/tool_events.json` | Per-project; feeds capture nudges + DEBT activity. Rebuilds from zero if lost |
| Server logs | `~/.local/state/knowledge-graph/mcp_server.log` | Ephemeral |
| Server PID | `~/.local/state/knowledge-graph/server.pid`; a server on another port keeps its state in `port-<N>/` there | Runtime |

The `<slug>` is derived from the project directory name (last path component). For example, `/home/user/DevProj/my-app` → `my-app`.

Slugs do not include a path hash: two project roots with the same final
directory name map to the same disk location. Use distinct project directory
names within one storage root; a full-path namespace in memory does not change
this current storage limitation.

## Graph File Format

Both user and project graphs use the same JSON structure:

```json
{
  "nodes": {
    "node-id": {
      "id": "node-id",
      "gist": "Short description",
      "notes": ["additional context"],
      "touches": ["related/file.py"],
      "_archived": true,
      "_orphaned_ts": 1706000000.0
    }
  },
  "edges": {
    "source->target:relationship": {
      "from": "source",
      "to": "target",
      "rel": "relationship",
      "notes": ["edge context"]
    }
  },
  "_meta": {
    "versions": {
      "node:node-id": {"v": 3, "ts": 1706000000.0, "session": "abc12345"}
    },
    "progress": {
      "scout": {"last_ts": 1706000000, "sessions_reviewed": ["xyz"]}
    }
  }
}
```

- `_archived` and `_orphaned_ts` are optional flags on nodes
- `_meta.versions` tracks change history for sync
- `_meta.progress` stores persistent task state (scout, extract)

## Write-Through Persistence

Content mutations and archived-node promotions trigger immediate atomic saves.
Read timestamps and maintenance changes also use the periodic thread. Failed
saves keep the graph dirty for retry and are logged. A crash can lose work
that has not been successfully saved; atomic replacement protects the prior
disk snapshot.

## Atomic Writes

All saves use atomic writes to prevent corruption:

1. Write to `<file>.tmp`
2. `fsync` to ensure data hits disk
3. `rename` temp to final path (POSIX atomic operation)

If the process crashes mid-write, the temp file is left behind and cleaned up on next save attempt.

## Built-in Crash Protection

Every save keeps one rolling copy of the previous good state beside the graph, named by replacing the extension: `user.prev` for `user.json`, `graph.prev` for a project's `graph.json`. This covers crash/corruption recovery but not accidental deletion or longer-term history.

## Self-Healing on Load

> Introduced in 0.9.12.

A node is meant to be stored as separate fields — a short `gist` headline plus a `notes` list. Rarely, a client serializes the *whole* node (gist + notes + surrounding tool-call markup) into the single `gist` string and leaves `notes` empty. Because every full-graph `kg_read` renders `id + gist`, those oversized gists can be 20–30× their intended size and dominate the size budget — which is why `kg_*` calls sometimes consumed a surprisingly large share of context.

The server repairs this automatically, in two places:

- **On write** — `kg_put_node` sanitizes incoming data before storing, so this corruption can no longer land.
- **On load** — when a graph is first read from disk, any already-malformed nodes are healed and the repaired file is written back.

Healing splits the real headline out and recovers the embedded `notes`/`touches` into their proper fields. It is **idempotent** (clean nodes are skipped, so re-running it is free) and **never overwrites data you supplied** — only fields left empty are backfilled.

**What you'll see the first time you run 0.9.12:** the server log (`~/.local/state/knowledge-graph/mcp_server.log`) prints one line per repaired node, then a summary:

```
WARNING - Healed corrupt node 'some-node-id': gist 2013->482 chars, recovered 4 note(s)
...
INFO    - Healed 30 corrupt node(s) on load
```

This is expected and **one-time per graph** — the next load finds clean data and does nothing. After healing, affected nodes are smaller and their previously-hidden notes reappear in `kg_read(id)` and the visual editor.

> **Before upgrading, take a snapshot.** Self-healing rewrites graph files on load. The usual `.prev` rolling backup still applies, but a point-in-time backup (Git or Borg, below) is cheap insurance against any data-touching change. See [Recovery](#recovery) if you ever need to roll back.

## Recovery

From the rolling `.prev` backup (one save back):

```bash
# Restore previous state (user graph)
cp ~/.knowledge-graph/user.prev ~/.knowledge-graph/user.json

# Restore previous state (project graph)
cp ~/.knowledge-graph/projects/<slug>/graph.prev \
   ~/.knowledge-graph/projects/<slug>/graph.json
```

From git history (if you set up [versioned history](#versioned-history-recommended-git) — any point in time):

```bash
cd ~/.knowledge-graph
git log --oneline user.json          # find the commit you want
git checkout <commit> -- user.json   # restore that version
```

After restoring, make the running server re-read the disk — the server keeps graphs in memory, and a new session does not reload them:

```bash
curl -s 'http://127.0.0.1:8765/api/graph/read?reload=true'                          # user graph
curl -s 'http://127.0.0.1:8765/api/graph/read?reload=true&project_path=<project-root>'  # a project graph
```

The reload lets disk win and logs any unsaved in-memory change it drops. Do not restart the server instead: shutdown writes unsaved memory back to disk, which can overwrite the file you just restored.

### Data Recovery from Session History

If graph files are lost, **kg-scout** can recover insights from Claude Code
transcripts and Codex rollouts. It reads history selectively and creates new
entries; it does not reconstruct the exact previous graph or all its metadata.

```
/kg-scout
```

Scout uses a tension-driven approach — it scans session metadata first and only deep-dives into sessions that show signals of useful knowledge (decisions, corrections, recurring patterns). See [Skills Reference](Skills-Reference) for details.

## Claude Code Session History Retention

Claude Code stores full conversation transcripts as JSONL files in `~/.claude/projects/`. These files are the raw material that `kg-scout` mines for knowledge recovery — and they're also the archive that lets you trace back any decision or insight from past sessions.

By default, Claude Code **deletes session files older than 30 days** at startup, controlled by the `cleanupPeriodDays` setting.

**Why this matters:** If you rely on `kg-scout` to recover or fill gaps in your knowledge graph, a 30-day window limits how far back it can reach. Extending this gives you a longer recovery window and richer history for mining.

**Recommended: set it to 90 days** (or whatever matches your working style):

```json
// ~/.claude/settings.json
{
  "cleanupPeriodDays": 90
}
```

You can also use `/config` in Claude Code's interactive REPL to set this via the Settings UI.

> **Note:** Session files can grow large over time. At 90 days with active use, expect a few hundred MB in `~/.claude/projects/`. The knowledge graph itself stays compact — scout extracts the signal and discards the noise.

## Versioned History (Recommended: Git)

The `.prev` backup holds one previous state. For longer history, initialize
git in the storage root. The server commits changed data every **15 minutes**
by default (`KG_AUTOCOMMIT_INTERVAL=900`; `0` disables) and makes a final
best-effort commit after flushing on graceful shutdown. The helper's stop/
restart backup path is throttled to 10 minutes; `kg commit` forces one.

Setup is one-time:

```bash
cd ~/.knowledge-graph
git init
printf '*.prev\n*.tmp\n' >> .gitignore
git add -A && git commit -m "initial"
```

The server timer works for continuously running services too; no additional
commit cron is required. Uncommitted changes since the last timer tick remain
possible after abrupt termination. Git history in the same directory is not
an off-machine backup.

Why git is the right tool here: the graphs are small, human-readable JSON, so diffs are *meaningful* — `git log -p user.json` answers "what changed in my memory this week," and recovering a single node is a `git checkout <commit> -- <file>` away. No new tools, no opaque archives.

### Alternatives

The data is plain JSON in one directory, so any file backup tool works as an additional or off-machine layer — Borg, restic, rsync, your existing backup system. These complement git (independent second copy) rather than replace it (no readable diffs, coarser granularity).

## Manual Editing

Graph files are plain JSON — you can edit them with any text editor. This is intentional.

**Safe edits:**
- Delete a node: remove its entry from `nodes` and any edges referencing it
- Edit a gist or notes: modify the text directly
- Unarchive: delete the `_archived` key from a node

Use the visual editor or MCP tools for live edits. For manual file editing,
stop the server **before** editing, then start it; alternatively use the
explicit disk reload described above. Restarting after an edit can flush the
old in-memory state over your changes.

## Data Size

Typical graph sizes:
- Small project: 5-20 nodes, 10-30 edges, ~2-5 KB on disk
- Medium project: 20-50 nodes, 30-80 edges, ~10-30 KB on disk
- Active user graph after months: 30-100 nodes, ~15-50 KB on disk

The fixed compaction budget per level (22,000 exact rendered characters — not configurable by design) keeps the active graph small. Archived nodes stay on disk and cost only their anchor line.
