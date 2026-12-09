# Project intake and handoff template

[Portfolio home](../README.md) · [Workflow case study](../case-studies/ai-workflow-organization.md)

**Artifact status:** adapted in December 2026 from existing project-intake, task-system, and agent-handoff documents. This is a reusable template, not a completed customer project record.

## Intake

| Field | Question to resolve |
| --- | --- |
| Problem and context | What needs to change, for whom, and why now? |
| Outcome | What concrete result should exist when the work is complete? |
| Success criteria | What evidence will the reviewer use to accept it? |
| Scope | What work is included? What is explicitly excluded? |
| Existing assets | Which services, documents, or components can be reused? |
| Inputs | Which records, systems, and people provide authoritative information? |
| Constraints | What limits apply to time, budget, access, tools, or delivery? |
| Dependencies | What must happen first, and who can unblock it? |
| Assumptions and decisions | What is unknown? Who resolves it and by when? |
| First milestone | What is the smallest useful result that can be reviewed? |

## Task record

```yaml
id: TASK-EXAMPLE
title: Describe one bounded deliverable
project: Project reference
status: inbox
priority: medium
assigned_executor: unassigned
reviewer: unassigned
created: YYYY-MM-DD
updated: YYYY-MM-DD
depends_on: []
output_path: null
```

Allowed states: `inbox`, `active`, `waiting`, `review`, and `completed`.

When work enters `waiting`, record the blocker, who or what can resolve it, the next action, and the date. When a reviewer requests changes, return the task to `active` and record the requested revision.

## Handoff

1. **Requested action:** name one action and its boundaries.
2. **Context:** explain why it matters and link the authoritative project record.
3. **Inputs:** list the exact artifacts and any access dependencies.
4. **Expected output:** specify format, destination, and intended reader.
5. **Acceptance criteria:** list observable conditions for review.
6. **Open issues:** distinguish facts, assumptions, and decisions needed.
7. **Review record:** name the reviewer, date, decision, and follow-up tasks.

## Completion check

- The declared output exists and is accessible to the reviewer.
- Acceptance criteria have been checked and evidence recorded.
- Remaining limitations are visible.
- Required approval or review has occurred.
- Follow-up work has its own linked task.

For AI-assisted work, record which tool performed the task and what the human reviewed. An assigned role name is not proof that a person or autonomous service executed the work.
