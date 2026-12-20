# Day 5: Requirements

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Four days of finding out. Day 5 writes down what has to be true for the rule to work, and where each requirement came from.

The rule from Day 4: **no change reaches production without a staging test.** The CIO asked for one rule. It takes 23 requirements to make that one rule hold, because a gate with no emergency path will be bypassed and a gate nobody can measure cannot be defended.

## Business requirements

| ID | Requirement | Source |
|---|---|---|
| BR-1 | Reduce the number of outages caused by changes | CIO. Day 4 step 1: 102 outages, 154 hours |
| BR-2 | A team can still make an urgent fix within hours | CIO and POS Manager, Day 1. Written into the problem statement |
| BR-3 | When an outage starts, staff can see what changed on that system | Service Desk Manager, Day 1. Pain point P6 |
| BR-4 | The CIO can see whether the rule is working | CIO, Day 1. Pain points P5 and P7 |

## Functional requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | A normal or standard change cannot be scheduled for deployment until staging test evidence is attached and marked passed | P1. Day 4 step 2: 22.8% against 2.3% |
| FR-2 | Test evidence is a reference to a test record with who ran it, when, and the result. A tick box alone is not evidence | Day 1 open question 1 |
| FR-3 | The weekly review shows the test status of every change on its agenda | P2: 144 normal changes passed review untested |
| FR-4 | An emergency change takes an expedited path: a short smoke test in staging, then deployment | P3. Day 4 step 3: a tested emergency fails 1.5% of the time |
| FR-5 | When there is no time for a smoke test, an emergency change can deploy with a recorded reason and a named approver (break glass) | BR-2 |
| FR-6 | Every break-glass change gets a follow-up staging test by the end of the next working day | BR-1. Keeps the exception from becoming the norm |
| FR-7 | The business owner of a venue-facing system is notified before any deployment to it during opening hours | Director of Food and Beverage, Day 1. P4 |
| FR-8 | A change calendar shows every deployment: system, time, change type, test status | P6 |
| FR-9 | When an incident is opened, it lists every change deployed to that system in the previous 40 hours | P7. Day 2 check 6: every linked incident started within 40 hours |
| FR-10 | An incident cannot be closed with root cause "unknown" until someone has recorded a review of the changes listed under FR-9 | P7. Day 2 check 9: 45% of unknowns followed a deployment |
| FR-11 | A change's outcome stays open for 40 hours after deployment. If an incident is linked to it in that time, the outcome is "caused incident" | P5: 49 "successful" changes caused an outage |

## Non-functional requirements

| ID | Requirement | Source |
|---|---|---|
| NFR-1 | A smoke-tested emergency change deploys within 90 minutes of the request, no slower than emergencies do today (target to be agreed) | BR-2. Day 9 step 2: tested and untested emergencies both take a median of 90 minutes |
| NFR-2 | The change calendar shows a deployment within 5 minutes of it happening | BR-3 |
| NFR-3 | Every break-glass exception is kept and can be reported by team, system and month | BR-4 |
| NFR-4 | The change request and break-glass steps work at any hour, including when the Change Manager is off shift | BR-2. Emergencies happen at any hour |

## Data requirements

| ID | Requirement | Source |
|---|---|---|
| DR-1 | Change record gains: test reference, tested by, tested at, test result | FR-2 |
| DR-2 | Change record gains: break-glass flag, reason, approver, follow-up test date | FR-5, FR-6 |
| DR-3 | Outcome values become: pending, successful, rolled back, caused incident | FR-11 |
| DR-4 | Incident record gains: changes reviewed (yes or no), reviewed by | FR-10 |

## Future state

Green marks what is new.

```mermaid
flowchart TB
  subgraph R["Requester (engineer on the owning team)"]
    A([Need for a change]) --> B["Fill in change request<br/>and attach staging test evidence"]
    B --> C{Change type}
    X["Break glass: record reason,<br/>get named approver"]
  end
  subgraph M["Change Manager and weekly review"]
    G{"Test evidence attached<br/>and passed?"}
    D["Normal: weekly review<br/>sees test status"]
    E["Standard: pre-approved"]
    F["Emergency: expedited smoke test<br/>in staging"]
    Y["Exception logged,<br/>follow-up test due next working day"]
  end
  subgraph T["Owning engineering team"]
    I["Deploy at once"]
    H["Deploy overnight, 10pm to 2am"]
    J["Outcome held open for 40 hours"]
    K{Outage on that system<br/>within 40 hours?}
    L["Fix the outage"]
    O["Outcome = caused incident,<br/>linked to the change"]
    P["Outcome = successful"]
  end
  subgraph S["Service Desk and the business"]
    N["Venue owner notified before<br/>any deploy in opening hours"]
    Q["Incident opened"]
    U["Incident shows every change to that<br/>system in the prior 40 hours"]
    V["Change calendar shows<br/>what went out and when"]
  end
  C -->|normal or standard| G
  C -->|emergency| F
  G -->|no| B
  G -->|yes, normal| D
  G -->|yes, standard| E
  D --> H
  E --> H
  F -->|passed| N
  F -->|no time to test| X
  X --> Y
  Y --> N
  N --> I
  H --> V
  I --> V
  V --> J
  J --> K
  K -->|no| P
  K -->|yes| Q
  Q --> U
  U --> L
  L --> O
  classDef new fill:#d9f0e3,stroke:#2e8b57,color:#222;
  class B,G,F,X,Y,N,J,U,V,O new;
```

![Future-state process map](future-state.png)

## Gap table

| Pain point | Today | Future | Requirements |
|---|---|---|---|
| P1 Box is never enforced | 307 changes deployed untested | Cannot be scheduled without evidence | FR-1, FR-2, DR-1 |
| P2 Review misses untested work | Review approves without seeing test status | Test status on the agenda | FR-3 |
| P3 Emergency path has no test | 65% of emergencies untested | Smoke test, or break glass with an approver | FR-4, FR-5, FR-6, NFR-1, DR-2 |
| P4 Emergencies deploy in opening hours | Venues find out when registers fail | Owner notified first | FR-7 |
| P5 Outcome logged too early | 49 "successful" changes caused an outage | Outcome held open 40 hours | FR-11, DR-3 |
| P6 Nobody can see deployments | Desk asks each team by hand | Change calendar | FR-8, NFR-2 |
| P7 Outages not traced back | 111 unknown, 45% after a deployment | Recent changes shown on the incident, review required | FR-9, FR-10, DR-4 |

## What is deliberately not here

- **No Friday freeze.** Day 4 step 6: Friday is the second safest day.
- **No cap on emergency changes.** Day 4 step 4 could not show which emergencies were real. FR-5's recorded reason will answer that after launch.
- **No rebuild of staging.** Out of scope on Day 1, and Day 4 step 7 shows staging tests already go with far fewer outages, including on POS.

## Decisions needed

| # | Decision | Who decides | Why it matters |
|---|---|---|---|
| D1 | What counts as a smoke test, and is 90 minutes from request the right limit? | Engineering managers | Too heavy and teams will break glass every time |
| D2 | Who can approve a break-glass change at 2am? | CIO | Without a named role, FR-5 is a loophole |
| D3 | Does FR-1 block from day one, or warn for a month first? | CIO and Change Manager | A hard block on day one risks a queue of stuck changes |

## What a new analyst gets wrong on day 5

**Writing the rule and calling it the requirement.** "No change deploys untested" is one line and everyone agreed with it. On its own it would have lasted until the first Saturday a register went down, when someone would have gone round it and nobody would have recorded how. Six of these 23 requirements exist only to give that Saturday a proper route (FR-4 to FR-6, NFR-1, NFR-4, DR-2) and six more exist so the CIO can tell afterwards whether the rule did anything (FR-9 to FR-11, NFR-3, DR-3, DR-4).

---

Previous: [Day 4, sizing the problem](day-04-sizing-the-problem.ipynb) | Next: [Day 6, user stories](day-06-user-stories.md)
