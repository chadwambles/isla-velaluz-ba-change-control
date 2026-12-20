# Two weeks as a business analyst: change control at Isla Velaluz

A day-by-day case study that takes one request from a sponsor to something a team can build, test and measure. Ten working days, one deliverable a day, using SQL and Power BI.

**The request**, from the Chief Information Officer of a fictional resort:

> "Our systems keep going down in clusters. Find out whether it is bad luck or something we are doing to ourselves, and give me a rule that would prevent the most."

**The answer:** a good share is self-inflicted. A change deployed without a staging test caused an outage 22.8% of the time. A tested one, 2.3%. The rule is a test gate, and it takes 23 requirements to make that one rule hold.

This is the second project in this format. The first, on ride reopening alerts, is at [isla-velaluz-ba-two-weeks](https://github.com/chadwambles/isla-velaluz-ba-two-weeks).

## The ten days

| Day | Deliverable | File | Tool |
|---|---|---|---|
| 1 | Stakeholder map, interview notes, problem statement | [day-01-stakeholders-and-problem.md](day-01-stakeholders-and-problem.md) | Markdown |
| 2 | Data profile: nine checks on three tables | [day-02-data-profile.ipynb](day-02-data-profile.ipynb) | SQL |
| 3 | Current-state process map and seven pain points | [day-03-current-state.md](day-03-current-state.md) | Mermaid |
| 4 | Baseline: seven stakeholder beliefs tested | [day-04-sizing-the-problem.ipynb](day-04-sizing-the-problem.ipynb) | SQL |
| 5 | 23 requirements, future-state map, gap table | [day-05-requirements.md](day-05-requirements.md) | Markdown, Mermaid |
| 6 | Two enablers and eleven user stories | [day-06-user-stories.md](day-06-user-stories.md) | Markdown |
| 7 | Ordered backlog, traceability, seven KPIs | [day-07-backlog-and-traceability.md](day-07-backlog-and-traceability.md) | Markdown, CSV |
| 8 | KPI baseline dashboard | [day-08-build-the-measure-of-success.ipynb](day-08-build-the-measure-of-success.ipynb) | SQL, Power BI |
| 9 | UAT plan and 37 test cases on real records | [day-09-uat.md](day-09-uat.md), [day-09-test-data.ipynb](day-09-test-data.ipynb) | SQL, CSV |
| 10 | Readouts for the sponsor and for engineering | [day-10-readout.md](day-10-readout.md) | Markdown |

Each day ends with a short section on what a new analyst gets wrong that day.

## What the two weeks found

- **Changes are behind at least 1 outage in 5** (102 of 487), and probably closer to 1 in 3. Of the 111 outages closed as "unknown", 45% followed a deployment to the same system within 40 hours.
- **The missing test is the risk, not the kind of change.** Untested changes fail about ten times as often in every change type, every risk level and every team.
- **The weekly review was not a control.** It approved 144 changes that had never been tested.
- **Three of seven stakeholder beliefs did not hold.** Fridays are not the dangerous day. Point of Sale outages are not mostly vendor and hardware. A staging test does prove something.
- **A test costs no time in an emergency.** Tested and untested emergency changes both take 90 minutes from request to deployment.
- **The rule would have avoided about 60 outages** in eight years, roughly 8 a year. This is an estimate from a comparison, not an experiment, and Day 10 says so.

## Other files

| File | What it is |
|---|---|
| [traceability-matrix.csv](traceability-matrix.csv) | 23 rows: every requirement with its source, pain point, story, KPI and test cases |
| [test-cases.csv](test-cases.csv) | 37 test cases: 19 positive, 14 negative, 4 boundary |
| [current-state.png](current-state.png), [future-state.png](future-state.png) | The two process maps as pictures |
| [data/](data) | The three tables behind the dashboard: `changes.csv`, `incidents.csv`, `systems.csv` |
| [Isla Velaluz Change Control Baseline.pbix](Isla%20Velaluz%20Change%20Control%20Baseline.pbix) | The Power BI report |
| [Isla Velaluz Change Control Baseline.pdf](Isla%20Velaluz%20Change%20Control%20Baseline.pdf) | The dashboard as a PDF, for anyone without Power BI |

## The dashboard

One page in Power BI: five baseline KPIs for 2023 to 2025, outage rate for tested against untested changes, the eight-year trend, incidents by root cause, and the untested share by team.

No Power BI? Open the [PDF version](Isla%20Velaluz%20Change%20Control%20Baseline.pdf).

The model is a small star schema: `changes` and `incidents` as fact tables, `systems` and a DAX date table as dimensions, and eleven DAX measures. Every card was checked against a SQL query in the Day 8 notebook before anything else was built.

## Run it yourself

1. Get the data: [Isla Velaluz Resort on Kaggle](https://www.kaggle.com/datasets/chadwambles/isla-velaluz-resort). Only three tables are used: `it_systems`, `change_requests` and `it_incidents`. They are small, so any of the three sizes works.
2. Install the two packages: `pip install duckdb pandas`.
3. Open a notebook. The first cell finds the data on Kaggle or in a local folder. Change the local path in that cell to wherever you put the files.
4. Each notebook stands alone. Run the setup cell first.

## What is real and what is not

Isla Velaluz is a fictional resort, and the data is synthetic. I built it: [generator](https://github.com/chadwambles/isla-velaluz), [website](https://www.islavelaluz.com).

- **Simulated:** the stakeholder interviews on Day 1, and process details that come from them, such as the weekly review. They are labelled where they appear.
- **Real and reproducible:** every query, every number, and every change and incident used as test data.

One correction is left visible on purpose. Days 2 to 8 quoted emergency changes as deploying "about an hour" after the request. Day 9 measured it in minutes and found 90. The earlier files were fixed, and Day 9 explains what went wrong.

## Spoiler note

This project answers question 24 from the dataset's question list. If you want to work that question yourself, do it before reading Day 4.

---

Built by Chad Wambles. More projects at [chadtheanalyst.com](https://www.chadtheanalyst.com).
