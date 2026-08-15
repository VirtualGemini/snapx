---
name: code-review
description: Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes — Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents as independent lead generation, then requires the primary agent to verify every finding and cover the complete diff and spec before reporting. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to "review since X".
---

Two-axis review of the diff between `HEAD` and a fixed point the user supplies:

- **Standards** — does the code conform to this repo's documented coding standards?
- **Spec** — does the code faithfully implement the originating issue / spec?

Both axes run as **parallel sub-agents** so they don't pollute each other's context. Their reports are investigation input only: the primary agent verifies every final finding and independently reviews the full change.

The issue tracker should have been provided to you — run `/setup-matt-pocock-skills` if `docs/agents/issue-tracker.md` is missing.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point — a commit SHA, branch name, tag, `main`, `HEAD~5`, etc. If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here — not inside two parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.) — fetch via the workflow in `docs/agents/issue-tracker.md`.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, record that the Spec axis has no source.

### 3. Identify the standards sources

Anything in the repo that documents how code should be written, such as `CODING_STANDARDS.md` or `CONTRIBUTING.md`.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below — a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation — and, like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name** — a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code** — the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy** — a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps** — the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession** — a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches** — the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery** — one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change** — one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality** — abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains** — long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man** — a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest** — a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn both sub-agents in parallel

**Standards sub-agent prompt** — include:

- The full diff command and commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full — the sub-agent has no other access to it.
- The brief: "Return candidate review leads, not final findings. Report — per file/hunk where relevant — (a) every place the diff violates a documented standard: cite the code location and the standard (file + rule); and (b) any baseline smell you spot: name it and cite the hunk. For every lead, explain the concrete impact and a practical remediation. Distinguish hard violations from judgement calls — documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** — include:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Return candidate review leads, not final findings. Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Cite the code location and quote the spec line for each lead, then explain the concrete impact and a practical remediation. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Verify the leads and independently review the change

Treat every sub-agent finding as an **unverified lead**. The primary agent owns every final finding and any claim about review coverage.

Build an audit ledger containing:

- Every changed file from `git diff --name-status <fixed-point>...HEAD`, including renamed, deleted, generated, configuration, documentation, and test files.
- Every requirement in the spec, when a spec exists, with a status of implemented, partial, missing, or out of scope.
- Every sub-agent lead, with its verification status.

For each lead:

1. Open the cited file and read the complete surrounding symbol or module, not only the diff hunk. For a deleted or renamed file, inspect the relevant pre-change version as well.
2. Check the claim against the exact diff and the cited repo standard, smell baseline, or spec requirement.
3. Inspect relevant unchanged definitions, callers, tests, error paths, and boundary behaviour needed to establish the effect.
4. Keep the lead only when primary evidence supports a precise location, a real impact, and a practical remediation. Correct its scope or severity when the evidence supports a narrower claim; discard unsupported, speculative, duplicate, or non-actionable leads.

Then perform an independent primary-agent pass over every changed file and hunk. Account for each spec requirement and inspect the relevant callers, tests, error paths, and boundary cases even when no sub-agent mentioned them. Add any evidence-backed findings the sub-agents missed.

This phase is complete only when every changed file and every available spec requirement has an audit-ledger disposition, and every retained finding has a supported location, governing evidence, concrete impact, and practical remediation. Record any inaccessible evidence or unresolved coverage gap as a review limitation.

### 6. Write the verified report

Write the report from the primary agent's verification notes, not by reproducing or lightly cleaning the sub-agent reports. Present retained findings under separate `## Standards` and `## Spec` headings (see _Why two axes_). For each finding, give the code location, supporting standard or spec evidence, verified impact, and practical remediation. If an axis has no verified findings, say so.

Add a `## Limitations` section whenever evidence, files, tests, callers, or specification material could not be inspected. State the affected scope and avoid claiming that the review is complete.

End with a one-line summary: total verified findings per axis, and the worst issue _within each axis_ (if any). Keep the axes separate and do not pick a single winner across them.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
