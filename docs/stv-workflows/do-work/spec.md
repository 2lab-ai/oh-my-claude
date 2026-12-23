# stv:do-work — Workflow Spec
> STV Spec (workflow reference) | Created: 2026-07-14 | Source: plugins/stv/skills/do-work/SKILL.md

## 1. Overview (Proposal)

do-work automates the complete STV implementation workflow: select unfinished trace scenarios → implement via `stv:work` → quality gates → loop until done (SKILL.md "Overview"). Core principle: scan `trace.md` for ready scenarios, bundle into work chunks, execute with `stv:work`, commit, repeat (SKILL.md "Overview"). Every decision passes the Decision Gate in `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md`; bundle sizes use its sizing table (SKILL.md "Decision Gate").

## 2. Trigger Contract — Use-when / NOT-when

Use when: a `trace.md` with unfinished scenarios exists; ready for autonomous execution; user wants minimal interruption until done; a bundle contract `{trace_path, scenario_ids}` was handed off from `what-we-have-to-work` (SKILL.md "When to Use").
NOT when: no `trace.md` exists (use `stv:new-task` first); user asked a single specific question; exploring/researching without implementation (SKILL.md "When to Use").

## 3. Workflow Trace — Phase A→B→C→D loop

```
Phase A (Task Selection)
  step 0: a trace with a `Bundle start` line = a bundle cut off before its gates: finish it first,
          then go on with the contract, if there is one (SKILL.md "Finish an open bundle first")
          bundle contract {trace_path, scenario_ids}
          → validate trace_path exists AND every scenario_id ∈ trace Implementation Status
          → valid: SKIP global glob discovery (steps 1 + scan of 3) = contract IS the scope
          → mismatch: STOP with targeted-scope error (NEVER widen to recover)   (SKILL.md "Honor an explicit bundle contract")
  → File Map extraction: trace §3c Persisted files + §4 side effects (UPDATE/INSERT/DELETE);
     COMPACT scenarios (`> Compact trace` marker) contribute their `Files:` list instead
          → dedupe → File Map Checklist (the real completion list; tests ⊂ File Map)  (SKILL.md "Extract File Map")
  → prioritize (dependency order; integration-first: 200+ line existing files first) (SKILL.md "Prioritize scenarios")
  → bundle (target xlarge, cap xlarge, split if >xlarge) → show bundle + Contract and start;
     a handed-over bundle is not shown again (SKILL.md "Bundle scenarios", "Show the bundle, then start")
    ↓
Phase B (STV Work Execution) → record the starting commit as a `Bundle start` line in trace.md,
   and the File Map files that are already changed at that point
  → Skill(stv:work) with SAME targeted scope (SKILL.md "Phase B: STV Work Execution")
  gate chain (in order):
    File Map Completion Gate → Gap Detection → Quality Gates → Spec Re-verification → Finalize
    · File Map Completion Gate: compare the Checklist with everything changed since the
      `Bundle start` commit (edited, staged, committed, new untracked); for a file already changed at
      the start, open the diff. A file not in that list:
      change missing → implement it, re-run tests · already in place → note file:line ·
      trace wrong → take it out of the trace, reason in Trace Deviations (SKILL.md "File Map Completion Gate")
    · Gap Detection: re-read spec.md, check 5 gap types (assumption_injection, scope_creep,
      direction_drift, missing_core, over_engineering); 1 autonomous correction, else → Phase D (SKILL.md "Gap Detection Gate")
    · Quality Gates: test / build / lint (project-specific)                             (SKILL.md "Quality Gates")
    · Spec Re-verification: each spec acceptance criterion covered by test/§4/code else implement (SKILL.md "Spec Re-verification")
    · Finalize (environment-dependent): commit referencing scenarios; push/PR ONLY where host
      policy allows; unknown policy → commit local + report, never invent a push               (SKILL.md "Finalize (environment-dependent)")
    ↓
Phase C (Context Check) → harness signal >~70%: checkpoint + compact/resume;
    no signal: checkpoint trace after EVERY bundle, prefer bundle-boundary stop (SKILL.md "Phase C: Context Check")
    ↓
Phase D (Loop Decision) → loop back to A if no contract was handed over + more scenarios + clear + no blocker + budget OK;
    STOP+report if all complete / the handed-over bundle is done / unclear / a decision the gate leaves to the
    user / near context limit / milestone / 2nd gap correction failed (SKILL.md "Phase D: Loop Decision")
```

## 4. Artifacts & Side Effects

- Reads: `docs/*/trace.md` (Implementation Status, §3c, §4, compact `Files:` lists), `docs/{feature}/spec.md`.
- Writes: source/config files per File Map; `trace.md` Implementation Status updates (checkpoint) and the `Bundle start` line, removed when the bundle is finalized (SKILL.md "Phase B: STV Work Execution", "Phase C: Context Check").
- Emits: Work Bundle table + Contract (SKILL.md "Show the bundle, then start"); Auto-Decision Log for decisions made without asking (SKILL.md "Decisions During Execution"); Work Session Report on stop (SKILL.md "Phase D: Loop Decision").
- Git: local commit referencing trace scenarios by default; push/PR is conditional (see §5).

## 5. Error Paths & NEVER

- Scope-widening violation: rescanning the repo despite a valid bundle contract is a contract violation; mismatch → stop, never widen (SKILL.md "Honor an explicit bundle contract", "Do Not").
- Protected-branch push ban: pushing to protected/default branch without the host's ship gate is forbidden; unknown policy → commit local + report (SKILL.md "Finalize (environment-dependent)", "Do Not").
- "Test pass = done" bias: all tests GREEN but integration unwired/config stale — File Map Gate + Spec Re-verification catch it (SKILL.md "File Map Completion Gate", "Spec Re-verification").
- File Map as decoration: trace lists 5 files, only 3 modified — every File Map file (§3c/§4, or a compact scenario's `Files:`) is changed, already in place, or taken out of the trace with a reason (SKILL.md "File Map Completion Gate").
- Complexity avoidance: new util files created while 500-line core pipeline untouched — integration-first ordering; the wiring IS the feature (SKILL.md "Prioritize scenarios", "Do Not").
- NEVER (SKILL.md "Do Not"): start without trace.md; skip quality gates; skip gap detection (runs BEFORE quality gates); ignore context mgmt; skip logging autonomous decisions; >1 gap correction per bundle; declare complete while a File Map file is open; take a file out of the trace because the change is hard; edit a contract test to make it pass; stop to ask about a decision that can be undone; skip Spec Re-verification before commit; treat test coverage as spec coverage; widen beyond contract; push protected/default without ship gate.

## 6. Acceptance Checklist

- [ ] If a bundle contract was given, it was validated and honored (no global rescan; mismatch stopped).
- [ ] File Map extracted from trace §3c + §4 (compact scenarios: their `Files:` list) and every listed file is changed since the bundle start, already in place, or taken out of the trace with a reason.
- [ ] Gap Detection ran BEFORE quality gates; ≤1 autonomous correction, else escalated to Phase D.
- [ ] Quality gates (test/build/lint) all pass and Spec Re-verification ran before commit.
- [ ] Decisions that can be undone recorded in the Auto-Decision Log; ones that cannot, with no undoable route, escalated.
- [ ] Context checkpointed at bundle boundaries; trace Implementation Status updated.
- [ ] Finalize matched host policy — no push to protected/default branch without a ship gate.

## 7. Improvement Delta (2026-07-14)

- Explicit bundle-contract step 0 (SKILL.md "Honor an explicit bundle contract"): a valid `{trace_path, scenario_ids}` skips global trace rescan and IS the scope; scope mismatch stops with a targeted error instead of widening.
- Commit&Push → environment-dependent Finalize (SKILL.md "Finalize (environment-dependent)"): commit stays default, but push/PR now requires the host's ship gate; protected/default-branch push without it is forbidden; unknown policy → commit local + report.
- Context check made harness-aware (SKILL.md "Phase C: Context Check"): uses `/compact` only if the harness exposes context usage; with no signal, checkpoints at every bundle boundary rather than assuming a threshold tool exists.
- NEVER additions (SKILL.md "Do Not"): scope widening beyond the contract, and protected/default-branch push without the host ship gate.
