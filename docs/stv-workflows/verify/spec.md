# stv:verify — Workflow Spec

> STV Spec (workflow reference) | Created: 2026-07-14 | Source: plugins/stv/skills/verify/SKILL.md

## 1. Overview (Proposal)

A PR can compile, pass CI, and still not do what its issue asked — or quietly do more. verify is the
**final Conformance Gate before merge** (SKILL.md intro): it cross-checks the spec carried by an issue
(Jira/Linear/GitHub) against the actual code changes in a PR using **3-dimensional verification —
Completeness, Correctness, Coherence** (SKILL.md "3. Determine Verification Dimensions"). It is a read-only judgment skill: it extracts,
compares, and issues a verdict; it never mutates code. Every decision routes through the
Decision Gate (SKILL.md "Decision Gate").

## 2. Trigger Contract — both inputs needed

**Use when** (SKILL.md description): a PR must be checked against its issue/spec before merge.

**Both inputs needed (SKILL.md "Input"):**
- **Issue** — URL or full contents.
- **PR URL** — e.g. `https://github.com/xxx/yyy/pull/123`.

Taken from the calling skill or the conversation first, then looked up (the current branch's PR, the
issue it refers to), and asked for only if still missing. Verification does not start on one of the two. Handoff out: FAIL/PARTIAL verdict with a
suspected bug → suggest switching to **stv:debug** (SKILL.md "6. Verdict").

## 3. Workflow Trace

```
issue (URL or contents)
  → Step 1 Extract Spec: AS-IS / TO-BE / Implementation Spec (SKILL.md "1. Extract Spec from Issue")
        · AS-IS/TO-BE not explicit → infer, mark as inferred in the report; ask only when two
          readings would lead to different verdicts
  → Step 2 Extract Changes from PR: diff via MCP, or gh pr diff / gh pr view --json files fallback (SKILL.md "2. Extract Changes from PR")
        → changed files + summary, core logic changes, test changes
  → Step 3 Determine Dimensions — Graceful Degradation by available artifacts (SKILL.md "3. Determine Verification Dimensions"):
        issue only → Completeness + Correctness without the scenario-test check;
        + spec.md → that check too; + trace.md → + Coherence (3D)
        · detect artifacts, announce dimensions, apply only those
  → Step 4 Gap Detection (Ouroboros, feeds Correctness, always runs) — 5 types (SKILL.md "4. Gap Detection"):
        assumption_injection · scope_creep · direction_drift · missing_core · over_engineering
  → Step 5 Spec vs Implementation comparison, per applicable dimension (SKILL.md "5. Spec vs Implementation Comparison")
  → Step 6 Verdict, priority GAP_DETECTED > FAIL > PARTIAL > PASS (SKILL.md "6. Verdict")
  → Report (STV Verify Report template, SKILL.md "Report Format")
```

- **Graceful Degradation (SKILL.md "3. Determine Verification Dimensions"):** dimensions scale to artifacts present — never claim
  Coherence without trace.md or scenario-test coverage without spec.md; announce the applied set before comparing.
- **Gap severity (SKILL.md "Dimensional Assessment"):** a gap (wrong direction) outranks a quality issue; when both exist,
  report `GAP_DETECTED` and demote quality issues to secondary findings.

## 4. Artifacts & Side Effects

- **Report only, no file mutation.** Output is the STV Verify Report (SKILL.md "Report Format"): Issue/PR
  header, Gap Analysis, Dimensional Assessment table, Spec Coverage table, Verdict, Action Required.
- Dimensional Assessment uses the fixed 3-row schema Completeness/Correctness/Coherence with
  pass/partial/fail scores, N/A for Coherence without trace.md (SKILL.md "Dimensional Assessment", "Report Format").
- Read-side inputs: the issue, the PR diff, and (when present) `docs/{feature}/spec.md` +
  `docs/{feature}/trace.md` for artifact detection (SKILL.md "3. Determine Verification Dimensions").

## 5. Error Paths & NEVER

- **Both inputs or no run** — an issue or PR URL still missing after lookup and question stops it (SKILL.md "Input").
- **NEVER assert a check without its artifact** — Coherence only if trace.md exists; inside Correctness,
  the scenario-test check only if spec.md exists (SKILL.md "3. Determine Verification Dimensions", "Correctness Check", "Coherence Check").
- **NEVER silently substitute AS-IS/TO-BE** — when inferred, the report says so (SKILL.md "1. Extract Spec from Issue").
- **Specificity mandatory (SKILL.md "Dimensional Assessment"):** mismatches state exactly "X in issue, missing from PR" or
  "Y in PR, not in issue spec" — never a bare verdict.
- **Gap before checklist (SKILL.md "4. Gap Detection"):** run the 5-type gap analysis *before* per-item comparison;
  per-item checklists miss directional drift.

## 6. Acceptance Checklist

- [ ] Both inputs obtained (issue URL/contents + PR URL) from caller, lookup, or question; no run on one of them.
- [ ] Spec extracted as AS-IS / TO-BE / Implementation Spec; inferred fields marked as inferred.
- [ ] PR changes extracted via MCP or gh fallback (diff + files + tests).
- [ ] Available artifacts detected; applied dimension set announced before comparison.
- [ ] 5-type Gap Detection run before spec-vs-impl comparison; each gap reported expected→actual→correction.
- [ ] Comparison applied per active dimension only; Dimensional Assessment table filled (Coherence N/A without trace.md).
- [ ] Verdict assigned by priority GAP_DETECTED > FAIL > PARTIAL > PASS; mismatches stated specifically.
- [ ] FAIL/PARTIAL with suspected bug → stv:debug handoff suggested; no code/files mutated.

## 7. Improvement Delta (2026-07-14)

- **Description made trigger-based** (SKILL.md description) — rewritten from "Triggers on …" to "Use when a PR
  must be checked against its issue/spec before merge …", aligning with the WHEN+ARGS description
  convention and surfacing the required inputs.
- **gh CLI fallback for PR diff added** (SKILL.md "2. Extract Changes from PR") — `gh pr diff <PR-URL>` / `gh pr view <PR-URL>
  --json files` when no MCP connector is available, so the gate is no longer MCP-dependent.
