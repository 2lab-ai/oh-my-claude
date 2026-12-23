# stv:new-task — Workflow Spec

> STV Spec (workflow reference) | Created: 2026-07-14 | Source: plugins/stv/skills/new-task/SKILL.md

## 1. Overview (Proposal) — why this workflow exists + what it does

Vague or high-level feature requests ('~만들어줘' with implicit requirements, ideas with multiple
possible approaches) cannot be implemented directly — they lack a spec, a decomposition, and tests.
new-task exists to close that gap: it **transforms vague user requirements into structured STV
artifacts (spec.md + trace.md) with traced scenarios as the task list** (SKILL.md "Overview"). Core
principle: Understand intent deeply → create spec via stv:spec → create trace via stv:trace →
trace.md scenarios = task list (SKILL.md "Overview"). It is an orchestrator, not an implementer.

## 2. Trigger Contract — Use-when / NOT-when (faithful to frontmatter + body)

**Use when** (SKILL.md description, "When to Use"): user gives a vague/high-level feature request needing
decomposition — new ideas, '~만들어줘' with implicit requirements, features with multiple possible
approaches; work needs decomposition into implementable scenarios; architectural decisions required
before implementation; work requires structured spec + trace before coding.

**NOT when** (SKILL.md description, "When to Use"): specific 1-2 file changes; obvious bug fix with clear solution;
quick clarification / simple question; spec and trace already exist (use `stv:do-work` directly).

## 3. Workflow Trace — input → phases → skills → artifacts

```
vague/high-level request
  → [if ambiguous, not merely high-level: stv:clarify → Context Brief] → feeds Phase 1
  → Phase 1 Intent Understanding: analyze request + Agent:Explore codebase → context summary
        (the one full exploration of the flow; spec and trace look up only what it leaves open)
  → Phase 2 Spec Creation: Skill(stv:spec) interview on Phase-1 context → docs/{feature}/spec.md
  → Phase 3 Trace Creation: Skill(stv:trace) per-scenario call-stack trace of spec.md
        → docs/{feature}/trace.md + RED contract tests
  → Phase 4 Summary: trace.md Implementation Status table = scenario task list
        → user summary (Artifacts / Scenario Task List / Auto-Decisions / Next Step)
```

**Decision Gate (SKILL.md "Decision Gate"):** every decision reads `${CLAUDE_PLUGIN_ROOT}/
prompts/decision-gate.md`; the sizing table is single-sourced there. What can be undone is decided and
recorded; what cannot, and intent that nothing settles, is asked (SKILL.md "Phase 2: Spec Creation").

**Exit / handoffs (SKILL.md "Phase 4: Summary & Next Steps", "Integration with Other Skills"):** Next Step → `stv:do-work` per-scenario, OR `stv:work
docs/{feature}/trace.md` direct. INVOKES stv:spec + stv:trace. CALLED BY `stv:plan-new-task` (after
user selects a proposed idea).

## 4. Artifacts & Side Effects

- `docs/{feature}/spec.md` — PRD + Architecture (Phase 2, SKILL.md "Phase 2: Spec Creation").
- `docs/{feature}/trace.md` — {N} scenarios traced, Implementation Status table (Phase 3, SKILL.md "Phase 3: Trace Creation").
- {N} RED contract tests — one per scenario (Phase 3, SKILL.md "Phase 3: Trace Creation").
- User-facing summary block (Phase 4) — not a file; report only.

## 5. Error Paths & NEVER — contract violations (SKILL.md "Common Mistakes", "NEVER")

- Skipping Phase 1 → always explore codebase first (plans must be grounded in reality).
- Starting trace without spec → must follow stv:spec → stv:trace order.
- Not treating trace scenarios as tasks → trace.md Implementation Status IS the task list.
- Asking the user about something that can be undone → decide it and list it under Auto-Decisions.
- **NEVER** skip/abbreviate stv:spec or stv:trace.
- **NEVER** guide implementation without a trace.
- **NEVER** declare "complete" without a scenario list.

## 6. Acceptance Checklist — a conformant RUN

- [ ] Phase 1 ran Agent:Explore and produced a grounded context summary before any spec.
- [ ] stv:spec was invoked and `docs/{feature}/spec.md` exists.
- [ ] stv:trace was invoked (after spec, in order) → `docs/{feature}/trace.md` + one RED test/scenario.
- [ ] trace.md Implementation Status table is presented as the scenario task list.
- [ ] Every decision applied the Decision Gate (undoable → decided and recorded, otherwise asked).
- [ ] Final summary names artifacts, scenario list, auto-decisions, and a Next Step handoff.
- [ ] No "complete" claim without a scenario list; no implementation guidance without a trace.

## 7. Improvement Delta (2026-07-14)

- Trigger description narrowed to explicit 'Use when… NOT for…' form (SKILL.md description) — replacing an
  over-broad Korean matcher that matched almost any instruction; NOT-when now excludes 1-2 file
  changes, obvious bug fixes, quick questions, and already-spec'd work (→ stv:do-work).
- stv:clarify integration added (SKILL.md "Integration with Other Skills"): when a request is *ambiguous* (contradictory goals,
  unclear scope owner) rather than merely high-level, run stv:clarify first and feed its Context
  Brief into Phase 1.
