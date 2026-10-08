# Server Management

One shared HTTP MCP server on `127.0.0.1:8765` serves every session: Claude Code, Codex, Antigravity and Claude Desktop. Harnesses connect through `kg mcp` (stdio), which starts the server when it is down and waits out restarts, so the tools stay connected. The SessionStart hooks start it too, and wait for it so a cold start still gets its preload. Nothing ever stops or restarts a server you are running except your own `kg` commands.

## Commands

```bash
kg status                    # running? which version, from where
kg start | stop | restart    # through systemctl when the service is enabled
kg logs [-f]
kg commit                    # commit the storage git repository now
kg editor [stop]             # visual editor at http://localhost:8766
kg doctor                    # check every piece the memory depends on
kg update                    # upgrade kg, restart the server on it, update the plugins
```

Concurrent starts are serialised, and a second server on the same storage refuses to run. A failed start records its cause in `~/.local/state/knowledge-graph/last_start_error`; the hooks report that cause instead of retrying, and the next successful `kg start` clears it.

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /` | MCP Streamable HTTP (agent tool calls) |
| `GET /health` | Simple health check with version, session count |
| `GET /api/health` | Detailed health for visual editor |
| `GET /api/projects` | Read-only stored project inventory, independent of harness history |
| `GET /api/nodes/{level}/{id}/score` | Read-only archival/refill score inspection |
| `POST /api/nodes/rename` | Safe node rename with reference updates |
| `GET /api/graph/read` | REST read (visual editor). Supports `reload=true` to force disk re-read |
| `POST /api/nodes` | REST create/update node |
| `DELETE /api/nodes/{level}/{id}` | REST delete node |
| `POST /api/edges` | REST create/update edge |
| `DELETE /api/edges/{level}/{from}/{to}/{rel}` | REST delete edge |
| `GET /api/nodes/{level}/{id}` | REST read node (auto-promotes archived → active) |
| `GET /api/progress/{task_id}` | REST get task progress |
| `POST /api/progress` | REST set task progress |
| `GET /api/sessions/{id}/stats` | REST session stats |
| `WS /ws` | WebSocket for visual editor real-time updates |

All endpoints require a local `Host` header (`localhost` / `127.0.0.1` / `::1`); other hosts get `421` — this closes the DNS-rebinding route around CORS. HTTP also refuses cross-site `Sec-Fetch-Site` and non-local `Origin` headers; WebSocket upgrades require a local (or absent) `Origin`. There is no authentication beyond that: the trust boundary is processes on your machine — see [SECURITY.md](https://github.com/mironmax/kg-memory/blob/main/SECURITY.md).

## File Locations

| What | Where |
|------|-------|
| Memory (plain JSON) | `~/.knowledge-graph/` |
| Logs, PID, last start error, setup backups | `~/.local/state/knowledge-graph/` (a server on a port other than 8765: `port-<N>/` inside it) |
| The `kg` command and server code | uv's tool environment (`uv tool dir`) |
| Systemd user unit (Linux) | `~/.config/systemd/user/kg-memory.service` |

## Systemd Service (Linux)

`kg setup` installs and enables `kg-memory.service`. Check it with `systemctl --user status kg-memory` and `kg status`; `kg uninstall` removes it.

## Data Recovery

If graph data is lost or corrupted, use backups first (see [Data and Backup](Data-and-Backup#recovery)). If backups are unavailable, use **kg-scout** to mine Claude Code transcripts and Codex rollouts and rebuild knowledge from past sessions:

```
/kg-scout
```

Scout scans the relevant harness's index and selectively reads its transcripts/rollouts — no separate recovery script required. Extend `cleanupPeriodDays` in `~/.claude/settings.json` to maximize the recoverable history window.

## Troubleshooting

- Start with `kg doctor`; it names each broken piece and the fix.
- Tools offline: `kg start` prints why a start fails. A harness still on a 0.11 plugin connects by URL and needs `/mcp` → Reconnect (Claude Code) or a new session (Codex) after a restart; `kg update` moves it to `kg mcp`.
- A `KG PREFLIGHT:` line in the log names an incompatible dependency: `kg update`, or `uv tool install --reinstall kg-memory`.
- `kg status` shows another version than `kg version`: `kg restart`.

Agents have the same recipes in the `kg-ops` skill: "run /kg-ops and fix the memory server" is a complete instruction.
