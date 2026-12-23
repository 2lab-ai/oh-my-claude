# Decision Gate — Decide or Ask

## Core Principle

**Decide what can be undone. Ask about what cannot.**

A decision that can be undone costs, at worst, the edit that undoes it; a question stops the work until the user answers. The number of lines does not settle who decides: one line can delete stored data, and five hundred lines on a branch come back with one revert.

## Who Decides

**Ask the user when the decision cannot be undone cheaply:**

- It deletes, rewrites or changes the meaning of stored data that is already in use, including how long that data is kept.
- It spends or moves money.
- It changes permissions, security or secrets.
- People outside will see or rely on it once it is out: a message sent, a public release or production deploy, a published API or wire contract that others already use.

**Also ask when the intent is unclear** and neither the request, the code nor the earlier conversation settles it. That is a question about what the user wants, not a request for permission.

**Decide everything else, do it, and write it down:** names, file layout, styling, error text, internal interfaces, library choice, a schema on a branch that nobody runs yet.

## Decision Algorithm

```
for each decision:
  1. Is the user's intent unclear, with nothing in the request, the code
     or the earlier conversation that settles it?
       yes → ask what the user wants

  2. Does it fall under one of the four "cannot be undone cheaply" cases?
       no  → decide, do it, record it
       yes → money, permissions, security, secrets, a message sent,
             a public release or production deploy:
               ask the user before acting
             stored data in use, or a contract others already use:
               look for a route that leaves the old one intact
               (a new column beside the old one, the old endpoint kept)
               found     → take that route, record it. Releasing it, or running
                           it against the data in use, is still asked
               not found → ask the user before acting
```

**When no user is available** (an unattended run), an irreversible decision goes to the `trinity` consult skill if the environment provides one. If it does not, stop before that step and report the open decision. It is never taken silently.

## Recording a Decision

Write each decision you made yourself in the Auto-Decisions section of spec.md or trace.md, and list them in the closing report, so the user can overturn one without searching for it:

```markdown
### Auto-Decision: [Decision Title]
- **Decision**: [Selected option]
- **Rationale**: [Why this was decided]
- **How to undo**: [What to change to reverse it later]
```

## What a Question Contains

1. **Why it is asked** — which of the four cases applies, or what is unclear about the intent
2. **Current state** — code or design snippets
3. **Specific action for each option** — which files, what changes, what cannot be undone afterwards
4. **Trade-offs** — pros, cons, risks
5. **Recommendation** — why this direction is preferred

## Sizing Table

Size is the expected code change (added + deleted lines). It is used for two things: splitting work (one bundle or issue, several, or stop and split) and deciding how much review the work gets. It does not decide who decides.

| Tier   | Lines  | Typical shape                              |
|--------|--------|--------------------------------------------|
| tiny   | ~5     | Config values, constants, string literals   |
| small  | ~20    | One function, one file, local refactor      |
| medium | ~50    | Multiple files, interface changes           |
| large  | ~100   | Cross-cutting concerns, schema migrations   |
| xlarge | ~500   | Architecture shift, framework replacement   |

Work above xlarge is split before it starts.

## Do Not

- Ask for permission to do something that can be undone
- Ask without naming what cannot be undone or what is unclear
- Take an irreversible decision without an answer
- Leave a decision you made yourself unrecorded
- Use line count to settle who decides
