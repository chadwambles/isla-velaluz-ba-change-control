# Day 1: Stakeholders and the problem

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

The request arrived as one sentence from the Chief Information Officer:

> "Our systems keep going down in clusters. Find out whether it is bad luck or something we are doing to ourselves, and give me a rule that would prevent the most."

Day 1 is not for analysis. It is for finding out who is affected, what each of them believes, and what the problem is in words everyone will sign.

> **About the interviews.** Isla Velaluz is a fictional resort, so there is nobody to interview. The notes below are simulated and written to be realistic. Everything from Day 2 onward that involves data is real and reproducible.

## 1. Who is involved

| Stakeholder | Role in this work | What they care about | Influence | Interest |
|---|---|---|---|---|
| Chief Information Officer | Sponsor | Fewer outages, and a rule she can defend | High | High |
| IT Change Manager | Process owner | A change process people follow | Medium | High |
| Manager, POS and Venue Systems | Engineering lead | Fixing registers fast when venues are open | High | High |
| Manager, Guest App and Web | Engineering lead | Shipping app releases on schedule | High | Medium |
| Service Desk Manager | First to hear about outages | Knowing what changed before the phones ring | Low | High |
| Director of Food and Beverage | Business owner hit by outages | Registers that work at lunch | Medium | Medium |

The ten systems in scope and the team that owns each:

| Owner team | Systems |
|---|---|
| POS and Venue Systems | Point of Sale, Ticketing and Admissions |
| Business Applications | Hotel Property Management, Workforce Scheduling, Finance and Payroll ERP |
| Guest App and Web | Mobile App, Website and Booking Engine |
| Data and Reporting | Data Warehouse and Reporting |
| Network and Infrastructure | Network and Wi-Fi |
| Service Desk | Email and Collaboration |

## 2. Interview notes (simulated)

**Chief Information Officer, 30 minutes**

- Outages "come in clusters". Three quiet weeks, then four in a fortnight.
- She suspects changes are involved but has never seen the number.
- She wants one rule, not a programme. "If I ask for ten things I will get none."
- She will not accept a rule that stops a team fixing a broken register on a Saturday.

**IT Change Manager, 45 minutes**

- Every change is logged as standard, normal or emergency, with a risk level.
- The request form has a "tested in staging" box. Nobody checks whether it is true, and a change can deploy with it unticked.
- Emergency changes skip the weekly review by design. He thinks too many things get called an emergency.
- When an outage is traced to a change, the incident record gets linked to it. He trusts that link "most of the time".

**Manager, POS and Venue Systems, 30 minutes**

- "Staging does not look like production. A test there proves very little."
- Emergency fixes cannot wait. A register down at noon costs more than a risky patch.
- Believes most outages on his systems are vendor and hardware problems, not changes.

**Manager, Guest App and Web, 20 minutes**

- His team tests almost everything. He thinks the problem is other teams.
- Believes Friday deployments are the dangerous ones and would support a Friday freeze.

**Service Desk Manager, 20 minutes**

- The desk learns about a change when tickets spike. There is no change calendar they can see.
- When an outage starts, the first question is always "did anything go out today?" and nobody can answer quickly.

**Director of Food and Beverage, 15 minutes**

- Does not care about the cause. Cares that registers went down during service.
- Wants warning before anything touches Point of Sale during opening hours.

## 3. What the interviews gave me to test

Each of these is a belief, not a fact. Days 2 and 4 check them against the data.

| # | Belief | Who holds it | How to test it |
|---|---|---|---|
| B1 | Changes are behind a large share of outages | CIO | Share of incidents linked to a change |
| B2 | Untested changes are the risky ones | Change Manager | Outage rate, tested against untested |
| B3 | Too many changes are logged as emergencies | Change Manager | Emergency share by team and year |
| B4 | Most POS outages are vendor and hardware | POS Manager | Root cause by system |
| B5 | Friday deployments are the dangerous ones | Guest App Manager | Outage rate by weekday deployed |
| B6 | A staging test proves very little | POS Manager | Outage rate of tested changes on his systems |
| B7 | The change-to-incident link can be trusted | Change Manager | Timing between deployment and incident |

## 4. Problem statement

> Isla Velaluz has no enforced check between a change being requested and a change reaching production. Some changes cause outages on systems that guests and staff depend on. The CIO wants to know how many outages come from changes, which changes carry the risk, and what single rule would prevent the most, without stopping teams from making urgent fixes.

Signed off in principle by the CIO. The wording "without stopping teams from making urgent fixes" was added at the POS Manager's request.

## 5. Scope

**In scope**

- The change request process, from request to deployment, for all ten systems
- Outages recorded in the incident log, 2018 to 2025
- A recommended rule, the requirements to enforce it, and a way to measure it

**Out of scope**

- Outages with causes other than a change (hardware, vendor, capacity), except as a comparison
- The help desk ticket queue and its response times
- Rebuilding the staging environments
- Choosing or buying a change management tool

## 6. Open questions

1. Does "tested in staging" in the data mean the box was ticked or that a test happened? (Change Manager)
2. Who decides that a change is an emergency? (Change Manager)
3. What does an hour of Point of Sale downtime cost during service? (Director of Food and Beverage)
4. Is there a review board, and which changes does it see? (Change Manager)
5. Would the CIO accept a rule that applies to some systems and not others? (CIO)

## What a new analyst gets wrong on day 1

**Treating the loudest belief as the finding.** The Guest App Manager was specific and confident about Fridays, and a Friday freeze is an easy rule to write. It would have been tempting to start drafting it. A belief from an interview goes in the table in section 3 with a test next to it, and nothing gets built on it until the test is run.

**Hearing "one rule" and stopping there.** The CIO asked for one rule. The POS Manager's objection is the reason a single rule might fail. Writing his condition into the problem statement on Day 1 is cheaper than discovering it at the readout on Day 10.

---

Next: [Day 2, data profile](day-02-data-profile.ipynb)
