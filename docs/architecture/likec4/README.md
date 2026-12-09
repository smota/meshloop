# Product architecture views

These LikeC4 sources explain the existing daemonless runtime and selected hexagonal boundaries. The [capability map](../../product/capabilities.md) describes outcomes; [component boundaries](../boundaries.md) and [architecture decisions](../adr/README.md) own the contracts. This is a conceptual model, not a deployment topology or a claim that optional integrations are active.

| View | Text equivalent |
|---|---|
| `index` — Dependency boundaries | CLI composes the engine and concrete adapters. CLI calls context inspection tools directly. Engine consumes pure domain types and has context-library dependencies. Adapters implement engine ports. Domain has no process or storage dependency. The view selects important crate dependencies rather than enumerating every import. |
| `execution` — Daemonless execution | An operator starts accepted work through CLI. Engine coordinates worktree, harness/check, and state/evidence ports. Adapters perform Git, process, and SQLite I/O. A configured CLI worker runs in its owned worktree; no background service is required. |
| `preparation` — Context inspection tools | An operator requests `ast-skeleton` or `symbol-lookup` through CLI or local MCP. CLI reads bounded workspace input and calls context extraction or signature lookup, returning a tool result. Default worker dispatch does not use skeleton-cache, pinned-path selection, or prefix enrichment; those remain library/test/benchmark paths. |

Dependency arrows show source-level relationships. Execution arrows show calls through ports; an engine-to-adapter call in that view does **not** mean the engine imports a concrete adapter. Arrows in the preparation view show information flow. Shape, labels, and these descriptions provide meaning without relying on color.

The execution view stops at dispatch. Worker outputs must still pass the deterministic checks and acceptance policy described in the [operating model](../../engineering/agent-workflow.md#execution-with-meshloop); target-branch integration is separate. Process ownership is not a promise of general network or filesystem sandboxing. The model omits System 1 extensions (not composed by default CLI), optional learning-plane cells, and planned or feature-gated container, network MCP, and external AST services. Advisory priors are wired into worker routing only after explicit CLI promotion; MCP and the cell cannot promote them. Their measured live benefit is INCONCLUSIVE / NO-GO. See the [capability map qualifications](../../product/capabilities.md#scope-and-evidence-boundaries) for the retained offline fold failure, Windows/WSL2/macOS support tiers, POSIX cleanup limits, Linux/WSL2-only optional containment, host verification default, and AgentFlow integration requirements. Scorecards belong to xtask tooling outside these runtime views.

## Validate and render

Run from the repository root with Node.js available. LikeC4 **1.61.1** is documentation tooling, not a new Meshloop runtime or package dependency.

```bash
npx --yes likec4@1.61.1 validate --json --no-layout --max-warnings 0 docs/architecture/likec4
npx --yes likec4@1.61.1 export png --theme dark --outdir ../meshloop-diagrams docs/architecture/likec4
```

Check that validation discovers all three DSL files and reports zero errors and warnings. PNG export needs the browser support reported by the CLI. Keep generated images outside the repository and inspect every view for readable labels and direction. The dark export theme keeps group headings readable on the exported transparent background. When a launcher changes working directories, pass an absolute project path.

`likec4.config.json` defines an isolated scope; `specification.c4` declares visual kinds and relation tags; `model.c4` owns elements and relationships; `views.c4` projects small views. Capability metadata refers to stable `ML-*` IDs. Product claims and source links must stay aligned with the capability map. The full repository gate remains [native `mise run verify`](../../engineering/testing.md#2-test-execution-commands); diagram validation is separate evidence.
