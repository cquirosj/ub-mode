# ub-mode

`ub-mode` is an agent skill that enforces disciplined software engineering principles when writing or changing code. It is loosely based on portions of [@poteto](https://github.com/poteto)'s rules (`poteto-mode` / `pstack`), reduced and paired with deterministic quality-gate tools:

1. **First Make it Work** — Laziness Protocol, Foundational Thinking, TDD, Redesign From First Principles, Attack the Premise, Subtract Before You Add, Outcome-Oriented Execution, Build the Lever, and Architecture (Model the Domain, Boundary Discipline, Type System Discipline, Make Operations Idempotent, Separate Before Serializing Shared State).
2. **Then Make it Right** — Fix Root Causes, Sequence Work into Verifiable Units, Test Behavior (Not Implementation), [Crapper](https://github.com/cquirosj/crapper) (`CRAP < 10`), [Dryer](https://github.com/cquirosj/dryer) (duplication `< 0.8`), [Mutator](https://github.com/cquirosj/mutator) (cover the uncovered, kill the survivors, delete dead code), and Refactoring.
3. **Practice** — Keep a Log, Guard the Context Window, Worktree Cleanup, and Commit and Push in small ordered commits.

This fork adds .NET (C#) support. The companion tools below are forks of [unclebob](https://github.com/unclebob)'s originals with C# added; they are not sent back upstream.

## Companion Tool Repositories

`ub-mode` relies on deterministic quality-gate tools to enforce structure, complexity, duplication, and test thoroughness:

- [cquirosj/crapper](https://github.com/cquirosj/crapper) — Computes cyclomatic complexity, test coverage, and CRAP score per function so every function stays under the CRAP threshold (`< 10`).
- [cquirosj/dryer](https://github.com/cquirosj/dryer) — Detects structural code duplication so duplicate blocks (`>= 0.8` similarity) are eliminated.
- [cquirosj/mutator](https://github.com/cquirosj/mutator) — Runs mutation testing to expose uncovered code and surviving mutants that tests fail to catch. For C# it runs [Stryker.NET](https://stryker-mutator.io/docs/stryker-net/introduction/).
- [cquirosj/uml-viewer](https://github.com/cquirosj/uml-viewer) — Visualizes components, coverage, CRAP, mutation scores, and dependency directions.

Each fork keeps `upstream` pointed at unclebob's repository, so upstream changes can still be merged in.

## Installation

### Claude Code

ub-mode is a Claude Code plugin. Its repository is also the marketplace that lists it. Once per machine:

```bash
claude plugin marketplace add cquirosj/ub-mode
```

```bash
claude plugin install ub-mode@cquirosj
```

The same works inside a session with `/plugin marketplace add cquirosj/ub-mode` and `/plugin install ub-mode@cquirosj`. Start a new session afterwards. The skill is `/ub-mode:ub-mode`, and Claude also uses it when you ask for the reduced principles.

The plugin puts `ub-tools` on the PATH of Claude's shell. It installs and runs the four companion tools, so no project needs to know where they live:

| Command | What it does |
| --- | --- |
| `ub-tools check` | Reports missing tools and prerequisites, and for a .NET project, coverlet and Stryker |
| `ub-tools install` | Clones any missing tool from the `cquirosj` forks |
| `ub-tools update` | Fast-forwards every installed tool |
| `ub-tools crapper`, `dryer`, `mutator` | Runs that tool in the current directory, with any arguments |
| `ub-tools uml <policy>` | Writes a uml-viewer diagram from a policy file |
| `ub-tools adopt` | Turns ub-mode on for every change in the current repository (see below) |
| `ub-tools fix <tool> <name>` | Sets up a branch `fix/<name>` to repair a tool or ub-mode itself (see Self-repair) |
| `ub-tools fix-done <name>` | Removes that fix area once its branch is pushed |

The skill runs `ub-tools check` before its first gate and asks you before running `ub-tools install`, so the first `/ub-mode:ub-mode` on a new machine sets the tools up. They go in `~/.ub-mode/tools`, side by side, because mutator imports crapper from `../crapper`. To use checkouts you already have, set `UB_MODE_TOOLS` in `~/.claude/settings.json`:

```json
{ "env": { "UB_MODE_TOOLS": "/path/to/the/folder/holding/crapper" } }
```

To pick up a new ub-mode version, run `claude plugin marketplace update cquirosj`, then `claude plugin update ub-mode@cquirosj`, and start a new session. New tool versions come from `ub-tools update`.

### Windows

`ub-tools` and the tool launchers are shell scripts. Claude Code on Windows runs its commands in Git Bash, so they work there. When you run them yourself, use Git Bash too: from PowerShell or cmd, `ub-tools` does nothing.

- **Python:** install it from python.org or with `winget install Python.Python.3.13`. That gives `python` and `py`, not `python3`. `ub-tools` and the launchers try `python3`, then `python`, then `py -3`, and use the first one that is 3.11 or later, so the Microsoft Store `python3` shortcut is skipped.
- **Java 21** (uml-viewer only): `winget install Microsoft.OpenJDK.21`.
- **Clojure CLI** (uml-viewer only): it is not in winget, and the official `win-install.ps1` is no longer supported. Use the MSI from [casselc/clj-msi](https://github.com/casselc/clj-msi/releases), which installs `clj` and `clojure` for PowerShell, cmd and Git Bash.

The tools create their virtualenvs in `.venv\Scripts` and run Python in UTF-8 mode. Each repository's `.gitattributes` keeps the shell scripts on LF line endings when git's `core.autocrlf` is on.

### Turn it on for a repository

Installed, the plugin only applies when you run `/ub-mode:ub-mode` or ask for the reduced principles. To have Claude follow it for every code change in a repository, add this section to the repository's `CLAUDE.md`:

```markdown
<!-- BEGIN UB-MODE -->
## Engineering rules

Follow the `ub-mode:ub-mode` skill for every code change in this repository:
test first, then run its gates (`ub-tools crapper`, `ub-tools dryer --threshold 0.8`,
`ub-tools mutator --changed`) and fix what they report before committing.
<!-- END UB-MODE -->
```

Or ask Claude to "set up ub-mode in this repository", which runs `ub-tools adopt` from it. adopt:

- adds that section to `CLAUDE.md` at the repository root, creating the file if needed. Running it again replaces the section between the markers and leaves the rest of the file alone.
- adds the `cquirosj` marketplace and enables `ub-mode@cquirosj` in `.claude/settings.json`, keeping every other setting. Claude Code offers the marketplace and plugin to anyone who clones the repository and trusts its folder.

Commit both files. Other repositories are not affected.

### Self-repair

[`skills/ub-mode/INTENT.md`](skills/ub-mode/INTENT.md) states what each gate, `ub-tools` and the skill must guarantee, and the signs that one is broken: crapper scoring nothing in changed code, mutator finding no source files, a traceback. Only a defect that a fresh install on any machine would hit is repaired this way; a problem of one machine's setup (a prerequisite missing or not restored, an install the system blocks) is fixed on that machine, with no branch or pull request. When Claude sees a defect, the skill has it repair the tool instead of working around it:

1. It finishes or pauses the project's change, and reports the gate as not run.
2. `ub-tools fix <tool> <name>` creates the branch `fix/<name>` of that tool's fork in `~/.ub-mode/fixes/<name>` (`UB_MODE_FIXES` moves it), as a git worktree. The other tools are checked out beside it at their installed versions, so `UB_MODE_TOOLS=~/.ub-mode/fixes/<name> ub-tools <gate>` runs the fixed tool on the project. `<tool>` can be `ub-mode`, for the skill and `ub-tools`.
3. Claude fixes it test first, runs the tool's own tests and gates, proves it on the project, pushes the branch, and opens a pull request on your fork with the `gh pr create --repo cquirosj/<tool>` command `fix` prints. It never merges: you review and merge, then `ub-tools update` (or a plugin update, for ub-mode) brings the fix in. Asking Claude to fix the tool does not change that; only telling it to merge a specific pull request does. The one exception is a session started in the repository of the tool being fixed: there the tool is the project, so Claude pushes the fix branch and merges it into the tool's main branch with no pull request.
4. `ub-tools fix-done <name>` removes the fix area. It refuses while anything there is uncommitted or unpushed.

`fix` refuses when a clone's origin is the original repository, and `ub-tools check` reports whether `gh` is signed in.

### Other agents

Copy `skills/ub-mode/SKILL.md` into your agent's skills directory as `ub-mode/SKILL.md` (for example `~/.grok/skills/ub-mode/SKILL.md` or `~/.cursor/skills/ub-mode/SKILL.md`), and put `bin/ub-tools` on your PATH.

## .NET (C#)

### Prerequisites

- A .NET SDK. The port was tested end to end with SDK 10 and Stryker.NET 5.2. A `.slnx` solution needs SDK 9.0.200 or later; with older SDKs keep a `.sln`.
- Python 3.11 or later, for crapper, dryer, and mutator. Each creates its own `.venv` on first run.
- For uml-viewer: the Clojure CLI and Java 21 or later.

### Prepare the solution

- Test projects need the `coverlet.collector` package for coverage. The xUnit, NUnit, and MSTest templates already reference it.
- Install Stryker.NET as a local tool, once per repository:

```bash
dotnet new tool-manifest
```

```bash
dotnet tool install dotnet-stryker
```

Skip `dotnet new tool-manifest` when the repository already has a tool manifest. Stryker's own `stryker-config.json` still applies, so mutation level, ignored mutations, thresholds, and the test runner are configured the way the [Stryker.NET docs](https://stryker-mutator.io/docs/stryker-net/configuration/) describe. In a fresh clone of a repository whose manifest already has Stryker, run `dotnet tool restore` once. `ub-tools check` reports coverlet or Stryker when either is missing, including a Stryker that is in the manifest but was never restored, and then exits 1.

### Run the gates

From the root of the .NET repository:

```bash
ub-tools crapper
```

crapper runs `dotnet test` with coverlet on the nearest `.sln`/`.slnx` (or each test project when there is no solution), then writes `.metrics/crap.edn`. Names are `Namespace.Type`, and the same names are used by every other tool.

```bash
ub-tools dryer --threshold 0.8
```

dryer compares C# methods, constructors, properties with a body, and operators, and reports pairs at or above the threshold.

```bash
ub-tools mutator --changed
```

mutator runs Stryker on the solution, limited to the changed files, and converts Stryker's report into `.metrics/mutate/<namespace>.edn`. Run it with no arguments for every C# file, or with a path for one file. `--from-stryker <mutation-report.json>` converts a report you produced yourself, for example in CI. Stryker's HTML report is under `target/stryker/`.

All four tools skip `bin/`, `obj/`, `Migrations/`, generated files (`*.g.cs`, `*.Designer.cs`, `*AssemblyInfo.cs`), and test projects (`Acme.Domain.Tests/`, `*Tests.cs`).

### See it in uml-viewer

Write a policy at the repository root, for example `acme.policy.edn`, with the root namespace as `:prefix`:

```edn
{:title "Acme"
 :lang :csharp
 :src "src"
 :prefix "Acme"
 :foreign [System Microsoft]
 :hierarchical true
 :out "acme.edn"}
```

Generate the diagram:

```bash
ub-tools uml acme.policy.edn
```

Classes are `Namespace.Type`, so the CRAP and mutation snapshots in `.metrics/` join onto them. See the [uml-viewer README](https://github.com/cquirosj/uml-viewer#run) for opening the viewer.

### Known limits

- The viewer window itself has not been opened on a C# diagram yet; the diagram, the metric join, and jump-to-source were checked through uml-viewer's code and specs.
- Test projects on Microsoft.Testing.Platform have not been tried; crapper uses VSTest's `--collect`. Produce LCOV yourself and pass crapper `--coverage-command` or `--use-existing-coverage`.
- Stryker's own `--since` is not used: in solution mode it ignores every mutant. mutator limits a run with `--mutate` globs instead.
- A mutant that does not compile is not counted, as in Stryker's own score.

See [docs/dotnet-port.md](docs/dotnet-port.md) for how the port was done and the decisions behind it.
