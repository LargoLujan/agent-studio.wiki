# Glossary

Terms used across Agent Studio, its README and its documents. Where the interface or the Spanish documents use another
word, it is given in brackets.

**Agent.** A run of an official coding CLI (Claude Code or Codex) launched by Agent Studio as a child process, with an
explicit role, permissions and working folder. Agents are treated as untrusted workers.

**Agent team** [plantilla]. The set of agents of a project: by default Claude Code as orchestrator and executor, and
Codex as judge (`DefaultAgentRoster`). Debates add two participants and two more judges.

**Approval, critical approval.** An explicit decision by the user recorded in the log. Critical approvals, such as
delivering to your branch, are single-use and can require Windows Hello.

**Audit whole project** [Auditar proyecto completo]. Verifies the `HEAD` commit in isolation and has a judge that did
not produce the code report conformance, evidence and open problems.

**Auto Doctor.** The provider panel (**Proveedores**) that shows whether each CLI is installed, its version and whether
a session is signed in, without sending any prompt.

**Context health.** How full the model's context window is at each step, compared with that step's model window, with
warning, compress and critical thresholds (70 / 85 / 95 % by default).

**Context packing.** Building the context an agent receives from project memory in fixed tiers, mandatory requirements
first. It fails closed: if the mandatory requirements do not fit, packing fails instead of dropping them. Since Phase 12
the relevance tiers are ordered by the hybrid search.

**Context renewal.** Starting a fresh session with a hand-off that the system builds, instead of resuming an exhausted
or interrupted one.

**Cross jury.** In a debate whose participants come from both vendors, a judge from each vendor; if they disagree, the
decision goes to the user.

**Debate Arena** [Debates]. Structured debates between agents in six modes: free, adversarial, architecture review,
implementation audit, orchestrator review and tribunal. Rounds are simultaneous and sealed, and a judge reads a blinded
dossier.

**Decision log** [registro de decisiones]. The append-only record of every decision, evidence reference and verdict, in
SQLite tables whose triggers reject updates and deletes, linked in a SHA-256 hash chain with an external anchor for the
chain head. Run and debate state is derived from it.

**Delivery** [entrega]. Moving the run's verified result to your branch: fast-forward only, after a critical approval.

**Dossier.** The material the judge decides from, built by the system from its own stores, never by the orchestrator.
In debates it is blinded.

**Evidence.** Build and test results, documents and agent text captured by the system and addressed by their SHA-256
hash. Test results only count from TRX or JUnit reports.

**Executor** [ejecutor]. The agent that writes code for a task, confined to its own worktree, without a shell by
default.

**Hybrid search.** Keyword (BM25) and meaning (cosine similarity of embeddings) search fused with reciprocal rank fusion,
used by the semantic index.

**Integration task.** The plan task that merges the branches of the writing tasks; the candidate is verified before the
run branch advances.

**Journal** [bitácora]. The mandatory daily Markdown file per project, `.agentstudio/bitacora/YYYY-MM-DD.md`, with one
line per prompt sent to an agent. It is append-only and versioned with the project. A deterministic daily summary is
built from it.

**Judge** [juez]. The agent that reviews the work and issues a structured verdict. It runs read-only, on a vendor
different from every agent that produced the work, and receives no memory, no skills and nothing from the semantic index.

**Low integrity.** A Windows integrity level. Verification runs build and test on an isolated copy of the commit with a
Low integrity token, which blocks writes outside its area but not reads or network access.

**MCP server.** `AgentStudio.SkillsMcp`, a local, read-only Model Context Protocol server used by the assisted skills
recommender and, since Phase 12, by the planner's project history tool.

**Orchestrator** [orquestador]. The agent that reads the repository read-only and proposes a plan as strict JSON. The
**engine** [motor] is the deterministic code that validates the plan, runs it and records everything.

**Orchestrator auditor.** Deterministic checks over the decision log of a run that raise alerts and can request a
replan, which blocks delivery until the user decides.

**Phase** [fase]. A unit of the development plan with acceptance criteria and evidence
([docs/08](https://github.com/LargoLujan/agent-studio/blob/main/docs/08-plan-y-criterios-de-aceptacion.md), in Spanish).

**Project memory** [Memoria]. Append-only entries anchored to the decision log, each with a trust level by origin;
untrusted or inherited entries stay in quarantine until accepted. Only trusted entries reach agent prompts.

**Provider, vendor.** A provider is a CLI adapter (Claude Code, Codex, Gemini CLI); the vendor is the company behind it
(Anthropic, OpenAI, Google). Judge independence is checked by vendor.

**Quota.** Subscription usage limits: passive for Claude Code (only what runs report) and an opt-in read-only call for
Codex.

**Semantic index.** The Phase 12 local index over what is anchored in the decision log (project memory and journal
entries), with embeddings computed on your machine by multilingual-e5-small; it lives in `%LOCALAPPDATA%` and can be
deleted and rebuilt with the same result.

**Skills.** Instruction packages for agents from a local skills index (`catalog.json`), organised by sector and tags,
activated per scope (global, project, agent) and checked for health.

**Unattended work** [trabajo desatendido]. Runs that continue without you: every attempt ends with a classified outcome,
and with your per-run consent a run waits for a usage-limit reset and resumes after a restart, never switching provider,
account or model.

**Verdict** [veredicto]. The judge's structured decision, checked by the deterministic `VerdictValidator`. An invalid
verdict gets one correction; then the decision escalates to a person. A verdict can be **challenged** [impugnar], which
opens a revision debate with a different judge.

**Verification profile.** The trusted list of build and test steps in `.agentstudio/verification.json`. Plans only name
its steps, never commands, and it is frozen for each run.

**Worktree.** A Git worktree created outside your repository, one per writing task, so agents never write in your
working copy.
