# Day 9: UAT plan and test cases

**Two weeks as a business analyst at Isla Velaluz, round two: change control**

Day 6 wrote 34 acceptance criteria. Day 9 turns each into a test, and uses real changes and incidents from the data as test data. The queries that found them are in [`day-09-test-data.ipynb`](day-09-test-data.ipynb).

## The plan

| Item | Decision |
|---|---|
| What is tested | Release 1 and release 2: EN-1, EN-2, US-1 to US-5, US-7 to US-10. Release 3 cases (US-6, US-11) are written and run later |
| Who tests | Change Manager (US-1, US-2, US-5, US-10), one engineer each from POS and Venue Systems and Guest App and Web (US-3, US-4), Service Desk Manager (US-7, US-8, US-9) |
| Where | A copy of the change and incident system loaded with 2023 to 2025 records |
| Entry | EN-1 and EN-2 done. All test records below present in the copy |
| Exit | Every negative and boundary case passes. No open defect on US-1, US-4 or US-10 |
| Sign-off | CIO, on the Change Manager's recommendation |

**Why negative and boundary cases gate the exit.** This is a control. A gate that lets a good change through proves little. It has to refuse the bad one.

## Test cases

The full set is in [`test-cases.csv`](test-cases.csv): 37 cases, with a blank result column for the testers.

| Story | Cases | Positive | Negative | Boundary |
|---|---|---|---|---|
| EN-1, EN-2 | 3 | 3 | 0 | 0 |
| US-1 Test gate | 4 | 1 | 3 | 0 |
| US-2 Review agenda | 2 | 1 | 1 | 0 |
| US-3 Expedited path | 3 | 1 | 1 | 1 |
| US-4 Break glass | 4 | 2 | 2 | 0 |
| US-5 Follow-up test | 3 | 1 | 2 | 0 |
| US-6 Venue notice | 3 | 2 | 1 | 0 |
| US-7 Change calendar | 3 | 2 | 0 | 1 |
| US-8 Changes on incident | 3 | 1 | 1 | 1 |
| US-9 No unknown without review | 3 | 2 | 1 | 0 |
| US-10 Outcome held open | 4 | 2 | 1 | 1 |
| US-11 Exception report | 2 | 1 | 1 | 0 |
| **Total** | **37** | **19** | **14** | **4** |

One case per acceptance criterion (34) plus three for the enablers.

## Five real scenarios

Each one is a real record from the data, replayed against the new rules.

### Scenario A: the change the review approved
**Change 41673.** Mobile App, bug fix release, normal, low risk. Requested 21 September 2025, went through the weekly review, deployed 2 October at 00:21. Not tested. Caused incident 50474 fifteen hours later, 108 minutes of downtime. Logged "successful".

Under the new rules: refused at scheduling (TC-1.1), flagged first on the review agenda (TC-2.2), and refused even with the old box ticked (TC-1.4).

### Scenario B: the standard change that took down the app
**Change 41513.** Mobile App, configuration update, standard, pre-approved. Deployed 22 November 2024 at 01:26. Not tested. Caused incident 50421 22.4 hours later: SEV1, 172 minutes. Logged "successful".

Under the new rules: refused at scheduling (TC-1.2), cannot use break glass because it is not an emergency (TC-4.4), and the outcome becomes "caused incident" (TC-10.3).

### Scenario C: the Saturday emergency
**Change 41539.** Ticketing and Admissions, configuration update, emergency. Requested Saturday 11 January 2025 at 13:53, deployed at 15:23 while the parks were open. Not tested. Rolled back. Incident 50428 began Monday 13 January at 06:28, **39.1 hours after deployment**.

This one record exercises nine cases: break glass with and without an approver (TC-4.1, TC-4.2), the follow-up test (TC-5.1 to TC-5.3), the venue notice (TC-6.1), the calendar (TC-7.1, TC-7.3), and the outcome when a rollback and an incident both happen (TC-10.4).

### Scenario D: three hotfixes and an "unknown"
**Incident 50324.** Point of Sale, 27 April 2023 at 19:54, closed as "unknown". In the 31 hours before it, three emergency changes went to Point of Sale, all titled "Cutover hotfix", all untested: 41151, 41152 and 41154. The last one deployed under three hours before the outage.

Under the new rules: all three are listed on the incident, newest first (TC-8.1), and it cannot be closed as "unknown" until someone records a review (TC-9.1, TC-9.2).

### Scenario E: either side of 40 hours
**Incident 50395** (Mobile App, 3 July 2024): the last change, 41428, deployed 39.7 hours earlier. It must be listed (TC-8.3).
**Incident 50251** (Point of Sale, 17 February 2022): the last change, 40881, deployed 41.8 hours earlier. It must not be listed, and the incident can be closed as "unknown" with no review (TC-8.2, TC-9.3).

## What the test data found

Looking for test records turned up four problems with the requirements. None would have been found by reading them.

| # | Finding | Evidence | What changes |
|---|---|---|---|
| 1 | **An earlier number was wrong.** Days 2, 3 and 5 said emergency changes deploy "about an hour" after the request. It is 90 minutes | Notebook step 2. The earlier query counted hour boundaries crossed, not elapsed time | Corrected in Days 3 and 5. NFR-1 rewritten around 90 minutes |
| 2 | **A smoke test costs no time today.** Tested and untested emergencies both take a median of 90 minutes | Notebook step 2: 66 tested, 125 untested, same median | Strengthens FR-4. The "no time to test" case may be rarer than the POS Manager believes |
| 3 | **The 40-hour window has almost no margin.** The longest gap between a change and its incident is 39.6 hours. Scenario C sits at 39.1 | Notebook step 5 | New open question: should FR-9 and FR-11 use 48 hours? |
| 4 | **"Next working day" leaves a weekend gap.** Scenario C deployed on a Saturday. Its follow-up test would be due Monday night, after the Monday morning incident | Scenario C | New open question for FR-6: should the deadline be 24 hours for venue-facing systems? |

A fifth point for the CIO: Scenario D shows three break-glass changes to one system in 31 hours. Nothing in the requirements limits that. US-11 will report it after the fact. Whether that is enough is her call.

## Defect and question log

| ID | Type | Item | Owner | Status |
|---|---|---|---|---|
| Q-1 | Question | 40 or 48 hours for FR-9 and FR-11? | Change Manager | Open |
| Q-2 | Question | Follow-up deadline for venue-facing systems | CIO | Open |
| Q-3 | Question | Is repeated break glass on one system acceptable with reporting only? | CIO | Open |
| C-1 | Correction | Emergency deployment time: 90 minutes, not 1 hour | Analyst | Fixed |

## What a new analyst gets wrong on day 9

**Inventing tidy test data.** The first version of TC-8.3 used a made-up change deployed "39 hours before" a made-up incident. It would have passed. Going to the data for a real one showed that real incidents sit at 39.1, 39.6 and 39.7 hours, right against the limit, and that the limit itself came from the data's maximum. The made-up case tested the code. The real case tested the requirement.

**Not rechecking your own earlier numbers.** The 90 minutes only surfaced because a test case needed the exact time. I had quoted "1 hour" for a week.

---

Previous: [Day 8, build the measure of success](day-08-build-the-measure-of-success.ipynb) | Next: [Day 10, readout](day-10-readout.md)
