# Day 7: Backlog and traceability

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Thirteen items is a list. A backlog is that list in an order someone can defend, with a line from every item back to the reason it exists.

## Ordering rules

1. **Dependencies first.** Nothing is scheduled before the thing it needs.
2. **The gate never ships without the emergency route.** A block with no way through gets bypassed on the first bad Saturday (BR-2).
3. **Then by outages avoided,** using the Day 4 numbers.
4. **Measurement before polish.** If the CIO cannot see the effect, the rule will not survive its first complaint.

## The backlog

| Order | Item | What it is | Needs | Why here | Release |
|---|---|---|---|---|---|
| 1 | EN-1 | Extend the change record | None | Six stories need it directly | 1 |
| 2 | US-1 | The test gate | EN-1 | The rule itself. 182 untested planned changes, 47 outages | 1 |
| 3 | US-3 | Expedited path for an emergency | EN-1 | Rule 2. 125 untested emergencies, 23 outages | 1 |
| 4 | US-4 | Break glass | EN-1 | Rule 2. The only way through when there is no time | 1 |
| 5 | US-5 | Follow-up test after break glass | US-4 | Stops break glass becoming the normal route | 1 |
| 6 | US-10 | Outcome held open | EN-1 | Without it, "successful" still hides half the damage | 1 |
| 7 | EN-2 | Extend the incident record | None | US-9 depends on it | 2 |
| 8 | US-7 | Change calendar | EN-1 | US-8 reads from it. Also answers the Service Desk | 2 |
| 9 | US-8 | Recent changes on the incident | US-7 | Makes tracing take seconds | 2 |
| 10 | US-9 | No "unknown" without a review | US-8, EN-2 | 111 unknown incidents, 50 after a deployment | 2 |
| 11 | US-2 | Test status at the weekly review | US-1 | Useful, but US-1 already blocks the change | 2 |
| 12 | US-11 | Exception report | US-4, US-5 | Needs a few months of exceptions to report on | 3 |
| 13 | US-6 | Notice to the venue owner | EN-1 | Helps venues prepare. Prevents no outages | 3 |

**Release 1** is the rule and its emergency route. **Release 2** is tracing and visibility. **Release 3** is reporting and notice.

## Dependency map

```mermaid
flowchart LR
  EN1[EN-1 Change record] --> US1[US-1 Test gate]
  EN1 --> US3[US-3 Expedited path]
  EN1 --> US4[US-4 Break glass]
  EN1 --> US10[US-10 Outcome held open]
  EN1 --> US7[US-7 Change calendar]
  EN1 --> US6[US-6 Venue notice]
  US4 --> US5[US-5 Follow-up test]
  US1 --> US2[US-2 Review agenda]
  US7 --> US8[US-8 Changes on incident]
  US8 --> US9[US-9 No unknown without review]
  EN2[EN-2 Incident record] --> US9
  US4 --> US11[US-11 Exception report]
  US5 --> US11
```

## The argument I expect

**"Why is US-6 last? Food and Beverage asked for it on Day 1."** It is the only story a business stakeholder asked for by name, and it prevents no outages. It tells venues an emergency fix is coming. Release 1 reduces how often that happens. The Director of Food and Beverage should hear this before the backlog is published, not after.

**"Why is US-2 so low? The review is the control."** Day 3 showed it is not: 144 untested changes passed it. Once US-1 blocks scheduling, the agenda view is a convenience.

## Traceability

The full matrix is in [`traceability-matrix.csv`](traceability-matrix.csv): 23 rows, one per requirement, each with its source, pain point, story, KPI and test cases. Test case numbers follow the acceptance criteria (TC-1.1 is the first criterion of US-1) and are written out on Day 9.

Three checks on the matrix:

| Check | Result |
|---|---|
| Every requirement has a story or enabler | 23 of 23 |
| Every story traces to at least one requirement | 13 of 13 |
| Every pain point has at least one requirement | 7 of 7 |

Three requirements have no KPI: FR-7, FR-8 and NFR-2. They are about visibility and notice, and their effect shows up in how fast outages get traced, which K4 picks up indirectly. I have left the column blank and not invented a measure.

## KPIs

Baseline is the three years 2023 to 2025. One year alone is too few changes to trust: 2025 had 7 change-caused outages, and one more or fewer moves the rate by half a point.

| KPI | Measure | Baseline 2023 to 2025 | Target | Stories |
|---|---|---|---|---|
| K1 | Share of changes deployed without a staging test | 16.2% | Under 2% | US-1, US-3 |
| K2 | Change-caused outages per 100 changes | 6.6 | Under 3 | US-1, US-3, US-4 |
| K3 | Downtime from change-caused outages, hours a year | 19 | Under 9 | US-1, US-3, US-4 |
| K4 | Share of incidents closed as "unknown" | 17.7% | Under 5% | US-8, US-9 |
| K5 | Share of change-caused outages whose change was logged "successful" | 57% | 0% | US-10 |
| K6 | Share of emergency changes that used break glass | Measured after launch | To be set after three months | US-4, US-11 |
| K7 | Share of break-glass follow-up tests done on time | Measured after launch | 95% | US-5, US-11 |

**Where the targets come from.** K1's 2% allows for break glass. K2's target sits just above the 2.3 per 100 that tested changes run at today. K3 scales with K2. K4 and K7 are judgment and need the CIO's agreement.

**The warning that goes with K2.** K2 may go up before it comes down. US-9 will move outages out of "unknown" and into "change", so better tracing will look like worse performance for a few months. K2 and K4 have to be read together, and the CIO needs to hear that before launch.

## What a new analyst gets wrong on day 7

**Ordering the backlog by who asked loudest.** US-6 came from a director, in person, on Day 1, and it is easy to build. It would have gone first. Putting it thirteenth needs a reason that holds up in a room, and the reason is a number from Day 4.

**Picking a flattering baseline, or an unflattering one.** 2025 was the best year in the data. Using it would make the rule look like it achieved less. Using 2023, the worst year, would make it look like more. Three years is duller and harder to argue with.

---

Previous: [Day 6, user stories](day-06-user-stories.md) | Next: [Day 8, build the measure of success](day-08-build-the-measure-of-success.ipynb)
