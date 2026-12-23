---
name: verify
description: "Use when a PR must be checked against its issue/spec before merge — 'check the PR', 'is it implemented per the issue', 'compare spec vs implementation', 'verify', 'validate'. Final 3D conformance gate (Completeness/Correctness/Coherence). Inputs: issue (URL or contents) + PR URL."
---

# STV: Verify

Conformance Gate that cross-checks the spec defined in a 'issue'(Jira, Linear, github issue) against actual code changes in a PR.

---

**Decision Gate:** read `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md` and follow it for every decision here — decide what can be undone and record it, ask about what cannot.

---

## Input

Verification needs two things:
- **Issue** — its URL or its full contents
- **PR** — its URL (e.g., `https://github.com/xxx/yyy/pull/123`)

Get them in this order:
1. Use what the calling skill or the conversation already gives.
2. Look up what is missing: the PR (`gh pr view [PR URL] --json url,title,body,headRefName,commits`; without a URL it takes the PR of the current branch), then the issue that the PR body, the branch name or the commits refer to.
3. Ask the user only for what is still missing. If the issue exists but cannot be opened, ask for its contents or for access to the tracker. When no user is available, give the verdict NOT_VERIFIED.

Do not start with only one of the two: there would be nothing to compare.

## Verification Procedure

### 1. Extract Spec from Issue

Read the issue and organize the following:
- **AS-IS**: Current state / problem definition
- **TO-BE**: Expected result / implementation goal
- **Implementation Spec**: Acceptance criteria, technical requirements, constraints

If AS-IS/TO-BE are not explicitly stated in the issue, infer them from the issue description, mark them as inferred in the report, and go on. Ask the user only when the issue allows two readings that would lead to different verdicts and nothing else settles which one is meant.

### 2. Extract Changes from PR

Read the PR diff via MCP, or with `gh pr diff <PR-URL>` / `gh pr view <PR-URL> --json files` when no MCP connector is available, and organize the following:
- **Changed file list** with a summary of changes per file
- **Core logic changes**: Newly added or modified business logic
- **Test changes**: Added/modified test cases

### 3. Determine Verification Dimensions

After extracting spec and PR data, determine which verification dimensions apply based on the artifacts available for this feature.

**Three Dimensions:**

| Dimension | What it Verifies | Required Artifacts |
|-----------|-----------------|-------------------|
| **Completeness** | Every task/requirement has corresponding code | Tasks or issue checklist |
| **Correctness** | Implementation matches the intent of the issue/spec, no gaps + scenario tests exist | Issue + PR (the scenario-test check also needs spec.md) |
| **Coherence** | Design decisions from spec/trace are reflected in code | Full STV artifacts (spec.md + trace.md + code) |

**Graceful Degradation:**

```
Available Artifacts → Dimensions Applied:
- Issue only (no spec/trace)     → Completeness + Correctness without the scenario-test check
- Issue + spec.md                → Completeness + Correctness
- Issue + spec.md + trace.md     → Completeness + Correctness + Coherence (full 3D)
```

The gap check always runs: a PR that drifts from the issue is the most severe finding, and the issue alone is enough to see it.

The verifier MUST:
1. Detect which artifacts exist (check for docs/{feature}/spec.md, docs/{feature}/trace.md)
2. Announce which dimensions will be applied
3. Apply only the appropriate dimensions

### 4. Gap Detection (Ouroboros Check)

This step contributes to the **Correctness** dimension and always runs.

**Before** comparing spec vs implementation, run the 5-type gap analysis. This catches directional problems that per-item checklists miss.

| Gap Type | What to Check |
|----------|--------------|
| `assumption_injection` | Does the PR add behavior/logic the issue never mentioned? (e.g., auth, caching, logging frameworks not in spec) |
| `scope_creep` | Does the PR implement features beyond the issue scope? (e.g., admin panel when only API was requested) |
| `direction_drift` | Is the overall architectural approach aligned with the issue's intent? (e.g., issue says "simple script" but PR builds a framework) |
| `missing_core` | Are ALL core deliverables from the issue actually present in the PR? |
| `over_engineering` | Is the abstraction level proportional to the problem? (e.g., DI container for a 3-endpoint CRUD) |

**For each gap found, report:**
```
- `[gap_type]`: [what was expected] → [what was implemented] → [correction needed]
```

### 5. Spec vs Implementation Comparison (3-Dimensional)

Apply the dimensions determined in Step 3. Report results per dimension.

#### Completeness Check (always applied)
- Every acceptance criterion from issue → has corresponding code change
- Every task checkbox → has implementation
- Count: N/M requirements covered
- **Scope**: Does the PR contain changes outside the issue scope?

#### Correctness Check (always applied)
- **Coverage**: Are all acceptance criteria from the issue spec implemented in the PR?
- **Accuracy**: Does the implementation match the intent of the issue and, if there is one, the spec? (No over-implementation or omissions?)
- **Scenario-level test coverage** (only if spec.md exists): Each spec scenario has at least one test
- Gap Detection results (from Step 4) feed into this dimension

#### Coherence Check (only if trace.md exists)
- Design decisions in spec.md Auto-Decisions section → reflected in code
- Architecture choices in trace.md Layer Flow → matches actual implementation structure
- Parameter transformation arrows in trace → verified in code
- If the trace has Section 0 (Client Surface): client leg reflected in the PR (UI event fires the request, response rendered) or the client↔API CDC boundary contract is validated — recorded-only boundaries do not pass Coherence
- Trade-offs documented in spec → honored in implementation

### 6. Verdict

- **PASS**: All items match, no gaps → ready to merge
- **NOT_VERIFIED**: The issue or the PR could not be read and nobody was there to supply it → name what was missing; no other verdict is given
- **PARTIAL**: Some omissions or mismatches → specify missing items, additional work required
- **GAP_DETECTED**: Implementation drifts from original intent → list gaps with correction instructions, rework required
- **FAIL**: Core spec not implemented or implementation direction misaligned → rework required

**Verdict priority**: `GAP_DETECTED` > `FAIL` > `PARTIAL` > `PASS`

#### Dimensional Assessment

Include per-dimension scores in the verdict:

```markdown
### Dimensional Assessment
| Dimension | Score | Notes |
|-----------|-------|-------|
| Completeness | pass/partial/fail | {N}/{M} requirements covered |
| Correctness | pass/partial/fail | {detail; "no spec.md, scenario tests not checked" if so} |
| Coherence | pass/partial/fail/N/A | {detail} |
```

A gap is more severe than a quality issue — wrong direction wastes all effort. If gaps AND quality issues exist, report `GAP_DETECTED` and include quality issues as secondary findings.

When mismatches are found, be specific: "X exists in the issue but is missing from the PR" or "Y was done in the PR but is not in the issue spec."

If a bug is suspected in a FAIL or PARTIAL verdict → suggest switching to the **stv:debug skill**.

### Report Format

```markdown
## STV Verify Report

### Issue: [issue key/title]
### PR: [PR URL]

### Gap Analysis
- **Gaps Found**: [None | List]
  - `[gap_type]`: [expected] → [actual] → [correction]
- **Intent Alignment**: [ALIGNED | DRIFTED | MISSING_CORE]
- **AS-IS / TO-BE**: [stated in the issue | inferred: ...]

### Dimensional Assessment
| Dimension | Score | Notes |
|-----------|-------|-------|
| Completeness | pass/partial/fail | {N}/{M} requirements covered |
| Correctness | pass/partial/fail | {detail; "no spec.md, scenario tests not checked" if so} |
| Coherence | pass/partial/fail/N/A | {detail} |

### Spec Coverage
| Spec Item | Status | Notes |
|-----------|--------|-------|
| [item] | pass/partial/fail | [detail] |

### Verdict: [PASS | PARTIAL | GAP_DETECTED | FAIL | NOT_VERIFIED]
### Action Required: [None | List of specific fixes]
```
