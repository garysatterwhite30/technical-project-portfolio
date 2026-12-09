# HometownNIL — product direction and AI-assisted delivery

[Portfolio home](../README.md)

**July 2026–present · Independent project · Product direction, scope, and review**

## Product and problem

HometownNIL is a high school recruiting and NIL application involving athletes, parents, school staff, college recruiters, sponsors, and agents. Its current primary focus is the **School Recruiting Liaison Program**: organizing enrollment, coach review, and recruiting support around a shared athlete record.

Different participants need different permissions and different views of the same process. A school enrollment request, a confirmed school relationship, and an approved recruiting profile must remain distinct states.

## My role and use of AI

I set the product direction, decided what to build, established operating rules, and reviewed changes before they were merged. Claude, primarily Claude Code, and ChatGPT performed coding, testing, audits, and drafting. I retained the product and financial decisions and identified legal questions requiring resolution.

My contribution is product ownership and coordination of AI-assisted delivery. I do not present the generated code as work I wrote unaided or AI-agent coordination as management of a human engineering team.

## Product decisions over time

| Period | Decision or emphasis | Effect on scope |
| --- | --- | --- |
| July 2026 | Begin HometownNIL with role-based access, contracts, deal tracking, and payout workflows | Establish the underlying application and participant roles |
| September–October | Review pre-launch security and payment behavior; pause payouts from unfunded sources | Treat funding prerequisites as a release constraint |
| November | Narrow the product to high school users and remove college-only product features | Focus the application on a more specific audience while retaining college recruiters as users |
| December 8–9 | Prioritize the Recruiting Liaison Program and stage the marketplace and partner-agency rollout | Reuse existing application capabilities around a school-led recruiting workflow |

The initial project date and my responsibilities are based on my project history. Current local project records explicitly document the December product decisions and staged rollout. This is an evolving project, not a claim of a completed commercial launch.

## A concrete requirement: enrollment is not approval

A school join link creates an **unconfirmed** enrollment request. It must not immediately give the school access to an athlete's records or expose an unapproved program profile to college recruiters.

The documented design sets a seven-business-day confirmation window, a reminder from business day five, and separate profile approval. Confirmed program membership and approval of the current profile are both needed for discovery, alongside the athlete's recruiting opt-in.

```mermaid
flowchart TD
    A[School join link] --> B[Unconfirmed enrollment]
    B -->|Authorized staff confirm| C[Confirmed school membership]
    B -->|Rejected or expired| D[Free tier; account retained]
    C --> E[Coach reviews current directory profile]
    E -->|Approved and opted in| F[Eligible for college discovery]
    F -->|Directory fields change| E
```

The individual program uses a separate approval path and an **Elite reviewed** label. Free profiles are labeled **Self-reported**. These distinctions communicate who reviewed the information.

## Evidence and validation

The local project contains a phased recruiting plan, an enrollment design specification, implementation modules, and tests covering:

- Unconfirmed enrollment without assigning school membership.
- Confirmation, rejection, expiration, and repeated-operation handling.
- Guardian-consent and one-program-at-a-time constraints.
- Hiding unconfirmed enrollment from a college coach's watchlist.
- Approval becoming invalid after directory fields change.
- Individual-program enrollment without assigning a school.

The [requirements and acceptance-criteria sample](../artifacts/requirements-and-acceptance.md) connects these behaviors to user stories and evidence. Test source was inspected for this portfolio; no new test run or production validation is claimed.

## Technical and delivery context

The project uses **Next.js, React, TypeScript, Prisma, SQLite, Auth.js, and Stripe**, with Vitest tests and a GitHub Actions CI configuration. The documented deployment assumes one application instance and persistent storage.

The [release and support handoff sample](../artifacts/release-and-handoff.md) shows how I would organize remaining release evidence, dependencies, and operational ownership. It is a portfolio sample, not a completed support acceptance record.

## Current boundaries

The roadmap separates the implemented enrollment and profile-approval work from later outreach, reporting, and production-tool phases. The public portfolio summarizes selected records rather than publishing internal business documents, athlete information, or source history.

This case study demonstrates product scoping, documented decisions, technical requirements, and review of AI-assisted delivery. It does not assert healthcare research experience, regulatory certification, customer adoption, or unmeasured business results.
