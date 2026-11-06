# Agent Studio wiki

Agent Studio is a Windows desktop IDE (C#, .NET 10, WPF) that plans work with AI coding agents, lets them debate, and
only accepts the result when an independent judge from another vendor confirms it against evidence the system captured
itself. It wraps the official **Claude Code** and **Codex** CLIs, which you install and sign in to with your own
accounts.

This wiki is an English entry point. The full design documentation lives in the repository under
[docs/](https://github.com/LargoLujan/agent-studio/tree/main/docs) and is written **in Spanish**; the pages here
summarise it and link to the source documents.

## Status

**Work in progress.** The orchestration engine, the independent judge, the Debate Arena, unattended work and the local
semantic index are implemented and tested. The visual agent builder, traceability, remote Git, packaging and other parts
are not built yet. There is no installer: the app is built and run from source. The interface is in Spanish.

- Latest release: see [Releases](https://github.com/LargoLujan/agent-studio/releases).
- Build and tests run in [GitHub Actions](https://github.com/LargoLujan/agent-studio/actions/workflows/ci.yml) on every
  push to `main` and every pull request.
- Phase by phase: [Phases and status](Phases-and-Status).

## Key ideas

- **Agents propose, the system verifies.** Builds and tests that count as evidence are run by Agent Studio, not by the
  agent that wrote the code.
- **Independent judge.** The judge comes from a different vendor than every agent that produced the work, receives a
  dossier the system builds, and its structured verdict is checked by deterministic rules.
- **Nothing is deleted without a trace.** Decisions, evidence, debate contributions and verdicts go into an append-only,
  hash-chained decision log, and run state is rebuilt from it.
- **Isolated work.** Each writing task runs in its own Git worktree outside your repository; delivery to your branch is
  fast-forward only and needs your approval.
- **Every number says where it comes from:** exact, estimated or not available.

## Pages

- [Getting started](Getting-Started): prerequisites, build, run and tests.
- [Architecture](Architecture): solution layers and the lifecycle of an orchestration run.
- [Decision records](Decision-Records): every ADR with an English summary.
- [Phases and status](Phases-and-Status): what is done, in progress and planned.
- [Glossary](Glossary): the terms used across the project.

## Elsewhere

- [README](https://github.com/LargoLujan/agent-studio#readme): overview, features, configuration and known limitations.
- [Documentation index](https://github.com/LargoLujan/agent-studio/blob/main/docs/README.md) (in Spanish).
- [Contributing](https://github.com/LargoLujan/agent-studio/blob/main/CONTRIBUTING.md) and
  [security policy](https://github.com/LargoLujan/agent-studio/security/policy).
- Licence: [MIT](https://github.com/LargoLujan/agent-studio/blob/main/LICENSE).
