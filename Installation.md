# Installation

```bash
uv tool install kg-memory     # needs uv: https://docs.astral.sh/uv/ (it brings its own Python)
kg setup                      # asks before each change, backs up what it edits
```

No uv yet? `curl -LsSf https://raw.githubusercontent.com/mironmax/kg-memory/main/install.sh | sh` installs it and runs both steps. Asking an agent to do it? Point it at [INSTALL.md](https://github.com/mironmax/kg-memory/blob/main/INSTALL.md).

`kg setup` checks each piece and fixes what you accept:

- the `kg` command on your PATH and one local memory server for every harness (a systemd user service on Linux);
- **Claude Code**: the knowledge-graph plugin from the `maxim-plugins` marketplace with auto-update on, the `kg_*` tools pre-approved, and the built-in auto-memory off (two memories write conflicting entries);
- **Codex CLI**, **Antigravity CLI** (experimental) and **Claude Desktop**, when installed. Every harness connects through `kg mcp`, which starts the server when it is down and waits out restarts.

`kg setup --plan` shows the list without changing anything. Afterwards `kg doctor` checks everything, `kg update` upgrades kg, the server and every plugin together, and `kg uninstall` reverses setup while keeping your memory.

## Steps only you can take

- **Codex**: run `/hooks` and trust the knowledge-graph hooks. Codex keeps a plugin's hooks off until you approve them, and records trust per hook content, so an update that changes them asks again.
- **Claude Desktop**: fully quit and reopen it after setup. Desktop chat has no hooks: memory arrives on the first `kg_read`.
- Start a new session in each harness.

## Upgrading from 0.11 or earlier

0.12 moves the server out of the plugin into the `kg` command. Install kg as above and run `kg setup`: it replaces the old `kg-memory`/`kg-visual` links (`kg-memory` stays as a shim that runs `kg`), moves a Claude Desktop entry off the npx bridge, and installs the systemd service. Your memory in `~/.knowledge-graph/` is untouched.

See also: [Server Management](Server-Management), [Configuration](Configuration), and the [Antigravity guide](https://github.com/mironmax/kg-memory/blob/main/knowledge-graph/ANTIGRAVITY.md).
