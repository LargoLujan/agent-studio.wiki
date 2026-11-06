# Phases and status

Taken from "Roadmap and Status" in the [README](https://github.com/LargoLujan/agent-studio#roadmap-and-status), which
is built from the acceptance tables in
[docs/08](https://github.com/LargoLujan/agent-studio/blob/main/docs/08-plan-y-criterios-de-aceptacion.md), the backlog
in [docs/18](https://github.com/LargoLujan/agent-studio/blob/main/docs/18-peticiones-y-pendientes.md) (both in Spanish)
and what is present in `src/` and `tests/`. Future work carries no dates.

"Verified by tests" means an acceptance criterion is covered by automated tests but its manual demonstration in the app
is still pending.

## Done

| Phase | Scope | Notes |
|---|---|---|
| 0 · Architecture and prototype | Solution, contracts, domain rules, SQLite schema, provider probes | Closed |
| 1 · Minimal IDE | Docking shell, explorer, Monaco editor, ConPTY terminal, dark theme, structured logging | Integrated; the editor and per-project layout criteria await a manual demonstration |
| 2 · Providers | Claude Code and Codex adapters, structured output, cancellation, concurrency limits, skill materialisation | Done for Claude Code and Codex; Gemini CLI is parked |
| 3 · Orchestration | Engine, worktrees, integration, isolated verification, decision log, canvas, approvals, end-to-end run with a cross-vendor judge | Closed 2026-10-18 after nine adversarial security review rounds; the canvas demonstration in the app is pending |
| 4 · Observability and memory | Usage, export, context health, quota, project memory, context packing, skills screen and recommender, daily summary | Integrated 2026-10-18; usage, context health and skills screens verified by tests only |
| 5 · Debate Arena and judge | Six debate modes, limits, verdict validation, project audit, orchestrator auditor, challenges | Closed 2026-10-21 with real demonstrations of every mode |
| 8 · Unattended work | Classified attempt endings, quota waits, resume, sleep handling, context renewal, tray, managed exit, Windows Hello and lock | Integrated 2026-10-29 and partly verified live; sleep, sign-out, fingerprint confirmation and a real usage limit are still to be demonstrated |
| 12 · Local semantic index | Journal anchored as memory with its trust level, on-device embeddings, hybrid keyword and meaning search, relevance in context packing, a history tool for the planner; nothing reaches the judge | Merged 2026-11-05 ([PR #4](https://github.com/LargoLujan/agent-studio/pull/4)); search quality, speed and the history tool measured, the rest verified by tests; the manual demonstration of **Memoria** is pending |
| UI fix rounds 1 and 2 | Fixes from the first live walkthrough and real-time bars for context, quota and budget | Integrated; round 2 verified live on 2026-11-03 |

A CI workflow builds the solution and runs the test suite on Windows for every push to `main` and every pull request
(merged 2026-11-05, [PR #2](https://github.com/LargoLujan/agent-studio/pull/2)).

### Phase 12 in numbers

From docs/08 and the Phase 12 evidence (in Spanish):

- Hybrid search in a blind validation with 60 new questions: the answer was in the top 5 for 43 of them, against 35 with
  keyword search (FTS5) alone.
- Speed with 10,000 entries: 75 ms at the 95th percentile for a search (target: under 200 ms).
- The embedding model is downloaded only after you agree, and only a local file with a pinned size and SHA-256 is
  loaded. Without it, search falls back to keywords and says so.

## In progress

- **Phase 12 follow-ups.** Three small fixes to the **Memoria** screen found in the 2026-11-05 walkthrough (V40 to V42)
  and improvements to the hybrid search seen on the real journal (P40), listed in docs/18.
- **UI polish round 2b.** Small issues found in the 2026-11-03 walkthrough (journal view refresh, status bar context
  during planning, accessible names of some list items, layout at certain widths).
- **Manual demonstrations** of the criteria marked "verified by tests" in Phases 1, 3, 4, 5, 8 and 12.
- **Self-audit.** 93 tests fail when run under Low integrity (mostly tests that create temporary folders in
  `LocalAppData`), so "Audit whole project" cannot yet approve this repository.
- **Design review** of [docs/17](https://github.com/LargoLujan/agent-studio/blob/main/docs/17-constructor-visual-de-agentes.md)
  (in Spanish), whose open decisions gate Phases 13 to 15.

## Planned

In the agreed order:

1. **Phase 13 · Visual agent builder.** One canvas with "team" and "plan" layers, per-agent bars, a model catalogue with
   deterministic recommendations, a per-project setup wizard, agent questions with options, and Windows Hello as a fixed
   barrier for critical actions.
2. **Phase 14 · Final product block.** Multiple UI languages (Windows language by default), plain-language texts, info
   buttons, a help chat, client documentation export, and **Phase 9 · Work and traceability**: milestones, backlog,
   board, traceability links, participation, usage per milestone, estimates, budgets and a "Repository and changes" view.
3. **Phase 6 · Auto Doctor and Auto Graph.** Full environment checks, a Roslyn dependency graph, a skills doctor and
   generated Mermaid diagrams.
4. **Phase 10 · Remote Git.** Publishing, pull requests and synchronisation with GitHub through `gh`.
5. **Phase 7 · Security, testing and packaging.** Strong verification isolation, network policy and prompt-injection
   defences, a DPAPI credential vault (only the `ICredentialVault` contract exists today), an effective-permissions view,
   an installer with updates, and an end-to-end traceability suite.
6. **Phase 15 · Full UI check** of every screen, option and prompt.
7. **Phase 11 · Per-project environments and services** (Docker Compose, Dev Containers): optional and deferred.

Out of scope for now: an Azure and Microsoft Fabric add-on, and other operating systems. Gemini CLI stays parked until it
can be used with an API key.

Design and acceptance criteria: Phases 6 to 11 in
[docs/16](https://github.com/LargoLujan/agent-studio/blob/main/docs/16-ampliacion-plataforma-de-proyectos.md) and
docs/08; Phases 12 to 15 in docs/17 §9 (all in Spanish).

## Known limitations

See "Known limitations" in the [README](https://github.com/LargoLujan/agent-studio#known-limitations). In short: no
installer yet, Spanish-only interface, a blocked agent's question cannot be answered, five agent-definition fields are
stored but not yet applied, two approvals bypass the central approval gate, a human "decide myself" debate resolution is
not replayed after a restart, the usage report has no filters, and the Low integrity sandbox does not block reads or
network access.

## Roadmap board

The open work is tracked as issues on the public [Agent Studio roadmap](https://github.com/users/LargoLujan/projects/4) board, grouped by status: Backlog, Planned, In progress and Done. No dates are promised.
