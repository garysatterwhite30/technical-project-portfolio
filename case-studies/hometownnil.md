# HometownNIL — Product ownership and release planning

[Portfolio home](../README.md)

**Gary Satterwhite · Product Owner · Elite Strategy Consultants · July 2026–present**

A family joins a high school recruiting program through a link. Should that immediately give school staff access to the athlete’s records? Should a college recruiter see the profile? I decided that each step needed its own approval. That decision shaped how HometownNIL handles enrollment, school access, and recruiting visibility.

## What I’m responsible for

As founder and managing consultant at Elite Strategy Consultants, I coordinate recruiting work with athletes, families, coaches, and athletic directors. That work includes highlight films, coach outreach, and school partnerships. As HometownNIL’s product owner, I decide which of those activities the application should support first, who is responsible at each step, and what needs to happen before information can be shared.

I own the roadmap, define user journeys and business rules, and review proposed changes before they’re merged. Three decisions illustrate how I approach that work.

## 1. Narrowing the first release

HometownNIL began in July 2026 with contracts, deal tracking, and payment workflows for name, image, and likeness (NIL) deals. By November, I had narrowed the audience to high school athletes. I directed the removal of college-only features while keeping college coaches involved as recruiters.

In December, I made the **School Recruiting Liaison Program** the first rollout priority. School partnerships give families and coaches a reason to use the same system throughout the recruiting process. I wanted the first release to support that relationship from enrollment through profile approval.

I chose to build on the existing recruiting board, family accounts, and profile directory. I kept the NIL marketplace and partner agency features for later phases and specified that families should only see services available to them. That decision affected sign-up, navigation, and dashboards.

I used the event organizer to decide which events belonged in the first release. Schools could register athletes for program showcases. Athlete-hosted camps and sponsor events could wait for the marketplace.

## 2. Turning enrollment into clear responsibilities

I defined separate roles for the high school coach who reviews an athlete’s information and the college coach who uses it to recruit. I gave schools seven business days to confirm a request so families wouldn’t wait indefinitely.

| Step | Decision I made | What it means for the user |
| --- | --- | --- |
| A family requests enrollment | A school link creates a pending request. Guardian consent applies to minors. | The family can use the account while the school confirms membership. The link alone gives the school no additional records access. |
| The school reviews the request | The coach for that sport or authorized school staff can confirm or reject it. Staff get a reminder from business day five and have seven business days to confirm. | If the request expires, the athlete keeps the account and returns to the free tier. |
| The coach reviews the profile | A school-program athlete must opt in, have confirmed membership, and receive approval for the current profile. | College recruiters can discover the athlete once all three conditions are met. |
| The athlete edits the profile | Changing a directory field invalidates the previous approval. | The updated profile needs another review before recruiters can see it. |

```mermaid
flowchart TD
    A[School join link] --> B[Unconfirmed enrollment]
    B -->|Authorized staff confirm| C[Confirmed school membership]
    B -->|Rejected or expired| D[Free tier; account retained]
    C --> E[Coach reviews current directory profile]
    E -->|Approved and opted in| F[Eligible for college discovery]
    F -->|Directory fields change| E
```

I also had to account for athletes who participate independently. I chose three directory labels so a recruiter could tell who reviewed the information. **Coach approved** applies to school review, **Elite reviewed** to our individual program, and **Self-reported** to a free profile.

### How I evaluate a change

Consider an athlete who replaces a highlight video after a coach approves the profile. The new video could be useful to recruiters, but the coach has never seen it. I want the athlete to keep their school membership while the updated profile goes back for review.

I use three criteria to describe the expected behavior.

1. If the displayed information stays the same, the existing approval remains valid.
2. If the athlete changes the video link, the previous approval lapses and the profile leaves recruiter view.
3. Once the coach approves the revised profile, an opted-in athlete with confirmed membership becomes eligible for discovery again.

The [requirements sample](../artifacts/requirements-and-acceptance.md) connects this scenario and other enrollment decisions to six user stories.

## 3. Deciding when to pause a payment feature

During the pre-launch payment review, I faced a separate question. A sponsor could report a pool of money for an event, but the amount on record didn’t establish that the funds had arrived.

I decided to keep recording what participants were owed and pause payouts from unfunded sources until funding could be confirmed. That preserved the information needed for follow-up and gave the payment feature a specific condition for moving forward.

## My contributions to the code

I define the business logic, decide how the application should handle exceptions, and review proposed changes before approving a merge. I use Claude Code and ChatGPT to write code, run tests, conduct audits, and draft documentation. I keep approval authority over changes to payment handling, the database structure, and the disclosure process.

These three examples connect my decisions to the TypeScript implementation and the tests that cover them.

### Which edits should trigger a new coach review?

I tied approval to what recruiters can see. The code in `recruitingBoard.ts` groups nine directory fields into a snapshot. When a coach approves a profile, `profileApproval.ts` saves that snapshot. It checks for a match before showing the athlete to recruiters.

The distinction matters for a small edit. The integration test changes the athlete’s bio and checks that the profile stays visible. It then changes the GPA and checks that the profile disappears from recruiter searches. The athlete stays enrolled in both cases.

### What happens if the enrollment job runs twice?

I set the reminder for the fifth business day and gave schools seven business days to confirm a request. The scheduled job in `schoolJoin.ts` records when it sends a reminder and removes expired requests.

The integration test runs the job twice. It checks that the original reminder time stays the same and that the system records only one expiration.

### What if a payout was already waiting for approval?

I wanted to preserve the amount owed while stopping transfers from unfunded sponsor events. Blocking new requests alone would leave previously recorded payouts in the queue. The code in `payoutLimits.ts` checks the funding source again at final approval.

The integration test creates a $50 sponsor-event payout and checks that the final review blocks it. It also checks that the same restriction leaves camp payments and agent commissions subject to their own rules.

## Release planning

My [release and support handoff sample](../artifacts/release-and-handoff.md) shows how I would check operational readiness, walk a reviewer through the enrollment process, and identify who will support the application. It’s a planning example for a product in development.

**Technology** · Next.js, React, TypeScript, Prisma, SQLite, Auth.js, Stripe, Vitest, and GitHub Actions
