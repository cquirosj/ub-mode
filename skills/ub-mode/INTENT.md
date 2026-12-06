# What ub-mode is for

Read this when a gate, `ub-tools`, or the skill itself does not behave the way you expect. It says what each piece
has to guarantee, so you can tell a project problem from a broken tool.

## The whole

ub-mode exists so that code is test-driven, simple, free of duplication, and proven by tests that would catch a
change in behavior. The gates are deterministic checks of that. A gate that passes when the code does not meet its
guarantee is broken, and so is a gate that cannot run on code it claims to support. Both are worse than a failing
gate, because they look like success.

## Each piece

### ub-tools

- Guarantees: `check` reports what is missing and only that. `install` and `update` leave every tool runnable. The
  gate commands run the installed tool in the current directory with the arguments given. `adopt` writes the
  CLAUDE.md section and the settings, and a second run changes nothing.
- Broken when: `check` reports something missing that is installed, or passes when a gate then cannot start; a
  tool fails to start right after `install`; `adopt` changes files on a second run, or loses content that was
  already in them.

### crapper

- Guarantees: every function, method, constructor and property with a body in the analyzed code gets a CRAP score,
  computed from its cyclomatic complexity and the coverage the project's own tests produce. `.metrics/crap.edn`
  matches what it prints.
- Broken when: code changed and no function in it is scored; coverage is 0% (or 100%) everywhere while tests exist
  and pass; complexity is 1 for a function with branches; a file that should be skipped (generated, `bin/`, `obj/`,
  tests) is scored; it crashes or prints a traceback.

### dryer

- Guarantees: pairs of functions whose structure is at least as similar as the threshold are reported, whatever
  their names, literals and local variables.
- Broken when: it crashes; it reports nothing for two functions that differ only in names or literals; it reports
  pairs from skipped files.

### mutator

- Guarantees: every mutation site in the selected code is either run against the project's tests and reported as
  killed or survived, or reported as uncovered. For C# that run is Stryker.NET, and Stryker's own configuration
  applies. `.metrics/mutate/*.edn` matches what it prints.
- Broken when: it says there are no source files while changed source files exist; every mutant is ignored or not a
  site; the baseline fails while the project's tests pass when you run them yourself; a mutant that the tests
  obviously catch survives; it crashes, or a hanging mutant stops the run.

### uml-viewer

- Guarantees: the diagram has one class per type and namespace in the policy's source, named the way crapper and
  mutator name them (`Namespace.Type`), so the metrics join onto it.
- Broken when: a type in the source is missing, names do not match `.metrics/crap.edn`, or it crashes.

### The skill

- Guarantees: every step in `SKILL.md` can be followed as written with the tools as they are.
- Broken when: a step names a command or option that does not exist, or what a tool does contradicts what the skill
  says it does.

## Not a broken tool

- Failing tests, a high CRAP score, duplication, survivors and uncovered sites in the project's code. Those are the
  gates working. Fix the project.
- This machine's setup: a prerequisite that is missing (an SDK, coverlet, Stryker, Python, `gh`), not restored
  (`dotnet tool restore`), or installed where the tools do not look; an install the operating system blocks. Fix it
  here, or tell the user the command. It gets no fix branch and no pull request. If `check` passed while it was
  missing, `check` is broken as well, and only that part is the tool's.
- A tool that is behind: run `ub-tools update` and try again before you call it broken.

A failure that first shows up while installing can still be the tool's. A version range that lets in a dependency
release that breaks every new install is a defect of the tool, not of the machine: a fresh install anywhere fails
the same way.
