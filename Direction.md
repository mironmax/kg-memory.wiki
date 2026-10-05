# Direction

Where the project stands, how it decides what to do next, and what is on the way. The working roadmap lives in the repository ([`roadmap/`](https://github.com/mironmax/claudecode-plugins/tree/main/roadmap)); this page is the view from above it.

## Where it stands (v0.11.0)

The memory is a knowledge graph held by one local server, and the server makes every decision: what to preload, what a prompt or a file should recall, what maintenance is due. That made the second harness a small step. **Claude Code and Codex CLI** now run the same plugin against the same memory, and what one learns the other recalls. Codex support was checked against a real Codex session, not only a simulation.

The 0.10 releases closed a *polish phase* whose rule was: make the memory measurably better before making it reach further. It delivered recall at the file an agent is working on, a replay harness that scores recall against logged endorsements, maintenance that repairs stale file pointers and lifts repeated episodes into principles, a guard against over-rewriting, a review of 13 papers read against this system's conditions (see [[Research]]), continuous integration, and a formal pass that modelled the concurrent parts in Lean and fixed five of the ten issues it found. A later finding — two agents editing one node could drop each other's work — was modelled, reproduced and fixed in 0.10.1. 0.10.2 fixed two more formal findings (a rename that could re-point an edge, a fork that shared its parent's memory session) and three Codex boundary defects that an audit found by running the real Codex CLI: the quota reading, how the server identifies Codex's tool calls, and shell file recall.

## What 0.11.0 added

0.11.0 resolves Codex relative shell reads from completed rollout
calls, adds explicit `nl`/`rg` file recall and a Codex history-scout recipe,
and makes folderless sessions user-only. The editor discovers stored
projects through the server, searches every tier and explains archival
scores. A hub floor and endorsement-aware orphan selection retain useful
memory. F12 fixes a fork taking over an unbound session, and the evaluator
can report what a session did after staged recall.

The recommended setup now combines the working agreement and response
rules in v3; the older component benchmarks have not been rerun on that
combined text. See the
[changelog](https://github.com/mironmax/claudecode-plugins/blob/main/CHANGELOG.md).

0.11.0 adds experimental Antigravity CLI support: a native package with
preload, prompt and file recall, and large replies delivered through hooks.
A compaction checkpoint now resets what a session counts as in context, in
every harness. Each session is told when to wrap up, from its own harness's
quota gauge, and Antigravity gains a maintenance runner and a scout recipe.
Signed-in resume, fork, clear and compaction checks are still open. See the
[Antigravity guide](https://github.com/mironmax/claudecode-plugins/blob/main/knowledge-graph/ANTIGRAVITY.md).

## How the next step gets chosen

- **Measure before changing.** Every recall decision and endorsement is logged; a ranking or threshold change has to beat the baseline on replay, and the replay's own noise sets how small a difference counts.
- **Three variables, kept apart:** granularity (principles over instances), update regime (write once, avoid repeated rewrites), timing (memory at the decision point). A change should say which one it moves.
- **The server decides; harnesses carry.** New reach comes from thin adapters, never from logic copied into a harness.
- **Model it, reproduce it, then fix it.** Concurrent and stateful code gets a small model with an exhaustive search, a reproduction against the real code, and a fix with a test that fails on the old code.

## Next

- **Desktop coverage.** Claude Desktop's Code tab runs preload and file recall; chat has tools without hooks and needs an explicit project path. Codex desktop preload and tools were checked on Linux. Other platforms still need measured coverage.
- **Antigravity to stable.** Signed-in lifecycle checks (resume, fork, clear, compaction) and a real maintenance run (the runner is verified with a mock model only).
- **Bounded replies for every client.** A large batch of full nodes or an oversized graph can exceed what a client keeps inline, while the server records it as read. Bounded replies with explicit continuation would close this for every harness.
- **The remaining formal findings:** project-level live updates in the visual editor, and a one-tick archive/refill flicker.
- **A leaner codebase.** A reviewed list of places the same behaviour fits in less code (helpers used once instead of re-implemented, tables instead of branches, clearer module seams), now safe to do under CI.

## Later

- **A with/without benchmark** on hard tasks, using only cross-project principles, to test whether a well-kept memory multiplies what the model can do — the counterfactual the logs cannot supply. Held until its design is agreed.
- **More harnesses.** Cursor's prompt-context and quota channels remain unverified. Antigravity is experimental (above).
- **Team memory.** Shared pools across people and agents, with role agents that concentrate what a team learns. The storage already carries a namespace field so that this can arrive without a migration.
