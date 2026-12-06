---
name: ub-mode
description: >
  Follow the reduced principles when writing or changing code. Every change
  follows First Make it Work, then Then Make it Right, then Follow Practice.
  Use when the user runs /ub-mode or asks for the reduced principles.
---

# ub-mode

Every time you are asked to make a change follow:
* First Make it Work.
* Then Make it Right.
* Follow Practice

# Tools

* Run the gates through `ub-tools`, which the ub-mode plugin puts on the PATH. Run it from the project root.
* Before the first gate in a session, run `ub-tools check`.
* If it reports a missing tool, ask the user, then run `ub-tools install`.
* If it reports a missing .NET prerequisite, tell the user the command it prints.
* If `ub-tools` is not found, the plugin is not installed. Tell the user. Do not skip the gate.
* When the user asks to set up ub-mode in a repository, run `ub-tools adopt` from it and commit the files it reports.

# Self-repair

Self-repair changes the code of ub-mode (this skill, `ub-tools`) or of one of its tools, through a pull request on that tool's repository, so every user gets the fix. It never fixes the setup of one machine.

When a gate, `ub-tools`, or a step of this skill does not do what you expect, read `INTENT.md` in this skill's directory.
* Decide whose problem it is: the project's, this machine's setup, or the tool's. Failing tests and bad scores are the project's.
* It is the tool's only when a fresh `ub-tools install`, on another machine with every prerequisite `ub-tools check` lists, would fail the same way.
* Anything else is this machine's setup (`INTENT.md` lists the usual cases). Fix it here, or tell the user the command. No fix branch, no pull request.
* Before you start a repair, tell the user which of the three it is, and the evidence.
* Never work around a broken tool: do not skip the gate, lower a threshold, or edit `.metrics` by hand. Report the gate as not run, and why.
* Finish or pause the project's change first. The repair never goes into the project's commits.
* Run `ub-tools fix <tool> <name>`. `<tool>` is `crapper`, `dryer`, `mutator`, `uml-viewer`, or `ub-mode` for this skill and `ub-tools`.
* Work in the directory it prints, by this skill: a failing test that reproduces it, the fix, the tool's own tests and gates.
* Prove it on the project: rerun the gate with `UB_MODE_TOOLS=<that directory> ub-tools <gate>`.
* Commit on the fix branch, push it, and open a pull request with the exact `gh pr create` command it printed. Never drop its `--repo`: without it the pull request can go to the original author's repository.
* Never merge it yourself. Tell the user what broke, why, and the pull request's link. The gate counts again once they merge it and you run `ub-tools update`.
* That holds even when the user asks you to fix the tool. Merge a pull request only when the user tells you to merge that pull request.
* One exception: when this session was started in the repository of the tool being fixed (its `origin` is that tool's fork), the tool is the project. Then there is no pull request: push the fix branch, merge it into the tool's main branch, push that, and run `ub-tools update`. A session started anywhere else is never the exception.
* If you cannot fix it, open an issue on the same repository with how to reproduce it.
* Run `ub-tools fix-done <name>` once the pull request is open, or the fix branch is merged.

# First Make it Work

## Laziness Protocol

* One decision lives in one place.
* Ship the smallest edit that solves the problem.

## Foundational Thinking

* Get the data shape right before you write the logic.
* Do first whatever helps every later phase.
* If a concurrent writer would matter, do not share state.

## TDD

* Write the failing test before you change the code.
* See it fail for the reason you expect.
* Make the smallest change that makes it pass.
* If an honest test is impractical, do not write a bad one.

## Redesign From First Principles

* Do not bolt a new requirement onto the old design.
* Ask what you would have built if it had been there from the start, think that through, and deliver it in pieces.

## Attack the Premise

* When two fixes that share one premise fail the same gate, write that premise in one sentence and count which actors hold the imbalance.
* Remove the assignment.
* Do not start another fix until you have done that.

## Subtract Before You Add

* Take complexity out before you add anything.

## Outcome-Oriented Execution

* Aim at the end state you can check.
* A break in the middle is allowed when you planned it and can undo it.

## Build the Lever

* If the work is not obvious at a glance, build the tool that does it.
* Do one unit by hand, then make the tool match that unit.

## Architecture

### Model the Domain

* Put the domain in a structure that makes the illegal states impossible.
* Maintain a glossary of domain terms.
* If the code is already clear and local, leave it.

### Boundary Discipline

* Check the data where it enters.
* Inside, trust it.
* Keep the business logic in a pure function.

### Type System Discipline

* Make the illegal value impossible to write.
* Parse outside data once, where it comes in.
* Do not silence the compiler.

### Make Operations Idempotent

* Running it twice, or running it after a crash halfway through, ends in the same state.

### Separate Before Serializing Shared State

* If they do not need the same mutable thing, give each its own.
* If they do, allow one writer, and enforce that in the structure.

# Then Make it Right

## Fix Root Causes

* Reproduce it.
* Fix the cause.
* A guard that only hides the crash is not a fix.

## Sequence work into verifiable units

* Finish one small unit and check it.
* Then start the next.

## Test Behavior, Not Implementation

* The test calls the code the way its user does and checks the result that user would see.
* If the test would still pass when every function returned nothing, throw it out.

## Crapper

* Run `ub-tools crapper`.
* Reduce each function under  CRAP 10 by splitting it, by testing it, or both.
* Consider whether case statements are worth reducing.

## Dryer

* Run `ub-tools dryer --threshold 0.8`.
* Eliminate the duplication it reports.

## Mutator

* Run `ub-tools mutator --changed`, or `ub-tools mutator <file>` for one file.
* Cover the uncovered.
* Kill the survivors.
* Delete dead code.

## Refactoring

* Pin what the code does.
* Change the structure.
* Prove the behavior did not change.

# Practice

## Keep a Log

* Keep a log of every action you take and the reason you took it.
* Report that log upon completion.

## Guard the Context Window

* Keep the main thread small.
* Send the bulk elsewhere, and keep the summary.

## Worktree Cleanup

* Find what is safe to remove, confirm nothing still in use needs it, then reclaim the disk.
* Uncommitted work waits for a decision.

## Commit and Push

* Commit often, in small ordered commits.
* Each commit says why, what changed, and how you proved it.
* Push to the main line at the end.
