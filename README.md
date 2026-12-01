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

Copy `SKILL.md` into your agent's skills directory as `ub-mode/SKILL.md` (for example `~/.grok/skills/ub-mode/SKILL.md`, `~/.claude/skills/ub-mode/SKILL.md`, or `~/.cursor/skills/ub-mode/SKILL.md`), then invoke `/ub-mode`.

## .NET (C#)

### Prerequisites

- A .NET SDK. The port was tested end to end with SDK 10 and Stryker.NET 5.2. A `.slnx` solution needs SDK 9.0.200 or later; with older SDKs keep a `.sln`.
- Python 3.11 or later, for crapper, dryer, and mutator. Each creates its own `.venv` on first run.
- For uml-viewer: the Clojure CLI and Java 21 or later.

### Check out the tools side by side

mutator imports crapper from `../crapper`, so the tools must be siblings:

```bash
mkdir -p ~/tools && cd ~/tools
git clone https://github.com/cquirosj/crapper.git
git clone https://github.com/cquirosj/dryer.git
git clone https://github.com/cquirosj/mutator.git
git clone https://github.com/cquirosj/uml-viewer.git
```

The examples below assume `TOOLS=~/tools` and that you run them from the root of your .NET repository.

### Prepare the solution

- Test projects need the `coverlet.collector` package for coverage. The xUnit, NUnit, and MSTest templates already reference it.
- Install Stryker.NET as a local tool, once per repository:

```bash
dotnet new tool-manifest
```

```bash
dotnet tool install dotnet-stryker
```

Skip `dotnet new tool-manifest` when `.config/dotnet-tools.json` already exists. Stryker's own `stryker-config.json` still applies, so mutation level, ignored mutations, thresholds, and the test runner are configured the way the [Stryker.NET docs](https://stryker-mutator.io/docs/stryker-net/configuration/) describe.

### Run the gates

```bash
$TOOLS/crapper/crapper
```

crapper runs `dotnet test` with coverlet on the nearest `.sln`/`.slnx` (or each test project when there is no solution), then writes `.metrics/crap.edn`. Names are `Namespace.Type`, and the same names are used by every other tool.

```bash
$TOOLS/dryer/dryer
```

dryer compares C# methods, constructors, properties with a body, and operators, and reports pairs at or above the threshold.

```bash
$TOOLS/mutator/mutator --changed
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
clj -Sdeps "{:deps {uml-viewer/uml-viewer {:local/root \"$TOOLS/uml-viewer\"}}}" -M -m uml-viewer.main.ir-generator acme.policy.edn
```

Classes are `Namespace.Type`, so the CRAP and mutation snapshots in `.metrics/` join onto them. See the [uml-viewer README](https://github.com/cquirosj/uml-viewer#run) for opening the viewer.

### Known limits

- The viewer window itself has not been opened on a C# diagram yet; the diagram, the metric join, and jump-to-source were checked through uml-viewer's code and specs.
- Test projects on Microsoft.Testing.Platform have not been tried; crapper uses VSTest's `--collect`. Produce LCOV yourself and pass crapper `--coverage-command` or `--use-existing-coverage`.
- Stryker's own `--since` is not used: in solution mode it ignores every mutant. mutator limits a run with `--mutate` globs instead.
- A mutant that does not compile is not counted, as in Stryker's own score.

See [docs/dotnet-port.md](docs/dotnet-port.md) for how the port was done and the decisions behind it.
