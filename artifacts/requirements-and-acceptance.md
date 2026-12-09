# Recruiting enrollment — requirements and acceptance criteria

[Portfolio home](../README.md) · [Case study](../case-studies/hometownnil.md)

**Artifact status:** retrospective portfolio sample prepared December 2026 from the Recruiting Liaison enrollment specification, implementation, and test source. These stories are not presented as original sprint tickets.

## Objective and scope

Allow an athlete or consenting parent to request school-program enrollment while separating requested membership, confirmed membership, and approval for college discovery.

Include school join links, confirmation and rejection, deadlines, profile approval, and program labels. Outreach email approval, automated program transfers, holiday calendars, and later reporting phases are outside this sample.

## User stories and acceptance criteria

| ID | Story | Acceptance criteria | Inspected evidence |
| --- | --- | --- | --- |
| EN-01 | As an athlete or consenting parent, I want to request enrollment through a school link. | A valid request creates an unconfirmed board row with a seven-business-day deadline. It does not immediately assign the school or make a program athlete discoverable to colleges. | School-join integration tests cover initial state, deadline, unchanged school membership, and discovery exclusion. |
| EN-02 | As authorized school staff, I want to confirm or reject enrollment. | Confirmation changes membership once; repeat confirmation is rejected. Rejection removes the request without assigning the school. | School-join tests cover confirm, repeat confirm, reject, and resulting membership. Route-level staff authorization needs separate verification. |
| EN-03 | As a program operator, I want unresolved requests to have a clear deadline. | Count Monday–Friday business days; holidays are not excluded. Remind from business day five. Expire overdue requests once, retaining the athlete account. | Recruiting-board unit tests cover deadline/reminder calculation; school-join tests cover reminder and expiry repetition. |
| EN-04 | As a high school coach, I want approval to apply to the exact profile I reviewed. | A confirmed program profile needs approval of its current directory fields and recruiting opt-in to be discoverable. Changing displayed fields invalidates approval. | Profile-approval implementation checks confirmation and a field fingerprint; recruiting-board tests cover unchanged and changed profile fields. |
| EN-05 | As a family, I want enrollment rules to prevent conflicting program memberships. | Reject a second program and enrollment that conflicts with another school. A parent's request must satisfy the linked-child consent requirements. | School-join and roster-invite integration tests cover duplicate programs, school conflicts, and guardian consent. |
| EN-06 | As a college recruiter, I want to understand who reviewed a profile. | Distinguish Coach approved, Elite reviewed, and Self-reported. Individual-program enrollment must not assign a school. | Recruiting-board tests cover labels; individual-program tests cover enrollment without school assignment. |

## Data and control flow

```mermaid
flowchart LR
    A[Athlete or parent request] --> B[Identity, consent, and membership checks]
    B --> C[Unconfirmed program record]
    C --> D[Authorized confirmation]
    D --> E[School membership]
    E --> F[Approval of current profile fields]
    F --> G[Opt-in and approval checks at discovery]
```

Enrollment and approval are separate decisions. Internal evaluation notes are not part of the public recruiting profile. Every discovery surface needs the same visibility rules.

## Examples for review

**Unconfirmed enrollment:** a valid school link creates a request, but a college coach cannot discover the program profile yet. School access is not granted merely because the link was used.

**Changed profile:** an approved athlete edits a directory field. The previous approval must no longer authorize the changed version.

**Individual program:** a parent accepts the program invitation for a consenting child. The program record links to the athlete without creating school membership.

## Proposed completion criteria

- Product owner confirms scope, roles, state rules, and user-facing labels.
- Unit and integration tests pass for the identified release candidate.
- API-level verification establishes staff authorization and consent enforcement.
- A synthetic-data walkthrough checks request, confirmation, rejection, expiration, and profile changes.
- User documentation explains the difference between enrollment and approval.
- Known limits, deployment dependencies, and follow-up work are recorded.

The evidence above is a review of source and specifications. Test-file presence is not a passing test result, and this portfolio sample is not a release sign-off.
