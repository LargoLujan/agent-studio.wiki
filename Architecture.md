# Architecture

Summary of the README and of [docs/02-arquitectura.md](https://github.com/LargoLujan/agent-studio/blob/main/docs/02-arquitectura.md)
(in Spanish), which also covers the context and component views, the process model, task states and the alternatives
that were considered.

## Principles

1. **Agents propose, the system verifies.** Agents (the orchestrator included) produce changes and claims; the builds
   and tests that count as evidence are run by Agent Studio.
2. **Nothing is deleted without a trace.** Decisions, evidence, debate contributions and verdicts are append-only.
3. **The judge does not depend on the orchestrator.** It receives a dossier the system builds from its own stores.
4. **Every number says where it comes from:** exact, estimated or not available.
5. **Pure domain.** Rules for task states, plan validation, verdicts and debates live in a dependency-free layer.

## Solution layers

Dependencies point inwards
([ADR-0002](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0002-capas-y-puertos.md), in Spanish).
`Domain` has no dependencies, every port is defined in `Application`, modules only implement ports and never reference
each other, and `Desktop` is the single composition root. This is what stops the judge (in `Debate`) from depending on
what the orchestrator chooses to show it.

```mermaid
flowchart BT
    Domain[Domain - pure rules]
    Application[Application - use cases and ports]
    Orchestration[Orchestration - engine, planning, verification]
    Debate[Debate - arena, judge, audits]
    Providers[Providers - CLI adapters and probes]
    Observability[Observability - usage, context, quota, logs]
    Memory[Memory - project memory and context packing]
    Security[Security - approvals, paths, redaction]
    Infrastructure[Infrastructure - processes, SQLite, git, terminal]
    SkillsMcp[SkillsMcp - read-only MCP server]
    Desktop[Desktop - WPF app and composition root]
    Tests[Tests - xUnit v3]

    Application --> Domain
    Orchestration --> Application
    Debate --> Application
    Providers --> Application
    Observability --> Application
    Memory --> Application
    Security --> Application
    Infrastructure --> Application
    SkillsMcp --> Application
    Desktop --> Orchestration & Debate & Providers & Observability & Memory & Security & Infrastructure
    Desktop -.->|copied next to the app| SkillsMcp
    Tests --> Desktop
```

| Project | Responsibility |
|---|---|
| `AgentStudio.Domain` | Task graph, plans, decision log, verdicts, debates, metrics, skills, semantic ranking |
| `AgentStudio.Application` | Ports and use cases: providers, execution, orchestration, judging, knowledge, security |
| `AgentStudio.Orchestration` | Engine, planner, verification runner, integration and delivery |
| `AgentStudio.Debate` | Debate Arena, judge and dossiers, orchestrator and project audits, challenges |
| `AgentStudio.Providers` | Claude Code, Codex and Gemini CLI adapters, probes, skill materialiser |
| `AgentStudio.Observability` | Usage projection, context health, quota log, file logging |
| `AgentStudio.Memory` | Project memory, derivation from the log, context packer, journal, semantic index, daily summary |
| `AgentStudio.Security` | Approval gate, path access policy, secret redaction |
| `AgentStudio.Infrastructure` | Processes, Low integrity isolation, ConPTY, git layer, SQLite stores and migrations, embeddings |
| `AgentStudio.SkillsMcp` | Read-only local MCP server (skills recommender and the planner's project history tool) |
| `AgentStudio.Desktop` | WPF app: shell, editor, terminal, orchestrator, debates, usage, memory, skills, tray, lock |

## Lifecycle of an orchestration run

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Desktop
    participant Orc as Orchestrator agent
    participant Eng as Engine
    participant Exe as Executor agent
    participant Ver as Verification runner
    participant Log as Decision log
    participant Judge as Judge agent

    User->>UI: Request and requirements
    UI->>Orc: Ask for a plan with read-only tools
    Orc-->>UI: Plan as strict JSON
    UI->>UI: Parse and validate the plan
    User->>UI: Approve the plan
    UI->>Eng: Start the run
    Eng->>Log: Run header with its hash
    loop Each task in dependency order
        Eng->>Exe: Prompt via stdin in its own worktree
        Exe-->>Eng: Events, usage and report
        Eng->>Ver: Build and test an isolated copy of the commit
        Ver-->>Eng: Evidence addressed by SHA-256
        Eng->>Log: Attempt, evidence and task status
    end
    Eng->>Eng: Integration task merges and verifies the candidate
    Eng->>Judge: Dossier built by the system
    Judge-->>Eng: Structured verdict
    Eng->>Eng: Deterministic verdict validation
    Eng->>Log: Verdict
    User->>UI: Critical approval, optionally with Windows Hello
    UI->>Eng: Deliver to the user branch, fast-forward only
```

1. **Plan.** The orchestrator agent reads the repository read-only and returns a plan as strict JSON. A deterministic
   validator checks it (dependency cycles, write scopes, integration and review requirements, up to 20 tasks); there is
   one correction round, then you approve it
   ([ADR-0013](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0013-protocolo-del-orquestador.md)).
2. **Execute.** Each writing task runs in its own Git worktree outside your repository
   ([ADR-0012](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0012-worktrees-fuera-del-repo.md)). The
   prompt travels through stdin and the process tree is killed on cancel.
3. **Verify.** Build and test steps come from a trusted per-project profile frozen for the run, and run on an isolated
   copy of the commit under a Windows Low integrity token. Test results only count from TRX or JUnit reports
   ([ADR-0016](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0016-perfil-de-verificacion.md),
   [ADR-0017](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0017-verificacion-aislada-baja-integridad.md)).
4. **Integrate.** An integration task merges the branches and the candidate is verified before the run branch advances.
5. **Judge.** A judge from the other vendor reads a dossier built by the system and returns a structured verdict that a
   deterministic validator checks; an invalid verdict gets one correction, then the decision goes to a person
   ([ADR-0006](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0006-juez-independiente-verificable.md),
   [ADR-0014](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0014-independencia-del-juez-con-dos-vendors.md)).
6. **Deliver.** Delivery to your branch is fast-forward only and needs a single-use critical approval, optionally
   confirmed with Windows Hello.

Run state is rebuilt by replaying the decision log, so a run can resume after a restart without repeating attempts,
integrations or deliveries
([ADR-0010](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0010-estado-derivado-del-registro.md)).

## Cross-cutting pieces

- **Providers.** Each agent run is a child process of the official CLI (`claude` with stream JSON, `codex exec --json`).
  Permission modes are passed explicitly, concurrency is limited per provider, and every provider is wrapped by a
  journaling decorator so no prompt runs without a journal entry. Agent Studio never reads the CLIs' credentials.
  Details: [docs/06](https://github.com/LargoLujan/agent-studio/blob/main/docs/06-integracion-proveedores.md) (in
  Spanish).
- **Decision log.** SQLite tables whose triggers reject `UPDATE` and `DELETE`, linked in a hash chain with an external
  anchor for the chain head
  ([ADR-0004](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0004-registro-de-decisiones-append-only.md)).
  Data model: [docs/05](https://github.com/LargoLujan/agent-studio/blob/main/docs/05-modelo-de-datos.md) (in Spanish).
- **Debates.** A debate is its own unit of the log; turns are stateless, rounds are simultaneous and sealed, and
  participants run read-only. Details:
  [docs/07](https://github.com/LargoLujan/agent-studio/blob/main/docs/07-debate-arena-y-juez.md) (in Spanish).
- **Memory and context.** Project memory is append-only and anchored to the log, with a trust level by origin. A tiered
  context packer fails closed when mandatory requirements do not fit, and orders its relevance tiers with a hybrid
  keyword and meaning search over trusted entries. The judge never receives memory
  ([ADR-0022](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0022-memoria-append-only-anclada.md),
  [ADR-0023](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0023-empaquetado-de-contexto-por-niveles.md),
  [ADR-0047](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0047-indice-semantico-local.md)).
- **Security model.** Written down in
  [ADR-0018](https://github.com/LargoLujan/agent-studio/blob/main/docs/adr/0018-modelo-de-amenaza-fase-3.md) (in
  Spanish). Accepted residual risks include that the Low integrity sandbox blocks writes but not reads or network
  access; stronger isolation is planned for Phase 7.
- **Contracts.** The map of ports and whether each one is implemented is in
  [docs/04](https://github.com/LargoLujan/agent-studio/blob/main/docs/04-contratos.md) (in Spanish).
