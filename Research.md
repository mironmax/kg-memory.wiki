# Research

What the 2026 agent-memory literature says, read against the conditions this plugin actually runs under, and what the plugin changed because of it. The full notes live in the repository: one card per paper in [`docs/research/`](https://github.com/mironmax/claudecode-plugins/tree/main/docs/research) and a [synthesis](https://github.com/mironmax/claudecode-plugins/blob/main/docs/research/synthesis.md) of where the papers disagree. This page is the short version.

## Why read papers against conditions

Most memory papers measure a regime unlike this one: procedural trajectories rather than declarative knowledge, benchmark streams rather than real work with a human correcting in the loop, weeks rather than months. A result only transfers when its conditions do. So every card states the paper's conditions, whether they hold here, and what — if anything — it would change. Thirteen papers were read, ten from a planned list and three found through their references; none of their experiments was re-run.

## Three variables that separate cleanly

The literature keeps confusing three different things. Pulled apart, each points somewhere concrete:

1. **Granularity.** Principle-level knowledge transfers and stays durable; instance-level traces transfer poorly and can hurt when reused far from where they were made. A node should state a lesson that stays true outside the session that produced it; the episode belongs in session notes the node points to.
2. **Update regime.** Rewriting the same stored text again and again degrades it. Writing once, at the moment of insight, is the regime where abstraction helped.
3. **Timing.** Experience helps most when it arrives at the decision point it governs, selectively, rather than all at once at the start.

## Where the papers conflict, and what explains it

**Is abstraction good or harmful?** Abstract insights transferred across coding benchmarks better than raw traces (2604.14004); in another study consolidated lessons degraded while raw episodes stayed competitive (2605.12978). The explaining condition is *how* abstraction happens: a lesson written once from one trajectory held up; one rewritten in place, in view of earlier rewrites, fell from the ceiling to about half. Distance matters too — abstraction pays across domains, where raw specifics mislead, less so where the memory was made.

**Does continuously updated memory compound or corrode?** Studies that report compounding run short horizons with reliable labels (a handful of iterations, gated edits); studies that report corrosion run hundreds of steps. A short study sees the rise, not the fall. Delta edits beat whole-store rewrites, yet no study runs a gated, delta-edited store for months with sparse labels — which is this plugin's regime. This one stays open.

**Push memory to the model, or let it pull?** Selective, step-wise retrieval beat injecting everything at the start — but mostly for weaker or smaller models; the strongest backbones rarely retrieved at all. Full context won while the history fit. This plugin combines both regimes (a bounded preload with the whole active graph one read away, plus selective recall at the prompt and at the file), a combination no paper tests.

**Who should curate, with what evidence?** Curators that see only the model's own trajectory inherit its errors; curators that can check a claim against the world do better. A maintenance agent here sees the graph only, so the server does the checking it cannot — for example, it works out where a moved file went before an anchor chore runs.

## What changed in the plugin because of this

| Evidence | Change |
|---|---|
| In-place rewriting is the one maintenance pattern measured to degrade memory | A **churn guard**: no chore rewrites a node whose gist already changed twice in 30 days |
| Principles transfer; instances don't | **Lift** chores write the lesson several dated episodes share once, as a principle node, and link the episodes to it |
| Timing: memory at the decision point | **File recall**: the memory about a file arrives when the agent opens or edits it |
| Curators need evidence beyond the trajectory | **Anchor** chores get the server's verdict on each stale file pointer (git's recorded rename, or the one same-named file), never a guess |
| In-stream gains are weak evidence of long-run value | A **replay harness** scores recall decisions against logged endorsements before any ranking change ships |
| Persistent knowledge kept separate from executable skills is what made skill evolution work (WikiSkill: +15 points with the wiki, versus without) | The plugin keeps memory in the graph and procedure in skills, and grows nodes from observed failures rather than digesting skill text |

## Open questions this plugin can answer from its own logs

The logs hold every recall decision, silences included; every endorsement with the route by which the node reached the session; every chore decision; and the storage root's git history. None of these gives a with/without counterfactual — that needs a paired benchmark — but they can answer, read-only:

- Do nodes rewritten more often get endorsed less per exposure?
- Are pushed routes (preload, recall) or pulled routes (search, read) endorsed more?
- Are instance-shaped nodes endorsed less than principles, and does the gap widen outside their home project?
- Do chores cause a "maintenance shock" — less endorsement of the nodes they touched?
- When a node the session needed had to be dug up, did the store, the retrieval, or the use fail?

The first measurement to take is how noisy replay is across time windows, because that sets the smallest difference any of the others can report.

See [[Direction]] for how these fit into what comes next.
