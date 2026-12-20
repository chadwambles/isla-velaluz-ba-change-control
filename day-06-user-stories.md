# Day 6: User stories

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Day 5 said what must be true. Day 6 turns it into pieces a team can pick up, each with acceptance criteria written so that Day 9 can turn every one into a test.

Two enablers and eleven stories. An enabler is work nobody sees that the stories cannot start without.

## Enablers

### EN-1: Extend the change record
The change record gains the fields the gate, the exception path and the outcome window need.

- Test reference, tested by, tested at, test result
- Break-glass flag, reason, approver, follow-up test date
- Outcome values: pending, successful, rolled back, caused incident

**Done when:** all fields exist, existing changes keep their history, and old "successful" and "rolled back" outcomes are unchanged.
**Covers:** DR-1, DR-2, DR-3

### EN-2: Extend the incident record
The incident record gains "changes reviewed" (yes or no) and "reviewed by".

**Done when:** both fields exist and the 487 existing incidents show "changes reviewed" as blank, not "no".
**Covers:** DR-4

## Stories

### US-1: The test gate
**As** the IT Change Manager, **I want** a planned change to be blocked from scheduling until it has passing test evidence, **so that** untested changes stop reaching production.

- **Given** a normal or standard change with no test reference, **when** the requester tries to schedule it, **then** it is refused with a message naming the missing evidence.
- **Given** a change with a test reference whose result is "failed", **when** the requester tries to schedule it, **then** it is refused.
- **Given** a change with a test reference, a tester, a test date and a result of "passed", **when** the requester schedules it, **then** it is accepted.
- **Given** a change with the old tick box set and no test reference, **when** the requester tries to schedule it, **then** it is refused.

**Covers:** FR-1, FR-2 | **Needs:** EN-1

### US-2: Test status at the weekly review
**As** a member of the weekly review, **I want** to see each change's test status on the agenda, **so that** I am not approving work nobody has tested.

- **Given** the agenda for a review, **when** it is opened, **then** every change shows its test result, tester and test date.
- **Given** a change on the agenda without passing evidence, **when** the agenda is opened, **then** that change is marked and listed first.

**Covers:** FR-3 | **Needs:** US-1

### US-3: Expedited path for an emergency
**As** an engineer fixing a live problem, **I want** a short smoke test to count as evidence for an emergency change, **so that** I can deploy quickly without skipping the test.

- **Given** an emergency change with a passed smoke test recorded, **when** I submit it, **then** it can deploy at once with no review.
- **Given** an emergency change, **when** it deploys through this path, **then** the time from request to deployment is recorded.
- **Given** a change typed as normal or standard, **when** only a smoke test is attached, **then** it is refused under US-1.

**Covers:** FR-4, NFR-1 | **Needs:** EN-1

### US-4: Break glass
**As** an engineer with a system down and no time to test, **I want** to deploy with a recorded reason and a named approver, **so that** the fix is not delayed and the exception is on record.

- **Given** an emergency change with no test evidence, **when** I enter a reason and a named approver confirms, **then** it can deploy.
- **Given** an emergency change with no test evidence and no approver, **when** I try to deploy, **then** it is refused.
- **Given** it is outside office hours, **when** I use break glass, **then** every step works without the Change Manager.
- **Given** a normal or standard change, **when** I try to use break glass, **then** it is refused.

**Covers:** FR-5, NFR-4 | **Needs:** EN-1

### US-5: Follow-up test after break glass
**As** the IT Change Manager, **I want** every break-glass change tested in staging by the end of the next working day, **so that** an untested change does not stay untested.

- **Given** a break-glass change has deployed, **when** it deploys, **then** a follow-up test is due by the end of the next working day.
- **Given** the follow-up test is not recorded by then, **when** the deadline passes, **then** the change shows as overdue to the Change Manager and the owning team's manager.
- **Given** the follow-up test fails, **when** it is recorded, **then** the owning team is alerted.

**Covers:** FR-6 | **Needs:** US-4

### US-6: Notice to the venue owner
**As** the Director of Food and Beverage, **I want** to be told before anything is deployed to a venue-facing system during opening hours, **so that** my teams can prepare.

- **Given** a deployment to Point of Sale or Ticketing and Admissions during opening hours, **when** it is about to deploy, **then** the business owner receives the system, the time and a one-line reason.
- **Given** a deployment in the 10pm to 2am window, **when** it deploys, **then** no notice is sent.
- **Given** a break-glass change, **when** it deploys in opening hours, **then** the notice is still sent.

**Covers:** FR-7 | **Needs:** EN-1

### US-7: Change calendar
**As** the Service Desk Manager, **I want** one place that shows what was deployed and when, **so that** the desk can answer "did anything go out today?" without asking each team.

- **Given** a change has deployed, **when** five minutes have passed, **then** it appears on the calendar with system, time, change type and test status.
- **Given** the calendar, **when** I filter by system, **then** I see only that system's deployments.
- **Given** a break-glass change, **when** it appears, **then** it is marked as an exception.

**Covers:** FR-8, NFR-2 | **Needs:** EN-1

### US-8: Recent changes on the incident
**As** an engineer working an outage, **I want** the incident to list every change to that system in the previous 40 hours, **so that** I check the likely cause first.

- **Given** an incident opened on a system, **when** it is opened, **then** it lists every change deployed to that system in the previous 40 hours, most recent first.
- **Given** no change in that window, **when** the incident is opened, **then** it says so.
- **Given** a change deployed 41 hours before, **when** the incident is opened, **then** that change is not listed.

**Covers:** FR-9 | **Needs:** US-7

### US-9: No "unknown" without a review
**As** the CIO, **I want** an incident to be closed as "unknown" only after someone has reviewed the recent changes, **so that** change-caused outages stop hiding.

- **Given** an incident with changes listed under US-8 and "changes reviewed" blank, **when** someone tries to close it as "unknown", **then** it is refused.
- **Given** the same incident with "changes reviewed" set to yes and a reviewer named, **when** it is closed as "unknown", **then** it is accepted.
- **Given** an incident with no changes listed, **when** it is closed as "unknown", **then** it is accepted without a review.

**Covers:** FR-10 | **Needs:** US-8, EN-2

### US-10: Outcome held open
**As** the IT Change Manager, **I want** a change's outcome to stay open for 40 hours, **so that** "successful" means it did not cause an outage.

- **Given** a change has deployed, **when** it deploys, **then** its outcome is "pending".
- **Given** 40 hours pass with no linked incident, **when** the window ends, **then** the outcome becomes "successful".
- **Given** an incident is linked to the change inside the window, **when** it is linked, **then** the outcome becomes "caused incident".
- **Given** a change was rolled back, **when** an incident is also linked, **then** the outcome is "caused incident" and the rollback stays on record.

**Covers:** FR-11 | **Needs:** EN-1

### US-11: Exception report
**As** the CIO, **I want** a monthly view of break-glass changes by team and system, **so that** I can see whether the exception is being overused.

- **Given** a month, **when** I open the report, **then** I see break-glass changes by team and system, with reason, approver and whether the follow-up test was done on time.
- **Given** a team with no exceptions, **when** I open the report, **then** that team shows zero, not blank.

**Covers:** NFR-3, BR-4 | **Needs:** US-4, US-5

## Coverage check

| Requirement | Story |
|---|---|
| FR-1, FR-2 | US-1 |
| FR-3 | US-2 |
| FR-4, NFR-1 | US-3 |
| FR-5, NFR-4 | US-4 |
| FR-6 | US-5 |
| FR-7 | US-6 |
| FR-8, NFR-2 | US-7 |
| FR-9 | US-8 |
| FR-10 | US-9 |
| FR-11 | US-10 |
| NFR-3 | US-11 |
| DR-1, DR-2, DR-3 | EN-1 |
| DR-4 | EN-2 |

All 19 functional, non-functional and data requirements are covered. The four business requirements are met by groups of stories and are traced on Day 7.

## Questions the stories raised

1. US-3: what stops every change being typed as an emergency to get the lighter test? (Feeds decision D1.)
2. US-6: which systems count as venue-facing, and whose opening hours apply when parks and hotels differ?
3. US-9: is a review a tick, or a note saying what was checked?
4. US-10: if an incident is linked after the 40 hours, does the outcome change?

## What a new analyst gets wrong on day 6

**Writing only the path where everything works.** The first draft of US-4 had one criterion: with a reason and an approver, the change deploys. That is the half the engineers asked for. The half that makes it a control is the refusals: no approver, or a planned change trying to use the emergency route. Of the 34 criteria here, 12 describe something being refused, flagged or left out, and those are the ones that would have been missed.

---

Previous: [Day 5, requirements](day-05-requirements.md) | Next: [Day 7, backlog and traceability](day-07-backlog-and-traceability.md)
