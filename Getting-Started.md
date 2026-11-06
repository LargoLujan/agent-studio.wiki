# Getting started

Agent Studio is built and run from source; there is no installer yet. The interface is in Spanish.

## Prerequisites

- **Windows 11.** The desktop app and the test project target `net10.0-windows10.0.22000.0` because the Windows Hello
  interop they use is a Windows 11 (build 22000) API.
- **.NET SDK 10.0.303** or a later 10.0 feature band (no previews), as pinned in
  [global.json](https://github.com/LargoLujan/agent-studio/blob/main/global.json).
- **Git for Windows.** The orchestration engine drives `git.exe` and worktrees.
- **Microsoft Edge WebView2 Runtime**, used by the code editor and the terminal.
- **PowerShell 7 (`pwsh`)** and **Windows PowerShell**, plus access to the npm registry on the first build.
- **Claude Code CLI** and **Codex CLI**, installed and signed in with your own accounts, for any agent feature. The
  default flow needs both, because the judge must come from a different vendor than the agents that produced the work.
- *Optional:* a local skills index folder with a `catalog.json`, for the skills catalogue.

## Build

Clone to a **short path**. The tests load a native SQLite library from the output folder, and a deep path can exceed the
Windows `MAX_PATH` limit.

```powershell
git clone https://github.com/LargoLujan/agent-studio.git C:\src\agent-studio
cd C:\src\agent-studio
dotnet build AgentStudio.slnx
```

The build must finish with zero warnings (warnings are errors). The first build downloads the Monaco editor and
xterm.js from the npm registry and checks them against pinned SHA-512 hashes. If that download fails the build still
succeeds, but the editor and terminal report that they are unavailable; run the scripts by hand:

```powershell
pwsh -NoProfile -File tools/assets/fetch-monaco.ps1
powershell -NoProfile -File tools/assets/fetch-xterm.ps1
```

## Run

```powershell
dotnet run --project src/AgentStudio.Desktop
```

- **Proveedores** in the top bar opens Auto Doctor, which shows whether Claude Code, Codex and Gemini CLI are installed,
  their versions and whether a session is signed in. These probes send no prompt and spend no quota.
- Open a folder from the welcome page; it becomes a project. Each project needs a trusted verification profile in
  `.agentstudio/verification.json`; for .NET repositories the app proposes one (`dotnet build` and `dotnet test` with a
  TRX report) that you review and save.
- Agent runs spend your subscription quota. They start only when you plan, run an approved plan, open a debate, launch
  an audit or ask for an assisted skill recommendation, or when a run you gave consent to resumes.

Main screens (labels in Spanish): **Explorador** (files and editor), **Orquestador** (requirements, agent team, plan,
run monitor), **Debates**, **Auditar proyecto completo**, **Consumo** (usage), **Memoria** (project memory, search and
daily summary), **Skills**, **Ajustes** (settings), **Proveedores** and **Bloquear** (lock).

## Configuration

Nothing has to be configured before the first run. Settings are saved in `%APPDATA%\AgentStudio\settings.json`. To use
the skills catalogue, set `skillsIndexPath` in that file to the folder that holds your `catalog.json`. Per-project data
lives in your repository under `.agentstudio\` (database, evidence, Markdown memory, daily journal). Details are in the
[README](https://github.com/LargoLujan/agent-studio#configuration).

## Tests

```powershell
dotnet test
```

Tests run on Microsoft.Testing.Platform (xUnit v3). Do not pass `-nologo`: no test runs with it. Filters go after `--`.
CI leaves out four categories:

```powershell
dotnet test AgentStudio.slnx -c Release --no-build -- --filter-not-trait "Category=LocalTools" --filter-not-trait "Category=ConPty" --filter-not-trait "Category=Measurement" --filter-not-trait "Category=ProviderLive"
```

| Category | What it covers |
|---|---|
| `LocalTools` | Real local tools: git worktrees and delivery, Low integrity verification, the WebView2 editor bridge, CLI probes, the journal hook |
| `ConPty` | The real ConPTY terminal session |
| `Measurement` | Performance measurements |
| `ProviderLive` | Real runs of Claude Code and Codex that **spend subscription quota**; skipped unless `AGENTSTUDIO_PROVIDER_TESTS=1` |

More: [Contributing](https://github.com/LargoLujan/agent-studio/blob/main/CONTRIBUTING.md) and the feasibility and
risk analysis in [docs/01](https://github.com/LargoLujan/agent-studio/blob/main/docs/01-viabilidad-y-riesgos.md)
(in Spanish).
