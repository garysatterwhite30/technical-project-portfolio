# AI workflow organization — intake to verified completion

[Portfolio home](../README.md)

**August 2026–present · Independent project · Workflow design and operating rules**

## My role

I designed the workspace structure for intake, tasks, decisions, research, standard operating procedures, logs, and AI-agent handoffs. I defined the agents' operating boundaries and retained product, financial, and legal decisions requiring my review. Claude and ChatGPT helped with implementation, analysis, and drafting.

The operations system began in August 2026 and was incorporated into the HometownNIL repository as an operations workspace in September. The dates and responsibilities are based on my project history; the workflow description below is supported by the existing templates and task-system documentation.

## Problem and approach

AI-assisted project work can become difficult to follow when requests, decisions, drafts, and review comments are spread across separate conversations. The workflow system organizes these records in a Markdown and Obsidian workspace with explicit task states, standard fields, linked outputs, and review requirements.

This case study describes an existing documented system. It does not assume the process is fully automated or that every historical task followed it successfully.

## 1. Clarify work at intake

The existing intake questionnaire asks for the intended outcome, success criteria, included and excluded scope, deadlines, available resources, constraints, and the first useful milestone. Unknown answers are recorded as assumptions.

This creates a bounded starting point: what should exist, what inputs are available, and who must review it.

## 2. Make progress and blockers visible

```mermaid
flowchart LR
    A[Inbox: captured] --> B[Active: accepted work]
    B --> C[Waiting: dependency or decision]
    C --> B
    B --> D[Review: output ready]
    D -->|Revision required| B
    D -->|Criteria verified| E[Completed]
```

The documented task system uses matching folders and metadata statuses. A status change includes updating the record's date and moving it to the corresponding folder.

| Record element | Purpose |
| --- | --- |
| Task ID, title, project, and priority | Identify and organize work |
| Assigned executor and optional role | Distinguish the tool doing the work from the responsibility it is serving |
| Inputs, dependencies, and expected output | Make the next action concrete |
| Reviewer and approval state | Identify who decides whether work may proceed or is complete |
| Blocker, unblock condition, and next check | Make waiting work actionable |

## 3. Bound each handoff

The handoff template requests one specific action, links inputs, names the expected response format and output location, and includes completion criteria. Receiving-agent notes record the response, blockers, and review outcome.

This structure supports continuity without treating an AI-generated draft as an approved decision. The collaborators described here are AI tools and human review; they are not a claim of supervising a staffed department.

## 4. Define what complete means

The documented completion rules require a saved output, satisfied completion criteria, appropriate source references, a work log, required review, and separately tracked follow-up work. A drafted deliverable moves to review before it becomes completed work.

## Existing evidence

This summary is based on the private workspace's `Project_Intake_Questionnaire.md`, `Task_System.md`, and `Handoff_Template.md`. The public [intake and handoff template](../artifacts/intake-and-handoff.md) is an adapted, standalone example that omits internal project and business records.

## Practical limitations

File-based tracking is lightweight, but metadata and folder state can drift. Completion rules still need reviewers to apply them. The system does not by itself prove Scrum ceremonies, Jira experience, staffing capacity, delivery speed, or measurable efficiency improvements.

The main transferable idea is an inspectable chain from request, to scoped task, to output, to review decision.
