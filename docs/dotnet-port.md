# .NET (C#) support for ub-mode

Status: done, 2026-12-01. All four companion tools handle C#, each on the default branch of its fork:

| Fork | Commits | What it adds |
| --- | --- | --- |
| [cquirosj/crapper](https://github.com/cquirosj/crapper) | `4e3ae62`, `3bc9185` | C# complexity, coverlet LCOV coverage, generated/test file rules |
| [cquirosj/dryer](https://github.com/cquirosj/dryer) | `fc16053`, `4e9e213` | C# units and normalization for duplicate detection |
| [cquirosj/mutator](https://github.com/cquirosj/mutator) | `12017a3`, `fd57a68` | Stryker.NET adapter, `--from-stryker`, C# privacy rule |
| [cquirosj/uml-viewer](https://github.com/cquirosj/uml-viewer) | `cab8da7`, `7e623d4`, `dbfd766`, `e897634` | C# scanner and source extractor, shared helpers with Go |

Each clone has `origin` = the fork and `upstream` = unclebob. No PRs go to unclebob. How to use the tools on a .NET
repository is in the [README](../README.md#net-c).

`SKILL.md` stays language-neutral; the tools cover C#. ub-mode is now a Claude Code plugin whose `ub-tools` command
installs the forks into `~/.ub-mode/tools` (or `$UB_MODE_TOOLS`) and runs them, so a project never needs the tools'
paths.

## Approach

The tools already had clean language seams:

- crapper, dryer and mutator are Python and parse every non-Clojure language with `tree-sitter-language-pack`,
  which ships the C# grammar (`"csharp"`). C# is one new language module per tool, following the Java and Swift
  modules. Shared files changed only to register the language.
- uml-viewer is Clojure with a hand-written reader per language. C# got its own reader, scanner and source
  extractor, modeled on the Go ones.
- The naming convention ties them together: every tool names a member's owner `Namespace.Type` (nested types
  `Namespace.Outer.Inner`), so `.metrics/crap.edn`, `.metrics/mutate/*.edn` and the uml-viewer diagram join by `:ns`
  with no overlay changes.

New code went into new files where possible, so `git fetch upstream && git merge upstream/master` (mutator:
`upstream/main`) stays cheap.

## crapper

- Entries: methods, constructors (named after the type), finalizers (`~T`), properties and indexers with a body
  (indexers named `this`), operators (`operator +`, `implicit operator int`), and top-level statements as
  `Program.Main`. Local functions and lambdas stay inside their member.
- Decisions: `if`, `for`, `foreach`, `while`, `do`, `catch`, exception filters, `when` clauses, `?:`, each
  switch-expression arm, each `case`/`default` label, `?.`, pattern `and`/`or`, `&&`, `||`, `??`, `??=`.
- Coverage: the existing LCOV path. crapper runs `dotnet test` with coverlet's LCOV format on the nearest `.sln`
  (preferred over `.slnx`, because SDKs before 9.0.200 cannot read `.slnx`), or on each test project when there is
  no solution, and merges the per-project `coverage.info` files by summing hits. A failed test run and a missing
  coverlet give different warnings.
- Skipped: `bin/`, `obj/`, `Migrations/`, `*.g.cs`, `*.g.i.cs`, `*.Designer.cs`, `*AssemblyInfo.cs`. Test code: a
  file or a dotted directory part ending in `Tests`, `Test`, `Specs` or `Spec`.

## dryer

- Units: the members crapper scores, when they have a body.
- Normalization: calls keep the method name (generic ones included) and `new` keeps the constructed type; receivers,
  member reads, locals and literals normalize away; `??`, `??=`, `?.` stay.
- Same file rules as crapper.

## mutator: Stryker.NET

**Decision (2026-11-30): use Stryker.NET rather than a native C# engine.** .NET developers already know Stryker,
can read its docs, configure it with `stryker-config.json`, and run it on their own. The spike confirmed it fits.

### Spike results (Stryker.NET 5.2.0, SDK 10.0.301)

- **Runs as-is on a solution.** `dotnet stryker -s Acme.slnx -r json -O target/stryker`: 24 mutants in about 8 s
  (one build, mutant schemata, coverage-based test selection). The per-mutant rebuild a native engine would need
  does not exist here.
- **The JSON report has what the adapter needs.** mutation-testing-elements schema v2: `files` keyed by absolute
  path, each with `source` and `mutants[]` carrying `id`, `mutatorName`, `replacement`, `status`, `statusReason`,
  `location.start/end` (1-based line and column), `coveredBy`, `killedBy`.
- **Mapping works with mutator's own code**: line/column to offset, owner via `functions._owner` over crapper's
  function list, then `FormResult`s with `form_id` / `digest` / `mutation_id` written by `metrics.write_results`.
- **User config is respected.** Mutants excluded by `stryker-config.json` arrive as `Ignored` and are dropped.
- **`--since` is unusable in solution mode.** Stryker treats the whole solution directory as test code, so every
  change looks like a test change and every mutant is ignored. `--test-project` is refused in solution mode, and
  `--since` rejects `HEAD~1`.

### What was built

- For `.cs` files mutator runs `dotnet stryker` once per solution (nearest `.sln`/`.slnx`, or per test project
  with no solution) with `-r json -r html -r progress -O target/stryker/<target>`, then converts the report into
  `.metrics/mutate/<namespace>.edn`.
- A file or `--changed` run adds `-m <path relative to its .csproj>` per file instead of Stryker's `--since`;
  Stryker matches `--mutate` globs against the project directory. `--max-workers` becomes `-c`.
- `--from-stryker <report.json>` converts a report produced elsewhere (CI, custom options).
- Several reports for the same mutant merge with the best outcome winning.
- Status mapping:

  | Stryker | mutator |
  | --- | --- |
  | Killed, Timeout | killed |
  | Survived | survived |
  | NoCoverage | uncovered |
  | Ignored, CompileError, RuntimeError, Pending | not a site |

  A mutant that does not compile is not counted, as in Stryker's own score. mutator counts it as killed in the
  other languages.
- C# privacy: a member with no `public`, `internal` or `protected` modifier is private (`defn-/`), C#'s default.
- No report (Stryker missing, build or initial test run fails) exits `2` with the end of Stryker's output.

### Native-engine notes (fallback, not built)

Kept in case Stryker stops fitting:

- Operators: the Java set, plus `??` → drop the right side, `?.` → `.`, `is not` → `is`, pattern `and`/`or`.
- Test command: `dotnet test` on the nearest solution, or the test projects that reference the source project (not
  the nearest `.csproj`, which is the production project).
- Workers would fight over each project's `bin/` and `obj/`; each needs its own output
  (`dotnet test --artifacts-path <worker>/artifacts`). Every mutant is a build plus a test run, so scope runs to
  changed files.

## uml-viewer

- `read_csharp.clj` masks comments, preprocessor lines and every literal form (regular, verbatim, raw, interpolated,
  char) at the same offsets, then reads usings (global, static, alias), file-scoped and block namespaces, and type
  heads.
- `graph_csharp.clj` emits one class per namespace that declares types and one per class, interface, struct, record
  or enum, nested types included. Partial types merge, the file named after the type first.
  - Base lists become `:implements` (interface target) or `:inheritance`, resolved against the scanned types.
  - Project types named in a type's own text become `:dependency`, resolved the way C# does: nested types, enclosing
    namespaces, aliases, then usings and global usings.
  - Usings link namespaces; usings outside the project become foreign classes.
  - Ops: public methods and properties with code, and every member of an interface. Auto-properties are left off
    because nothing scores them.
- `source_csharp.clj` finds a member's declaration (not a call) in its own type's masked text, ignoring nested types,
  and searches the sibling files of a partial type.
- The C# code duplicated two pieces of the Go code, so those moved into `graph/source-files` and
  `source/start-source`, used by both.

## Verification

- Sample solution: `src/Acme.Domain` and `tests/Acme.Domain.Tests` (xUnit + coverlet.collector), SDK 10. crapper,
  dryer, mutator (through Stryker) and uml-viewer ran end to end on it. The diagram's class names match
  `crap.edn` and the mutation snapshots exactly, the overlay gave every scored member its CRAP and kill counts, and
  jump-to-source landed on the declaration.
- Each tool's own test suite passes with the C# tests added (uml-viewer: 485 specs).
- ub-mode's gates on the new code: every new function is under CRAP 10, dryer reports no duplicates involving it,
  and mutation testing killed every mutant (uml-viewer: 185 of 185 with `clj -M:mutate`).

## Open items

- Windows (Git Bash): the launchers, `ub-tools check` and `adopt` were fixed after a test on a clean Windows 11 VM
  (virtualenvs in `Scripts`, UTF-8 mode, `python`/`py -3` when there is no `python3`, LF scripts). The C# gates
  on real code and uml-viewer have not been run on Windows yet.
- Not tried: Microsoft.Testing.Platform test projects (coverage uses VSTest's `--collect`), several test projects
  covering one source file under Stryker, Stryker on SDK 8.
- The uml-viewer window has not been opened on a C# diagram; the IR, overlay join and extractor were checked
  through code and specs.
- mutator's own engine cannot run uml-viewer's specs: one upstream spec expects paths relative to the working
  directory, and mutator's symlinked worker directories break it. uml-viewer's `clj -M:mutate` works.
- Upstream code over ub-mode's gates, left alone: mutator's `parse_args` is CC 33 (32 upstream; `--from-stryker`
  added one branch). `read_csharp.clj` produced 137 mutations and clj-mutate suggests splitting it.
- Pre-existing upstream test failures, unrelated to C#: crapper's `test_cli` needs `bb`; mutator's `test_swift`
  fails on upstream code.
