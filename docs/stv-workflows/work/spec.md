# stv:work — Workflow Spec
> STV Spec (workflow reference) | Created: 2026-07-14 | Source: plugins/stv/skills/work/SKILL.md

## 1. Overview (Proposal)

work is STV Phase 3: take a `trace.md` and drive its scenarios to GREEN, then verify the implementation conforms to the trace document (SKILL.md intro). Two loops in sequence — Implementation Loop (write code that passes contract tests) then Trace Verify Loop (code matches the trace, 7+1-section criteria) — with the trace as source of truth throughout (SKILL.md "Phase 2: Implementation Loop (GREEN)", "Implementation Rules"). Every decision passes the Decision Gate in `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md` (SKILL.md "Decision Gate").

## 2. Trigger Contract — trace path + OPTIONAL scenario_ids (targeted execution)

Invoked with a trace path and OPTIONAL `scenario_ids` for targeted execution (SKILL.md description). Use when trace scenarios need implementation to GREEN plus trace-conformance verification. Context loading first: read trace.md (missing → guide user to `stv:trace`), read the referenced spec.md, resolve the scope, record the starting commit as a `Bundle start` line in trace.md, check that the tests of in-scope scenarios marked RED fail, set implementation order = scenario order in trace (dependencies first) (SKILL.md "Phase 1: Context Loading"). Scope resolution: if `scenario_ids` were provided (bundle contract from do-work / what-we-have-to-work), the scenario loop operates ONLY on those rows (`targetedRows[] → verifyQueue[]`); a provided id absent from the trace → STOP with a targeted-scope mismatch error; omitted → all unfinished scenarios in scope (SKILL.md "Resolve execution scope").

## 3. Workflow Trace

```
trace.md
  → scope resolution: scenario_ids → targetedRows[] → verifyQueue[]  (SKILL.md "Resolve execution scope")
        · provided id ∉ trace → STOP (targeted-scope mismatch, never widen)
        · omitted → all unfinished scenarios
    ↓
per-scenario GREEN loop (trace = source of truth; ONE scenario at a time) (SKILL.md "Phase 2: Implementation Loop (GREEN)", "Implementation Rules")
  for each scenario in scope:
    1. re-read scenario trace
    2. implement per trace's sections — FULL: §1–7 (+§0 if present), Layer Flow / Side Effects / Error Paths exactly;
       COMPACT (`> Compact trace` marker): Sections 1/2/6 + Layer Flow note + exactly its `Files:` list
    3. run contract tests for THIS scenario
    4. GREEN → next; RED → fix against trace, re-run
  · exact names/signatures from trace; add nothing not in trace (differ → update trace first)
  · GREEN scenario 1 → scenario 2 → …; previous breaks → fix immediately
  · primary gate = trace-driven Contract/Component tests (fast, stable, merge-blocking);
    E2E = secondary, minimal, deploy-only, non-blocking                     (SKILL.md "Test Portfolio Strategy")
    ↓
gap self-check (BEFORE trace verify) — re-read spec.md, list features, 5 gap types:  (SKILL.md "Gap Self-Check")
  assumption_injection · scope_creep · direction_drift · missing_core · over_engineering
  detected → log type+fix, 1 autonomous correction, persists → ask user, re-run affected tests
    ↓
7+1-section trace conformance verify (per in-scope scenario; COMPACT scenarios → Sections 1/2/6 + `Files:` list only) (SKILL.md "Trace Conformance Checklist")
  Section 0 Client Surface (if trace has one): UI event→request, UI.field→Request.field,
    Response.field→UI state, each §5 error → user-visible display, separate-repo client↔API = CDC
  §1 API Entry · §2 Input · §3 Layer Flow (Request→Command→Entity→table.col chain) ·
  §4 Side Effects · §5 Error Paths · §6 Output · §7 Observability
    ↓
mismatch protocol (fix trace OR fix code, NEVER diverge)                             (SKILL.md "Mismatch Handling Protocol", "Verify Loop")
  trace wrong (impl better) → update trace.md + tests → re-verify
  code wrong (trace right)  → fix code → re-run tests → re-verify
  neither spec, request nor code settles it → ask user;  ★ record in Trace Deviations; mark Verified only when GREEN + aligned
    ↓
File Map verification (after scenario verify loop)                                   (SKILL.md "File Map Verification")
  extract file paths from §3c Persisted files + §4 Side Effects — for COMPACT scenarios, from their `Files:` list — (in-scope scenarios only — scenario_ids if provided, else all)
  → compare with everything changed since the `Bundle start` commit (edited, staged, committed, new untracked); for a file already changed at the start, open the diff
  → file not in that list: change missing → implement, re-run · already in place → note file:line ·
    trace wrong → take it out of the trace, reason in Trace Deviations
  ★ tests ⊂ spec; File Map = full modification surface
    ↓
completion report (§4)
```

Artifact Backtrack protocol — going back is not failure (SKILL.md "Actions, Not Phases — Artifact Backtrack Protocol"). Always fix upstream first: **spec → trace → code**. Spec assumption/architecture wrong → backtrack to SPEC (re-invoke `stv:spec` update or Update-vs-New tree); trace section wrong / new scenario → backtrack to TRACE (update in-place + Delta Protocol). Record every backtrack in Trace Deviations; re-run affected contract tests; never silently diverge.

## 4. Artifacts & Side Effects

- Code driven to GREEN against trace-driven contract tests (primary gate) (SKILL.md "Test Portfolio Strategy").
- `trace.md` Implementation Status updated — 5-column table `Scenario | Trace | Tests | Verify | Status` (done/GREEN/Verified/Complete); the `Bundle start` line is written at the start and removed at the end (by do-work when it called this skill) (SKILL.md "trace.md Update").
- `trace.md` Trace Deviations section: every mismatch fix + backtrack, with reason and what changed ("None" if empty) (SKILL.md "Mismatch Handling Protocol", "trace.md Update", "Backtrack Rules").
- Verified At line + user report: `{N}/{N}` GREEN, Scope (all | targeted: scenario_ids), `{N}/{N}` Trace Verified, deviations count, test results, files modified, File Map coverage (SKILL.md "trace.md Update", "Report to user").

## 5. Error Paths & NEVER

- Targeted-scope mismatch: a provided `scenario_id` not in the trace → STOP, do not widen to recover (SKILL.md "Resolve execution scope").
- Gap ignored: gap correction takes priority over all other fixes; runs BEFORE trace verify (SKILL.md "Gap Self-Check", "NEVER").
- Trace/code out of sync: mismatch must resolve to trace-update OR code-fix; recorded in Trace Deviations (SKILL.md "Mismatch Handling Protocol", "Backtrack Rules").
- File Map decoration: trace lists a file, no change since the bundle start → not complete until the change is made, shown to be already in place, or the file is taken out of the trace with a reason (SKILL.md "File Map Verification").
- NEVER (SKILL.md "NEVER"): add features not in trace as "improvements"; modify tests to force GREEN (fix impl instead); declare complete without verify; ignore mismatches; leave trace and code out of sync; skip gap self-check before trace verify; ignore detected gaps; declare complete while a File Map file is open; treat test coverage as spec coverage; **execute scenarios outside the provided `scenario_ids` scope (scope widening)**; **mark Status=Complete while Verify ≠ 'Verified'**.

## 6. Acceptance Checklist

- [ ] Trace + referenced spec read; contract tests of in-scope scenarios marked RED confirmed failing before implementation (SKILL.md "Phase 1: Context Loading").
- [ ] Scope resolved: if `scenario_ids` given, loop + verify operate ONLY on targetedRows; missing id stopped (SKILL.md "Resolve execution scope", "Verify Loop").
- [ ] Each in-scope scenario driven GREEN one at a time, trace as source of truth (SKILL.md "Phase 2: Implementation Loop (GREEN)", "Implementation Rules").
- [ ] Gap self-check (5 types) ran BEFORE trace verify; ≤1 autonomous correction else escalated (SKILL.md "Gap Self-Check").
- [ ] Conformance passed — 7+1 sections for FULL scenarios (incl. Section 0 Client Surface where present); Sections 1/2/6 + `Files:` for COMPACT scenarios (SKILL.md "Trace Conformance Checklist").
- [ ] Every mismatch resolved via protocol and logged in Trace Deviations — trace and code synchronized (SKILL.md "Mismatch Handling Protocol", "Verify Loop").
- [ ] File Map: every in-scope §3c/§4 file — or compact scenario `Files:` entry — is changed since the bundle start, already in place, or taken out of the trace with a reason (SKILL.md "File Map Verification").
- [ ] Status=Complete set only when Verify='Verified' for all in-scope scenarios (SKILL.md "NEVER").

## 7. Improvement Delta (2026-07-14)

- Scope resolution step added (SKILL.md "Resolve execution scope"): a provided `{scenario_ids}` bundle contract narrows the scenario loop to `targetedRows[] → verifyQueue[]`; a scenario_id absent from the trace stops with a targeted-scope mismatch instead of widening.
- Loop and verify operate in-scope only (SKILL.md "Phase 2: Implementation Loop (GREEN)", "Verify Loop"): both the GREEN loop and the Verify Loop iterate the resolved scope, not all scenarios; report states Scope (all | targeted) (SKILL.md "Report to user").
- Section 0 Client Surface conformance block added (SKILL.md "Trace Conformance Checklist"): verifies UI event→request wiring, UI↔Request/Response field transforms, per-error user-visible display, and separate-repo client↔API as a CDC boundary.
- NEVER additions (SKILL.md "NEVER"): executing scenarios outside the provided `scenario_ids` (scope widening), and marking Status=Complete while Verify is not 'Verified'.
