# Product capability map

Meshloop coordinates a development loop: turn an objective into reviewed work, execute it in isolated worktrees, prepare useful context, and require deterministic evidence before acceptance and integration. The [product brief](brief.md) explains the intent; this map separates that intent from current implementation and qualification limits.

The three levels are **product domain → capability family → leaf capability**. Stable `ML-*` IDs identify outcomes within Meshloop; preserve them when names change and never reuse retired IDs. Domain and family rows group their leaves. **Implemented** means the behavior has a documented implementation path, not that every platform or external harness was validated in this change. **Conditional** means configuration, external readiness, or qualification limits apply; a library-only implementation is not an active product dispatch path. These IDs are distinct from harness capability-negotiation fields.

## ML-01 — Plan and govern work

| Level 2: family | Level 3: capability | Status | Owning sources |
|---|---|---|---|
| ML-01.01 Objective planning | ML-01.01.01 Decompose an objective into a structurally validated task DAG | Implemented | [Runtime design](../architecture/runtime-design.md), [planner](../../crates/meshloop-engine/src/planner.rs) |
| ML-01.01 Objective planning | ML-01.01.02 Accept, decline, adjust, or mutate a plan before dependent work proceeds | Implemented | [Operator surface](../README.md#3-operator-surface-parity), [graph mutation decision](../architecture/adr/0028-upstream-graph-mutation.md) |
| ML-01.02 Execution policy | ML-01.02.01 Route work using configured tiers, harness choices, and bounded budgets | Implemented; harness readiness is external | [Routing and budgets](../architecture/adr/0009-routing-budgets.md), [router](../../crates/meshloop-engine/src/router.rs) |
| ML-01.02 Execution policy | ML-01.02.02 Provide typed model-assisted decision extensions | Conditional: library/adapter extension; not wired into default CLI composition | [System 1 boundary](../architecture/adr/0032-system1-decision-port.md), [decision adapter](../../crates/meshloop-adapters/src/jev.rs) |
| ML-01.02 Execution policy | ML-01.02.03 Apply explicitly promoted advisory routing priors | Conditional: opt-in; no demonstrated live benefit | [Learning plane](../architecture/learning-plane.md), [promotion CLI](../../crates/meshloop-cli/src/priors.rs), [bounded worker-routing oracle](../../crates/meshloop-engine/src/priors.rs) |

Structural DAG validation does not establish that a decomposition is good. A task tier selects routing; it does not by itself authorize acceptance. The [operating model](../engineering/agent-workflow.md#execution-with-meshloop) defines eligible deterministic verify gates and the nodes that must remain at `AwaitingReview`.

System 1 sources span different delivery dates: the [product log](product-log.md#next-system-1-decision-engine-epic-ml-016) still points to a next milestone, while decision types, ports, adapter, and benchmark sources now exist. The CLI does not compose `JevClient` and configures `micro_repair: None`; see [composition](../../crates/meshloop-cli/src/compose.rs) and [run-loop construction](../../crates/meshloop-cli/src/main.rs). Their presence does not establish that every actuator, live provider, or performance gate is qualified. This map does not declare the entire initiative delivered; its scope remains in [epic #10](https://github.com/smota/meshloop/issues/10).

The optional learning plane can propose priors, but only explicit `meshloop priors accept --file F --as <identity>` promotes them; promotion and revocation are unavailable through MCP or the cell. Priors influence worker scoring within existing candidate and evidence constraints, not planner routing or kernel authority. The [live results](../engineering/learning-plane-results.md) record **INCONCLUSIVE / NO-GO** for benefit, and the [testing policy](../engineering/testing.md) retains the offline fold failure tracked in [#214](https://github.com/smota/meshloop/issues/214). Implemented plumbing is not proof that learning improves outcomes.

## ML-02 — Execute isolated work

| Level 2: family | Level 3: capability | Status | Owning sources |
|---|---|---|---|
| ML-02.01 Scheduled execution | ML-02.01.01 Schedule ready DAG nodes with bounded concurrent attempts | Implemented | [Bounded concurrency](../architecture/adr/0024-bounded-concurrency.md), [run loop](../../crates/meshloop-engine/src/run_loop.rs) |
| ML-02.01 Scheduled execution | ML-02.01.02 Dispatch and collect configured CLI workers without a background daemon | Implemented; installed CLI and authentication required | [Daemonless execution](../architecture/adr/0022-daemonless-context-engineering.md), [CLI composition](../../crates/meshloop-cli/src/compose.rs) |
| ML-02.02 Workspace and process protection | ML-02.02.01 Run attempts in Git worktrees and propagate accepted ancestor changes | Implemented | [Workspace lifecycle](../workspace-lifecycle.md), [execution lifecycle](../architecture/execution-lifecycle.md) |
| ML-02.02 Workspace and process protection | ML-02.02.02 Own worker process trees and cancel attempts without integration | Implemented; OS mechanisms differ | [Process ownership](../architecture/adr/0025-process-tree-ownership.md), [atomic Windows assignment](../architecture/adr/0035-atomic-process-job-assignment.md), [process adapter](../../crates/meshloop-adapters/src/process.rs) |

Live workers are direct subprocesses. Fixture harnesses are test doubles, not proof of a real model session. Worktree separation and owned-process cleanup do not imply universal sandbox or network containment; see the [threat model](../architecture/threat-model.md).

## ML-03 — Prepare task context

| Level 2: family | Level 3: capability | Status | Owning sources |
|---|---|---|---|
| ML-03.01 Context reduction | ML-03.01.01 Extract code and technical-Markdown skeletons while preserving useful structure | Implemented | [Markdown context](../architecture/adr/0031-markdown-doc-ast-context-engineering.md), [code skeletons](../../crates/meshloop-context/src/skeleton.rs) |
| ML-03.01 Context reduction | ML-03.01.02 Normalize stable prompt prefixes separately from task-specific content | Conditional: library/test path; not active worker dispatch | [Daemonless/context decision](../architecture/adr/0022-daemonless-context-engineering.md), [prompt builder](../../crates/meshloop-context/src/cache.rs) |
| ML-03.02 Retrieval and freshness | ML-03.02.01 Rank signatures and select context while retaining pinned paths | Conditional: CLI signature lookup is active; pinned-path prompt selection is library/test-only | [Context CLI](../../crates/meshloop-cli/src/context_tools.rs), [signature index](../../crates/meshloop-context/src/quant.rs) |
| ML-03.02 Retrieval and freshness | ML-03.02.02 Reuse extracted skeletons with source-sensitive cache validation | Conditional: in-memory library/test/benchmark cache; not wired into CLI or engine | [Delivered cache behavior](product-log.md#key-product-capabilities-delivered), [cache implementation and tests](../../crates/meshloop-context/src/skeleton_cache.rs) |

The active CLI/MCP tools `ast-skeleton` and `symbol-lookup` call extraction and signature lookup directly. Current [worker dispatch](../../crates/meshloop-engine/src/run_loop.rs) calls [build_agent_spec](../../crates/meshloop-engine/src/agent.rs) with empty skeletons, rendering the four-slot task envelope without context selection or normalized prefixes. `SkeletonCache` is exercised by its tests and [xtask benchmarks](../../xtask/src/main.rs), not production dispatch.

The context layer transforms supplied input; it does not launch agents or own persistent run state. Stable prefixes make provider caching possible, but do not guarantee a cache-hit rate. Language coverage and performance depend on the exact build and corpus; this map asserts neither a fixed language count nor latency or token-reduction targets.

## ML-04 — Verify and operate the loop

| Level 2: family | Level 3: capability | Status | Owning sources |
|---|---|---|---|
| ML-04.01 Evidence and acceptance | ML-04.01.01 Run deterministic checks and bound diagnostic-driven repair attempts | Implemented | [Inner-loop repair](../architecture/adr/0026-inner-loop-repair-connection.md), [convergence logic](../../crates/meshloop-engine/src/converge.rs) |
| ML-04.01 Evidence and acceptance | ML-04.01.02 Separate technical acceptance from explicit target-branch integration | Implemented | [Operating model](../engineering/agent-workflow.md#execution-with-meshloop), [execution lifecycle](../architecture/execution-lifecycle.md) |
| ML-04.01 Evidence and acceptance | ML-04.01.03 Record correctness invariants and performance scorecards separately | Implemented in xtask tooling; a report is not a passing threshold | [Testing strategy](../engineering/testing.md), [World D exit policy](../architecture/adr/0036-world-d-ci-exit.md) |
| ML-04.02 Inspection and recovery | ML-04.02.01 Inspect task state, attempts, and events without changing observed state | Implemented | [Operator surface](../README.md#3-operator-surface-parity), [read-only observation](../architecture/adr/0034-read-only-sqlite-observation.md) |
| ML-04.02 Inspection and recovery | ML-04.02.02 Reconcile recorded state and owned resources before resuming work | Implemented | [Recovery design](../architecture/adr/0005-execution-recovery.md), [reconciliation](../../crates/meshloop-engine/src/recovery.rs) |
| ML-04.02 Inspection and recovery | ML-04.02.03 Expose local operator tools over STDIO MCP | Conditional: client discovery and permissions | [MCP architecture](../architecture/adr/0027-mcp-modular-server.md), [MCP implementation](../../crates/meshloop-cli/src/mcp.rs) |

Read-only observation does not mutate application state, but SQLite may create WAL/SHM observation sidecars on an existing ledger. ADRs 0024, 0026, and 0027 still have Proposed decision status in the [ADR index](../architecture/adr/README.md); the implementation claims above rely on their current code paths, not formal decision acceptance.

Only real check results satisfy deterministic verification; model self-reports do not. Successful process exit, smoke completion, and passing a performance target are separate facts. Historical scorecards are not current measurements, and a smoke run above the five-second target does not meet that target even if correctness checks pass. The [native verification policy](../engineering/testing.md#2-test-execution-commands) defines which checks run and how unresolved benchmark failures are reported.

## Scope and evidence boundaries

The [platform policy](../architecture/adr/0001-product-scope.md) names native Windows 10/11 and Linux via WSL2 as Tier A, with macOS Tier B best-effort. Runs stay within their native environment; this map is not fresh cross-platform qualification. Windows uses atomic Job Object assignment; ADR 0035 still records human unsafe-code acceptance as pending. POSIX process groups do not provide automatic descendant cleanup on abrupt parent abort: later recovery reclaims tracked groups, and `setsid` descendants can escape them. See [process ownership](../architecture/adr/0025-process-tree-ownership.md) and [harness limits](../engineering/harnesses.md).

The optional nodecode cell and [bubblewrap worker/verification containment](../engineering/nodecode-containment.md) require Linux/WSL2 native filesystems (WSL state and worktrees on ext4). Native Windows is unsupported and macOS is not claimed for these integrations; nested containers may lack the required containment support. By default, `verify_command` executes worker-written code on the host unless a `[verify] runner` is configured. Optional [AgentFlow integration](../engineering/agent-workflow.md) requires local machine-specific paths and a pinned binary digest.

The [architecture support matrix](../architecture/overview.md#4-support-matrix-boundaries-and-anti-patterns) describes container isolation, network-enabled MCP, and external AST tooling as planned or feature-gated. They are not represented as active default capabilities in this map or the [LikeC4 views](../architecture/likec4/README.md). [Native sub-agent dispatch](../architecture/adr/0039-native-sub-agent-dispatch.md) is accepted but not started. Local in-memory skeleton caching must not be confused with a planned dedicated SQLite AST cache.

Source paths establish implementation location, not fresh execution evidence. Check the owning guide, current source, and validation results together when changing a status. GitHub issues remain the only backlog; this map does not assign future work or replace issue acceptance criteria.
