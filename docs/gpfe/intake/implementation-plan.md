# Implementation plan

Revision 2. **Proposed.** Each stage stops for approval. Production code starts at stage 09.

| Dates | GPFE stage | Output | Needs from the owner |
|---|---|---|---|
| 23 December | Intake, 01 Understand, 02 Discover | Approved baseline, problem brief, research ledger | Approvals. Contact the clinic |
| 24 December | 03 Synthesize, 04 Define | Findings, final PRD | Approvals |
| 25 December | Off | | |
| 26 December | 05 Architect, 06 Design taste | Screens, flows, three visual directions | Clinic conversation. Choose a direction |
| 27 December | 07 Design, 08 Systemize | Screen specs, tokens, final technical design | Approvals. Run the migration |
| 28 December | 09 Engineer, slice 1 | Sign in, roles, sessions | Review and explain back |
| 29 December | 09, slice 2 | Cards, chunker, ingestion | Confirm cards with their owners |
| 30 December | 09, slice 3 | Filtered search, refusal, answers | Review and explain back |
| 31 December | 09, slice 4 | Audit page, revocation | Approve stage 09 |
| 1 January | Off | | |
| 2 to 3 January | 10 Validate | Measurements, query plans, hardening checks | Run the measurements |
| 4 to 5 January | 11 Release | Live application, production fixes | Set secrets. Approve deployment. Clinic feedback |
| 6 to 7 January | 12 Improve | Readme, article, post, video | Record, publish, test the readme on someone |
| 8 January | Submit | | |

## If time runs short
Cut in this order: visual polish, the payments page, extra cards above forty.
Never cut: the filtered query, the refusal, the audit log, revocation, the measurements.

## Commits
Every working day needs real work committed. That gives fourteen possible days against a minimum of eight.

## Biggest risks
1. The clinic conversation slips. Cards cannot be confirmed without it. If it has not happened by 26 December, approach another clinic.
2. Design stages run over. They have two days in total.
3. The owner cannot explain the code. Each slice ends with the owner explaining it back.

## What can fail this project
Each row is checked at the end of every stage from 09 onwards, and all of them before submission. A failed row stops the work until it is fixed.

### Automatic fails and Section 1 rules
| Rule | How we avoid it | How we check it |
|---|---|---|
| A gym | The business is a clinic | Settled |
| A value copied from class: 0.2 threshold, 1,000 characters, top K of 2, 180 days | Every number is derived from our own measurements or agreed with the clinic | Each number has an entry in `docs/design-decisions.md`. If ours lands on a class value, the evidence must show why |
| A secret in git history, even if reverted | `.env` was ignored before the first real file. The repository stays local until the GitHub account is secured | Search the whole history before each push and before submission |
| A readme claiming something that does not exist | The status section is updated in the same commit as the feature | Try every claim on the live application |
| Measurements that cannot be reproduced live | One command per measurement | Rerun all of them before recording the video |
| Fewer than 20 commits or 8 days | Real work is committed on every working day. Dates are never altered | Count commits and days at each stage close |
| Not able to explain the code | The owner explains each slice back before the next one starts | Pick files at random on 5 January |
| A chatbot | The project is the permission filter. The question box is one part of it | Read the first sentence of the readme |
| An invented business or invented facts | Cards stay unconfirmed until the clinic confirms them | No unconfirmed card at submission |
| Anything that costs money | Free tiers only | Review every service in stage 08 |

### What makes Brief One weak
| Weakness | Our answer |
|---|---|
| Filtering after retrieval | One SQL query, R-09 |
| Two roles instead of three | Four roles, R-04 |
| A refusal that says restricted | One fixed refusal, R-10 |
| A role column | Role and permission tables, R-03 |
| No audit log | R-12 |
| No query plans | R-14 |

### What makes it incomplete
Missing any one of: repository, live application, article, LinkedIn post, video. No extension after 8 January.

### What loses marks
No defects named. A test where everything passed and nobody made it harder.
