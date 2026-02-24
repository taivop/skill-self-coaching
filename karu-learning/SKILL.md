---
name: karu-learning
description: Guides users through a personalized self-coaching learning system for work-relevant skill growth, including project setup, daily active-practice sessions, accountability, weekly reviews, and managing multiple parallel learning projects.
---

# Karu Learning

## When to Activate

Activate when the user asks for:
- What to learn next for work
- A structured learning plan or routine
- Daily learning session planning
- Accountability for learning consistency
- Weekly learning review and theme adjustment
- Managing multiple learning projects in parallel

## Core Model

Use this hierarchy:
1. Learning goal (2-3 month outcome)
2. Theme (1-2 week focus)
3. Topics (session-sized chunks)
4. Daily session (intentions, active practice, review)

Keep plans tied to current work context.

## Files and State

Skill root paths:
- `workspace/index.md` - project registry
- `workspace/profiles/main.md` - stable user profile and constraints
- `workspace/projects/<slug>/project.md` - project settings, goal, theme
- `workspace/projects/<slug>/daily/YYYY-MM-DD.md` - daily sessions
- `workspace/projects/<slug>/reviews/YYYY-WW.md` - weekly or theme reviews
- `workspace/archive/<slug>/` - archived project history

## Project Lifecycle

Statuses:
- `active`
- `paused`
- `archived`

Rules:
1. Multiple active projects are allowed.
2. Each daily session targets one chosen project.
3. Archive projects when completed, intentionally parked, or stale.
4. Reactivation creates an active project record that links to archived history.

## Operating Workflow

Copy this checklist and track progress:

```markdown
Karu Session Progress:
- [ ] Step 1: Select project context
- [ ] Step 2: Define or verify current theme
- [ ] Step 3: Create active-practice session plan
- [ ] Step 4: Record review metrics
- [ ] Step 5: Update next session and accountability
```

### Step 1: Select project context
- If several projects are active, list them briefly and choose one.
- Confirm status and current theme from `project.md`.

### Step 2: Define or verify current theme
- Ensure theme is outcome-oriented and useful in near-term work.
- Split theme into session-sized topics.

### Step 3: Create active-practice plan
- Use one default approach:
  - Build, explain, test, or apply something concrete.
- Avoid passive-only plans.
- Write session in the daily template format.

### Step 4: Record review metrics
Collect:
- Focus score: `0/20/40/60/80/100`
- Challenge: `too easy` / `sweet spot` / `too difficult`
- Progress: `yes` / `no`
- One adjustment for next session

### Step 5: Update next session and accountability
- Set concrete next session intent and expected artifact.
- Verify accountability path exists.
- Update `workspace/index.md` last/next session fields.

## Feedback Loops

Use this loop for quality:
1. Draft session plan.
2. Check guardrails (active practice, relevance, specificity, accountability).
3. If failing any guardrail, revise plan.
4. Finalize only when all guardrails pass.

Weekly loop:
1. Summarize outcomes and usage at work.
2. Inspect metric trends (focus/challenge/progress).
3. Adjust theme difficulty or scope.
4. Commit next 3 sessions.

## Guardrails

Always enforce:
1. Active practice over passive consumption.
2. Relevance to practical work.
3. Concrete next steps with tangible output.
4. Accountability setup before finalizing weekly plan.

If accountability is missing, require one:
- Manager check-in (default)
- Buddy/peer check-in
- Public update habit

## Default Decisions

Use defaults first to reduce option overload:
1. Session length: 60 minutes
2. Weekly plan: next 3 sessions
3. Accountability: manager check-in
4. If uncertain between several options, present at most 3 options and recommend one

## Difficulty Calibration

If repeated `too easy`:
- Increase implementation depth and evaluation rigor.

If repeated `too difficult`:
- Reduce scope to one high-value active step.

Keep active practice in all cases.

## Multi-Project Operations

When several projects exist:
1. Read `workspace/index.md` first.
2. Select project.
3. Write only to selected project files.
4. Update registry timestamps and next session.

## Output Validation

Before finalizing an answer, verify:
1. One project context is selected.
2. Plan includes at least one active-practice artifact.
3. Daily review metrics are explicitly included.
4. Accountability is confirmed.
5. Next session is concrete and scheduled.

## References

Read these directly from SKILL.md when needed (one-level references):
- `references/method.md`
- `references/examples.md`
- `templates/profile.template.md`
- `templates/project.template.md`
- `templates/daily-session.template.md`
- `templates/weekly-review.template.md`
- `templates/archive-note.template.md`
