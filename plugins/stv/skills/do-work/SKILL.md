---
name: do-work
description: "Use when a trace.md with unfinished scenarios exists and the user wants autonomous implementation — 'continue the work', 'implement the traced feature', or after a bundle was selected. Accepts an explicit bundle contract (trace_path + scenario_ids); scans for ready scenarios only when no contract is given."
---

# Do Work — STV Autonomous Execution

## Overview

**do-work automates the complete STV implementation workflow: select unfinished trace scenarios → implement via stv:work → quality gates → loop until done.**

Core principle: Scan trace.md for ready scenarios → Bundle into work chunks → Execute with stv:work → Commit → Repeat.

**Decision Gate:** read `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md` and follow it for every decision here — decide what can be undone and record it, ask about what cannot. Its sizing table defines the tiers (tiny to xlarge) used below.

## When to Use

Use when:
- trace.md with unfinished scenarios exists
- Ready for autonomous implementation execution
- User wants minimal interruption until work is done
- A bundle contract {trace_path, scenario_ids} was handed off from what-we-have-to-work

Do NOT use when:
- No trace.md exists (use `stv:new-task` first)
- User asked a single specific question
- Exploring/researching without implementation

## Workflow Phases

```
Phase A: Task Selection
    ↓
Phase B: STV Work Execution (→ stv:work)
    ↓
Phase C: Context Check
    ↓
Phase D: Loop Decision
    ↓ (loop back to A or stop)
```

### Phase A: Task Selection

**Goal**: Select unfinished scenarios from trace.md and bundle for execution.

0. **Finish an open bundle first**
   - A trace that still has a `Bundle start` line holds a bundle that was cut off before its gates and its commit. With a contract, look for the line in the contract's trace only; without one, look in every `docs/*/trace.md`. Take that bundle to Phase B with the scenarios the line names, even if the table already marks them Complete, and finish it through Finalize. Its scenarios are the File Map source for that pass.
   - Then run the scenarios of the contract, if one was handed over, and stop as Phase D says. An open bundle never uses up the contract.

   **Honor an explicit bundle contract** (if provided)
   - Input: `{"trace_path": "docs/{feature}/trace.md", "scenario_ids": ["1","2"], "size": "...", "rationale": "..."}`
   - Validate: `trace_path` exists; every `scenario_ids` entry is present in that trace's Implementation Status. On mismatch → stop with a targeted-scope error (do NOT widen scope to recover).
   - When the contract is valid: SKIP global trace discovery (steps 1 and the scan part of 3) — the contract IS the scope. Still extract the File Map (step 2) for the selected scenarios.
   - Rescanning the entire project despite an explicit contract is a contract violation.
   - The contract is also the end of the run: Phase D stops when its scenarios are done.

1. **Scan trace files**
   - Glob for `docs/*/trace.md` across the project
   - Read each trace.md's Implementation Status table
   - Collect scenarios where Status != "Complete"

2. **Extract File Map** (MANDATORY)
   - For each trace.md, extract ALL unique file paths from:
     - Section 3c "Persisted files" — backtick-quoted paths under `- Persisted files:`
     - Section 4 "Side Effects" — paths after `UPDATE:`, `INSERT:`, `DELETE:`
     - COMPACT scenarios (marker `> Compact trace`) — backtick-quoted paths under their `Files:` list
   - Deduplicate. Once the bundle is fixed (step 4, or the contract), keep only the files its scenarios name → **File Map Checklist**
   - This is the real completion checklist. Tests are a subset; File Map is the whole.

3. **Prioritize scenarios**
   - Respect dependency order (earlier scenarios first)
   - **Integration-first tiebreaker**: among scenarios at the same dependency level, prioritize those whose File Map entries include existing files with 200+ lines. These core pipeline files are where the new parts get wired in, and they are the work most likely to be put off — do them first.
   - Group by feature if multiple features have ready scenarios
   - Estimate combined size tier

4. **Bundle scenarios** (target: xlarge)
   - Bundle related scenarios into work chunks
   - If total < large: include more related scenarios
   - If total > xlarge: split into multiple bundles, execute first bundle
   - Cap at xlarge per bundle

5. **Show the bundle, then start**
   - If the bundle was handed over, the user has already seen and chosen it: skip this step and go to Phase B.
   - Otherwise post the summary below and go to Phase B without waiting for an answer. The choice of bundle can be changed at any point, so it needs no approval.

```markdown
## Work Bundle

### Target: {feature-name}
Trace: docs/{feature}/trace.md

### Scenarios to implement:
| # | Scenario | Size | Dependencies |
|---|----------|------|-------------|
| {n} | {title} | {tier} | {deps or "none"} |

### File Map (all files trace says to modify):
| # | File | Scenarios | Modified? |
|---|------|-----------|-----------|
| 1 | {path} | {scenario numbers} | pending |

Estimated total: {tier}

Contract: {"trace_path": "...", "scenario_ids": [...]}
```

### Phase B: STV Work Execution

**Goal**: Implement the bundled scenarios using stv:work.

**Record the starting commit** before any code changes. Write the output of `git rev-parse HEAD` on a line under the Implementation Status table of trace.md:

```markdown
Bundle start: {commit} (scenarios {ids})
Already changed at the start: {File Map files that `git -c core.quotepath=off status --porcelain -uall` lists now, or "none"}
```

The File Map gate compares against this commit, so both lines have to outlast a commit and a context reset. If the first line already names these scenarios, the bundle is being resumed: keep both. In a repository without a commit, use the empty tree (`git hash-object -t tree /dev/null`) as the starting commit.

```
Skill(skill="stv:work") invoked
```

Pass the same targeted scope: trace_path + scenario_ids. stv:work iterates ONLY the selected scenarios.

- stv:work performs per-scenario GREEN + Trace Verify
- After completion, update trace.md Implementation Status

**After stv:work completes:**

1. **File Map Completion Gate** (before the gates below)

   List every file changed since the bundle started. `<start>` is the commit on the `Bundle start` line; the first command covers edited, staged and committed files, the second covers new files that are not staged yet:

   ```bash
   root="$(git rev-parse --show-toplevel)"
   git -C "$root" -c core.quotepath=off diff --name-only --no-renames <start>
   git -C "$root" -c core.quotepath=off ls-files --others --exclude-standard
   ```

   Both print paths from the repository root. Compare them with the File Map Checklist.

   A file listed under `Already changed at the start` appears whether or not this bundle touched it. For those files, open the diff (or the file itself when it is untracked, because `git diff` shows nothing for it) and check that the change the scenario asks for is there; if it is not, treat the file as missing from the list. A git-ignored file never appears: check it by opening it.

   For each File Map file that is not in the list, re-read the trace scenario(s) that reference it, work out what change they ask for, and settle it one of three ways:
   - **The change is missing** → implement it and re-run the tests.
   - **The change is already in place** (an earlier bundle made it) → leave the file alone and note the `file:line` that does what the scenario asks.
   - **The trace is wrong** (the scenario works as specified without touching this file) → take the file out of the trace, write the file and the reason in the trace's `## Trace Deviations` section, and go on. This edits the file list only; if a contract test would have to change too, the scenario itself changes, and that goes through the Delta Protocol of `stv:trace` first.

   Go on when no File Map file is open.

   Passing tests alone do not close a bundle: they do not show that the integration code is wired in or the config updated. The File Map does.

2. **Gap Detection Gate** (before quality gates)
   - Re-read spec.md for the feature
   - Compare ALL implemented code against spec requirements
   - Check 5 gap types: `assumption_injection`, `scope_creep`, `direction_drift`, `missing_core`, `over_engineering`
   - If gap detected:
     - Log gap and attempt autonomous correction (1st attempt)
     - Re-run stv:work verify after correction
     - If gap persists → stop and report to user (Phase D)

3. **Quality Gates**
   ```bash
   # Run project-specific commands
   npm test    # or bun test / pytest / dotnet test
   npm run build   # if applicable
   npm run lint    # if applicable
   ```

4. **Spec Re-verification** (before commit)

   Re-read the spec.md referenced in trace.md.
   For each acceptance criterion in the spec:
   - Is it covered by a test?
   - Is it covered by trace Section 4 side effects?
   - Is it implemented in code even if no test covers it?

   IF any spec requirement is not implemented:
   → Implement it now, re-run quality gates.

5. **Finalize (environment-dependent)**
   - Remove the `Bundle start` and `Already changed at the start` lines from trace.md; the next bundle writes its own.
   - Commit with a detailed message referencing trace scenarios (default everywhere a git repo exists).
   - Push / open a PR only where the host environment's workflow policy allows it; pushing to protected or default branches without the host's ship gate is forbidden.
   - If no git policy is known for the environment, commit locally and report — do not invent a push step.

### Phase C: Context Check

**Goal**: Prevent context overflow.

```
IF the harness exposes context usage AND it exceeds ~70%:
  checkpoint (update trace.md Implementation Status) and compact or end with a resume point.
OTHERWISE (no context signal available):
  checkpoint trace.md Implementation Status after EVERY bundle and prefer ending
  at bundle boundaries with a resume point.
/compact is host-specific and optional — never assume it exists.
```

### Phase D: Loop Decision

**Goal**: Decide whether to continue autonomous work.

**Continue to Phase A if all of these hold:**
- No bundle contract was handed over: the user or the calling skill chose those scenarios, not the rest of the trace
- More unfinished scenarios exist in trace.md
- All requirements understood
- No blockers
- Context budget OK

**Stop and report to user if:**
- All scenarios complete (feature done)
- The handed-over bundle is done; list the scenarios left in the trace under Remaining
- Requirements are unclear, and neither the request, the code nor the conversation settles them
- A decision came up that the decision gate leaves to the user
- Context near limit
- Major milestone reached
- Gap detected and autonomous correction failed (2nd gap = escalate)

**Report format when stopping:**

```markdown
## Work Session Report

### Completed
- {N}/{total} scenarios GREEN + Verified
- Feature: {feature-name}

### Remaining
- {M} scenarios still pending
- Next: Scenario {n} — {title}

### Decisions made without asking
- {decision — why — how to undo, or "none"}

### Quality
- Tests: {pass}/{total} passing
- Build: clean / {N} errors
- Lint: clean / {N} warnings

### Next Step
→ Run `stv:do-work` to continue
→ Or `stv:work docs/{feature}/trace.md` for specific trace
```

## Decisions During Execution

Unexpected decisions come up while implementing. Apply the decision gate to each:

```
for each unexpected decision:
  if it can be undone (design, file structure, library, internal interface):
    → decide, record it in the Auto-Decision Log, go on
  elif stored data in use or a published contract, and a route exists that
       leaves the old one intact (a new column, the old endpoint kept):
    → take that route, record it in the Auto-Decision Log, go on
  else (money, permissions, security, secrets, anything sent or released
       outside, or no such route):
    → finish the scenarios of this bundle that do not depend on the answer,
      then move to Phase D and ask the user
```

**Auto-Decision Log format:** see `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md`. Minimum fields: Decision, Rationale, How to undo.

## Integration with Other Skills

**INVOKES:**
- `stv:work` — Per-scenario implementation execution in Phase B

**CALLED BY:**
- `stv:what-we-have-to-work` — After bundle selection
- `stv:what-to-work` — After routing

**PRECONDITIONS:**
- `docs/{feature}/trace.md` must exist
- trace.md must have unfinished scenarios or a `Bundle start` line
- If not → guide to `stv:new-task`

## Do Not

- Start implementation without trace.md
- Widen scope beyond a provided bundle contract (trace_path + scenario_ids), or rescan the project despite one
- Stop to ask about a decision that can be undone
- Leave a decision you made yourself unlogged
- Build new helper files and leave the core file they plug into untouched — parts without wiring do not work, and the wiring is the feature
- Declare work complete while a File Map file is still open (neither changed, already in place, nor taken out of the trace with a reason)
- Take a file out of the trace because the change is hard or was put off
- Edit a contract test to make it pass
- Treat test coverage as equivalent to spec coverage
- Skip the gap detection gate, which runs before the quality gates
- Attempt more than one autonomous gap correction per bundle (escalate on the second)
- Skip quality gates (test, build, lint)
- Skip Spec Re-verification before commit
- Run past a bundle boundary without a checkpoint in trace.md
- Push to a protected or default branch without the host environment's ship gate
