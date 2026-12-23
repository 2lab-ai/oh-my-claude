---
name: spec
description: "Use when requirements and architecture need explicit definition before tracing — a new feature interview, or updating an existing spec.md (Update vs New). STV Phase 1: Proposal (WHY) -> Explore First (mandatory unknowns map) -> interview -> docs/{feature}/spec.md."
---

# STV Spec — Feature Spec Interview

> STV Phase 1: Feature interview → `docs/{feature}/spec.md`
> PRD (what to build) + Architecture (how to build) confirmed in a single pass.

---

**Decision Gate:** read `${CLAUDE_PLUGIN_ROOT}/prompts/decision-gate.md` and follow it for every decision here — decide what can be undone and record it, ask about what cannot.

---

## Step 0: Proposal — "Why are we doing this?"

Before diving into the spec interview, establish the WHY briefly. This prevents direction drift on complex features.

**Output a brief Proposal block (inline, not a separate file):**

```markdown
### Proposal
- **Why**: {1-2 sentences — the problem or opportunity that motivates this change}
- **What Changes**: {bullet list of what will be different}
- **Capabilities**: {new or modified capabilities this enables}
- **Impact**: {affected code areas, APIs, dependencies. BREAKING changes flagged}
```

**Rules:**
- If the user already provided a clear WHY → extract it, write it down, move on
- If WHY is unclear or absent → ask ONE question: "What problem does this solve, or what opportunity does this create?"
- Proposal is embedded in spec.md Section 1 (Overview), not a separate artifact
- Keep the proposal to a few lines. If the WHY does not fit there, the problem isn't understood yet → suggest `stv:explore` first

---

## Step 0.5: Explore First (MANDATORY)

**Before any interview question is asked, explore.** An interview run on an unexplored territory asks the user things the code already answers and misses the questions that matter. Exploration is not preparation for the spec — it is the first act of the spec.

1. **Start from what is already explored** — if the caller hands over exploration results (the Phase 1 summary of `stv:new-task`, a Context Brief from `stv:clarify`), put them on the map first and explore only what they leave open.
2. **Adopt the explore stance** — run `stv:explore` (read-only investigation) on what the map still leaves open for this feature. If the harness also provides a quadrant-walk unknowns skill (e.g. an `explore-unknowns` skill), use it to structure the output; otherwise structure it yourself as the unknowns map below.
3. **Produce an unknowns map** before Step 1-1:
   - **Known knowns** — what the territory already settles (cite files): existing patterns, conventions, prior art, half-built attempts.
   - **Known unknowns** — the questions that must be answered. Each becomes an interview candidate ONLY if the codebase cannot answer it (Decision Gate still applies).
   - **Unknown knowns** — tacit context to extract from the user via concrete artifacts (options to react to), not open questions.
   - **Unknown unknowns** — landmines in the code the feature will touch: silent traps, unwritten conventions, reverted prior attempts.
4. **Interview from the map.** Every question asked in Step 1-1/1-2 must trace to a known-unknown (or an unknown-known probe) on the map. Never ask what the map already closed. The map's settled ground goes into spec.md: files, patterns and landmines into 5.5 Integration Points, choices into Auto-Decisions.

**Sizing:** the map always carries all four quadrants. Trivial features (single file, clear pattern) may compress each quadrant to a line — including explicit `none` or `closed by {file}` entries — while anything larger gets the full walk. Depth shrinks; quadrants never disappear. Skipping the map entirely is not an option.

---

## Step 1-0: Input Analysis

1. **Interpret argument**:
   - File path → read and analyze
   - Feature name/description → use as starting point
   - Existing spec found → **update mode** (see Update vs New below)

2. **Fill the gaps in the unknowns map** — look up (Agent:Explore) only what the argument raises and the Step 0.5 map does not cover yet:
   - Related existing code, patterns and conventions the map does not name
   - Areas affected by this feature that the map does not list
   - Fold new findings into the unknowns map (new landmines, newly settled ground)

### Update vs New Decision Tree

When an existing spec is detected, decide whether to UPDATE or create NEW:

```
Is the intent the same problem/goal?
├── YES → Is the scope still manageable?
│   ├── YES → UPDATE existing spec
│   └── NO (scope explosion) → NEW spec (link to original)
└── NO (intent changed) → NEW spec
    └── Can original spec be independently "completed"?
        ├── YES → Complete original, then NEW
        └── NO → Deprecate original, start NEW
```

**UPDATE mode**: Modify existing spec.md in-place. Record changes in a `## Delta Log` section.
**NEW mode**: Create a new `docs/{feature-v2}/spec.md`. Reference the original.

## Step 1-1: Business Interview — "What are we building?"

**Interview via AskUserQuestion.** Apply the decision gate:
- **Intent is open** (neither the request, the code nor the conversation says what the user wants), or the choice **cannot be undone cheaply** → ask
- **Everything else** → decide and record in spec without asking

Bundle 2-4 related questions into a single AskUserQuestion:

**Must cover:**
- User stories / core scenarios
- Acceptance Criteria
- Scope boundaries (In-Scope / Out-of-Scope)
- Non-functional requirements (performance, security, scalability)

**Decision Gate applied:**
- Clear patterns from existing code → autonomous decision + record in spec
- Business rules and user experience that neither the request nor the code settles → ask the user: only they know what they want

## Step 1-2: Architecture Interview — "How are we building it?"

**Must cover:**
- Layer structure (Controller → Handler → Service → DB)
- Client surface: which screens/components call which endpoints, and what renders from each response (or N/A)
- DB schema / Entity design
- API endpoint list + HTTP methods
- Integration points with existing code
- Error handling strategy
- Authentication/authorization model

**Decision Gate applied:**
- Following existing architecture patterns, including the existing auth pattern → decide
- New patterns, libraries, internal interfaces, a schema nobody runs yet → decide and record the rationale
- Changing stored data in use, how money moves, a published contract others already use, or who may access what → ask

### Interview Guidelines

**DO:**
- Bundle 2-4 questions into a single AskUserQuestion to minimize question count
- Ask specific questions based on codebase exploration results (include file names, function names)
- Provide a recommendation for each question (so user can just say "OK")
- Record autonomous decisions in the `### Auto-Decisions` section

**DON'T:**
- Ask things that can be answered from the codebase
- Ask more than 5 questions at once
- Ask Yes/No questions — present options instead

## Step 1-3: Spec Writing

After interview is complete (user confirmed or all dimensions covered):

### Output: `docs/{feature-name}/spec.md`

```markdown
# {Feature Name} — Spec

> STV Spec | Created: {date}

## 1. Overview

### Proposal
- **Why**: {1-2 sentences — the problem or opportunity}
- **What Changes**: {bullet list}
- **Capabilities**: {new/modified capabilities}
- **Impact**: {affected areas, BREAKING if applicable}

{1-2 paragraphs expanding on the above}

## 2. User Stories
- As a {actor}, I want {action}, so that {outcome}
- ...

## 3. Acceptance Criteria
- [ ] {criterion 1}
- [ ] {criterion 2}
- ...

## 4. Scope
### In-Scope
- ...
### Out-of-Scope
- ...

## 5. Architecture

### 5.1 Layer Structure
{Client/UI surface (if any) → Controller → Handler → Service → DB flow overview — name the full round trip, including how the response returns to the client}

### 5.2 Client Surface
{If the feature has a UI/client: entry screens/components, the user actions that fire each API call, and what renders from each response. If the client lives in a separate repo, note it as a CDC boundary. Write `N/A (no client surface)` for pure-backend features.}

### 5.3 API Endpoints
| Method | Path | Handler | Request schema | Response schema | Description |
|--------|------|---------|----------------|-----------------|-------------|
| POST | /api/... | ...Create | {CreateReq} | {CreateResp} | ... |
| GET | /api/... | ...List | N/A | {ListResp} | ... |
| ... | ... | ... | ... | ... | ... |

Request/response schema per endpoint is REQUIRED here (or explicit `N/A` for endpoints with no body) — the trace's Section 2/6 derive from it.

### 5.4 DB Schema
{table/column/FK/index level — the depth the Phase 1 checklist demands; write explicit `N/A (no persistence)` if the feature has none}

### 5.5 Integration Points
{Connection points with existing systems, plus what exploration found: file paths, patterns to follow, landmines. `stv:trace` starts from this list.}

## 6. Non-Functional Requirements
- Performance: ...
- Security: ...
- Scalability: ...

## 7. Auto-Decisions
{Decisions made without asking, via the decision gate}

| Decision | Rationale | How to undo |
|----------|-----------|-------------|
| ... | ... | ... |

## 8. Open Questions
{Remaining unresolved items. "None" if empty}

## 9. Delta Log
{Change history when spec is updated. Empty on initial creation.}

## 10. Next Step
→ Proceed with Vertical Trace via `stv:trace`
```

## Phase 1 Checklist

- [ ] User stories and acceptance criteria written per scenario
- [ ] Scope IN/OUT boundaries are clear
- [ ] DB schema defined at table/column/FK/index level
- [ ] API endpoints defined with method, path, request/response schema
- [ ] Client surface defined (screens/actions → endpoints → rendered response) or explicitly N/A
- [ ] Every decision that cannot be undone cheaply (stored data in use, money, permissions or security, what outsiders rely on) has the user's approval, or in an unattended run the answer the decision gate prescribes

## Actions, Not Phases

STV phases (spec → trace → work) are NOT a one-way waterfall. Going back is normal and expected.

**When to return to spec from later phases:**
- During `stv:trace`: discovered a missing scenario or ambiguous requirement → update spec
- During `stv:work`: implementation reveals a spec assumption was wrong → update spec
- After `stv:verify`: gap detected that traces back to a spec error → update spec

**How to return:**
1. Re-invoke `stv:spec` with the existing spec path
2. Update vs New decision tree applies
3. Delta Log records what changed and why
4. Downstream artifacts (trace.md, tests) are flagged for re-verification

**This is not failure. This is the Feedback Loop invariant in action.**

## Completion

1. Save spec.md to `docs/{feature-name}/spec.md`
2. Present spec summary + next step guidance to user
3. If Proposal WHY is weak or missing → warn user before proceeding
4. **Next skill guidance**: `Skill(skill="stv:trace")` or guide user to use `stv:trace docs/{feature-name}/spec.md`
