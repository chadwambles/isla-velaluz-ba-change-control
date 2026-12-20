# Day 10: Readout

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Two readouts from the same facts. The CIO needs a decision she can defend. The engineering teams need to know what changes for them on a bad Saturday. Then a log of what was decided and what is still open.

---

## Readout 1: for the Chief Information Officer

**You asked:** are the outages bad luck or self-inflicted, and what one rule would prevent the most?

**The answer:** a good share is self-inflicted, and the rule is that no change reaches production without a staging test.

### The evidence, in four numbers

| | |
|---|---|
| **1 in 5** | outages are traced to a change (102 of 487). The true share is probably nearer 1 in 3, because half of the "unknown" outages followed a deployment |
| **10 times** | An untested change causes an outage 22.8% of the time. A tested one, 2.3% |
| **About 60** | outages the rule would have avoided over eight years, roughly 8 a year |
| **0 minutes** | extra time a test costs in an emergency today. Tested and untested emergencies both take 90 minutes |

The gap between tested and untested holds for every change type, every risk level and every team. It is not about emergencies. More untested changes went through the planned route (182) than the emergency route (125), and the weekly review approved 144 of them.

### What I am asking you to approve

1. **The rule:** a planned change cannot be scheduled without passing test evidence.
2. **An emergency route:** a short smoke test, or "break glass" with a recorded reason and a named approver, followed by a test afterwards. This is the condition you set on Day 1, and the rule will not last without it.
3. **Three releases:** the rule and emergency route first, tracing and visibility second, reporting and venue notice third.

### What you will see afterwards

| Measure | Today (2023 to 2025) | Target |
|---|---|---|
| Changes deployed untested | 16.2% | Under 2% |
| Change-caused outages per 100 changes | 6.6 | Under 3 |
| Downtime from changes, hours a year | 19 | Under 9 |
| Incidents closed as "unknown" | 17.7% | Under 5% |
| Outage-causing changes logged "successful" | 57% | 0% |

**One warning.** Outages per 100 changes may rise for a few months before it falls. The second release stops outages being closed as "unknown", so some will be reclassified as change-caused. That is the measurement getting more honest. Read it alongside the "unknown" figure, which should fall at the same time.

### What I cannot tell you

- **Whether the test causes the difference.** This is a comparison of what happened, not an experiment. Untested changes may also be rushed changes. I ruled out change type, risk level and team. I could not rule out things the data does not record.
- **What "tested" has meant.** Today it is a ticked box that nobody checks. The new rule asks for a test record. If people were ticking the box without testing, the real gap is larger than 10 times.
- **What an outage costs.** I asked Food and Beverage for the cost of an hour of Point of Sale downtime on Day 1 and do not have it. The case rests on outage counts and hours, not money.

### Three things I need from you

1. Who can approve a break-glass change at 2am?
2. Does the gate block from day one, or warn for a month first?
3. In April 2023 Point of Sale took three untested emergency fixes in 31 hours, followed by an outage. The new rules would record all three and report them. They would not stop the third. Is reporting enough?

---

## Readout 2: for the engineering teams

**What is changing:** the "tested in staging" box becomes a gate. This is what it means for you.

### If you are deploying a planned change

- You attach a test record: who ran it, when, and that it passed. A tick is no longer enough.
- Without it the change cannot be scheduled. The weekly review will see the test status on its agenda.
- Most of you already do this. 84% of normal changes and 94% of standard changes are tested today.

### If something is broken right now

- Run a smoke test in staging and deploy. No review, same as today.
- If there is truly no time: enter a reason, get the named approver, and deploy. Then test it by the end of the next working day.
- This works at any hour and does not need the Change Manager.
- Your own numbers say the smoke test fits: tested emergencies take 90 minutes from request to deployment, the same as untested ones.

### What you get back

- **A change calendar.** One place showing what went out, where and when.
- **Recent changes on every incident.** When an outage starts, the incident lists every change to that system in the previous 40 hours. No more asking around.
- **Fewer outages to fix.** On your systems, by team:

| Team | Untested changes that caused an outage | Tested |
|---|---|---|
| POS and Venue Systems | 26.6% | 1.4% |
| Data and Reporting | 29.4% | 4.0% |
| Business Applications | 23.8% | 3.4% |
| Guest App and Web | 21.8% | 2.0% |

### Three things you told me that the data did not support

Said plainly, because you will check.

- **"Staging does not look like production, so a test proves little."** On POS and Venue Systems, tested changes fail 1.4% of the time and untested ones 26.6%. Whatever staging's flaws, the test goes with far fewer outages.
- **"Fridays are the dangerous day."** Friday is the second safest day of the week (5.6%). There is no Friday freeze in this proposal.
- **"Most POS outages are vendor and hardware."** Those are 20 of 69. Changes are 18, and another 23 are "unknown".

### What is not changing

- No freeze days.
- No cap on emergency changes.
- No change to the overnight deployment window.
- No rebuild of staging.

### What I need from you

- **What counts as a smoke test** for each system, and whether 90 minutes from request is a fair limit.
- **Whether 40 hours is the right window.** The longest gap between a change and its outage in eight years is 39.6 hours. I think 48 is safer.
- **Three testers** for UAT: one from POS and Venue Systems, one from Guest App and Web, one from the Service Desk.

---

## Decision log

### Decided

| # | Decision | Day | Basis |
|---|---|---|---|
| 1 | The problem statement includes "without stopping teams from making urgent fixes" | 1 | POS Manager's condition, accepted by the CIO |
| 2 | Scope is all ten systems and all three change types | 1 | CIO |
| 3 | The rule is a staging test gate, not a rule about emergencies | 4 | 22.8% against 2.3% in every type, risk level and team |
| 4 | No Friday freeze | 4 | Friday is the second safest day |
| 5 | No cap on emergency changes | 4 | The data cannot show which emergencies were real |
| 6 | The gate ships together with the emergency route, never alone | 7 | A block with no way through gets bypassed |
| 7 | KPI baseline is 2023 to 2025, not one year | 7 | 2025 alone has 7 change-caused outages |
| 8 | Notice to venue owners goes in release 3 | 7 | It prevents no outages |
| 9 | Exit from UAT requires every negative and boundary case to pass | 9 | It is a control. It has to refuse the bad change |
| 10 | Emergency time limit is stated as 90 minutes from request | 9 | Corrected from "1 hour" once measured in minutes |

### Open

| # | Question | Owner | Raised |
|---|---|---|---|
| 1 | What has "tested in staging" meant in practice? | Change Manager | Day 1 |
| 2 | What does an hour of Point of Sale downtime cost? | Director of Food and Beverage | Day 1 |
| 3 | What counts as a smoke test, per system? | Engineering managers | Day 5 |
| 4 | Who approves break glass out of hours? | CIO | Day 5 |
| 5 | Block from day one, or warn first? | CIO and Change Manager | Day 5 |
| 6 | 40 or 48 hours for the tracing window? | Change Manager | Day 9 |
| 7 | Should venue-facing systems get a 24 hour follow-up deadline? | CIO | Day 9 |
| 8 | Is reporting enough for repeated break glass on one system? | CIO | Day 9 |

---

## The two weeks in one table

| Day | Deliverable | What it changed |
|---|---|---|
| 1 | Stakeholders, problem statement | Seven beliefs written down to test |
| 2 | Data profile | Clean tables, but "successful" and "unknown" both hide outages |
| 3 | Current-state map | The gap is one unchecked box, on all three paths |
| 4 | Baseline | Three of seven beliefs did not hold |
| 5 | Requirements | One rule became 23 requirements |
| 6 | User stories | 12 of 34 criteria are about refusing something |
| 7 | Backlog, traceability, KPIs | The director's request went last, with a reason |
| 8 | Dashboard | Five baseline measures in Power BI, checked against SQL |
| 9 | UAT | Real test data found four problems, one of them mine |
| 10 | Readout | One recommendation, eight open questions |

## What a new analyst gets wrong on day 10

**Giving both audiences the same deck.** The CIO needs the size of the problem, the ask and the risk. The engineers need to know what happens at 2am and whether their objections were heard. The facts are identical. Almost nothing else is.

**Softening the parts where a stakeholder was wrong.** Three managers held beliefs the data did not support. Leaving that out would have felt polite and would have left the Friday freeze alive as an idea. It goes in, with their own numbers, in the readout written for them.

**Hiding what you do not know.** The readout says the comparison is not proof of cause and that there is no money figure. A CIO who finds those gaps herself stops trusting the rest.

---

Previous: [Day 9, UAT plan and test cases](day-09-uat.md)
