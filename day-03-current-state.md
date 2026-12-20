# Day 3: Current state

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Day 2 showed what the data can and cannot say. Day 3 draws how a change moves from request to production today, so everyone is arguing about the same picture.

> The steps come from the simulated Day 1 interviews. Every number on the map and in the tables below comes from the data.

## The map

Four lanes. Orange marks a pain point.

```mermaid
flowchart TB
  subgraph R["Requester (engineer on the owning team)"]
    A([Need for a change]) --> B["Fill in change request:<br/>type, risk level, tested in staging?"]
    B --> C{Change type}
  end
  subgraph M["Change Manager and weekly review"]
    D["Normal: wait for weekly review<br/>about 13 days request to deploy"]
    E["Standard: pre-approved<br/>about 3 days request to deploy"]
    F["Emergency: no review<br/>90 minutes request to deploy"]
    G[/"Tested box is not checked by anyone<br/>182 planned changes go ahead untested"/]
  end
  subgraph T["Owning engineering team"]
    H["Deploy overnight, 10pm to 2am"]
    I["Deploy at once, usually in opening hours<br/>125 of 191 untested"]
    J["Log outcome: successful or rolled back"]
    K{Outage in the next 40 hours?}
    L["Fix the outage"]
    N{Cause traced?}
    O["Root cause = change,<br/>linked to the change record"]
    P["Root cause = unknown,<br/>no link"]
  end
  subgraph S["Service Desk and the business"]
    Q["Tickets and calls spike"]
    U["Ask every team: did anything go out today?"]
    V["Venues and hotels work around it"]
  end
  C -->|normal| D
  C -->|standard| E
  C -->|emergency| F
  D --> G
  E --> G
  G --> H
  F --> I
  H --> J
  I --> J
  J --> K
  K -->|no| W([Done])
  K -->|yes| Q
  Q --> U
  Q --> V
  U --> L
  L --> N
  N -->|yes| O
  N -->|no| P
  classDef pain fill:#fde8c8,stroke:#d9822b,color:#222;
  class G,I,U,P,J pain;
```

![Current-state process map](current-state.png)

## The three paths

| Change type | Changes | Reviewed? | Request to deploy (median) | Deployed | Tested in staging |
|---|---|---|---|---|---|
| Standard | 653 | Pre-approved | 65 hours | 10pm to 2am, always | 94% |
| Normal | 882 | Weekly review | 320 hours (13 days) | 10pm to 2am, always | 84% |
| Emergency | 191 | No | 90 minutes | Any time, 88% outside the overnight window | 35% |

## Pain points

| # | Pain point | Where on the map | Evidence | Who feels it |
|---|---|---|---|---|
| P1 | The "tested in staging" box is recorded and never enforced | Change Manager lane | 307 of 1,726 changes deployed untested | Everyone downstream |
| P2 | Review does not catch untested work | Weekly review | 144 normal changes passed review untested | Change Manager |
| P3 | The emergency path has no test step at all | Emergency deploy | 125 of 191 emergency changes untested, deployed 90 minutes after request | POS and venue teams |
| P4 | Emergencies deploy while venues are open | Emergency deploy | 88% go out outside the 10pm to 2am window | Food and Beverage |
| P5 | The outcome is logged before the consequences are known | Log outcome | 49 changes logged "successful" caused an outage (Day 2, check 8) | CIO, anyone reporting on success rate |
| P6 | Nobody can see what was deployed | Service Desk lane | No change calendar (interview). The desk asks each team by hand | Service Desk |
| P7 | Outages are not always traced back | Cause traced? | 111 incidents are "unknown", and 45% of them follow a deployment on the same system within 40 hours (Day 2, check 9) | CIO |

## What the map changed

Before drawing it, the working idea was "emergency changes are the problem". The map says otherwise:

- **The gap is one unchecked box, and all three paths pass through it.** More untested changes went through the planned paths (182) than the emergency path (125).
- **The weekly review is not a test gate.** It approves the change. It does not look at the box.
- **Two of the seven pain points are about finding out afterwards** (P5, P7). Any rule we recommend needs them fixed too, or nobody will be able to tell whether the rule worked.

## Questions for the Change Manager

1. What does the weekly review look at, if not the staging test?
2. Can the request form block submission, or only record answers?
3. Who is allowed to mark a change as an emergency?
4. When is the outcome logged: at deployment, or after a waiting period?

## What a new analyst gets wrong on day 3

**Drawing the process people describe and stopping there.** The first draft had three tidy paths and a review step, exactly as the Change Manager described it, and it looked fine. The pain points only showed up when each box got a number from the data. The review box looked like a control until 144 untested changes turned out to have passed through it.

---

Previous: [Day 2, data profile](day-02-data-profile.ipynb) | Next: [Day 4, sizing the problem](day-04-sizing-the-problem.ipynb)
