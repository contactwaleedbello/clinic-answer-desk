# Traceability

Revision 2. **Proposed.** Every obligation found in the two source documents, and what happens to it.

CAP is the capstone guide. PRO is the earlier clinic proposal.

| ID | Source | Obligation | Outcome | Requirement | Decision |
|---|---|---|---|---|---|
| OB-01 | CAP p1 Dates; p26 When | Submit on 8 January 2026, no extensions | change | R-19 | DEC-06 |
| OB-02 | CAP p1 1.1 | Not a gym. Logins, money, records and repeated questions | retain | R-01, R-05 | DEC-01 |
| OB-03 | CAP p2 1.2 | Not a chatbot | retain | R-11 |  |
| OB-04 | CAP p2 1.3 | Real domain. Names and figures may change | retain | R-01 |  |
| OB-05 | CAP p2 1.4 | Nothing that costs money | clarify | R-19, R-25 |  |
| OB-06 | CAP p2 1.5; p27 | No number copied from class | retain | R-18 |  |
| OB-07 | CAP p3 How to choose | Choose a brief and post it by 22 December | clarify | R-04 | DEC-02 |
| OB-08 | CAP p3 Stage 0 | Write a schedule with rest days | retain | R-20 |  |
| OB-09 | CAP p4 Stage 1 | Thirty-minute conversation with six questions, saved as notes | retain | R-01 | DEC-07 |
| OB-10 | CAP p4 Stage 2 | Public repository, empty first commit, ignore file first, work on a branch | retain | R-20 |  |
| OB-11 | CAP p4 Stage 3.3 | Users, sessions, money, attempts, cards and chunks tables | retain | R-02, R-05, R-08 |  |
| OB-12 | CAP p4 Stage 3.4 to 3.7 | pgvector, embedding column, first migration and evidence | retain | R-08, R-24 |  |
| OB-13 | CAP p5 | The agent never runs migrations | retain | R-24 |  |
| OB-14 | CAP p5 Stage 4.1 to 4.4 | Forty cards with full details and sample questions | retain | R-06 |  |
| OB-15 | CAP p5 Stage 4.5 to 4.9 | Chunk with title, verify embeddings, ingest | retain | R-08 |  |
| OB-16 | CAP p5 Stage 6 | Baseline first, show method, record failures | retain | R-18 |  |
| OB-17 | CAP p5 to 6 Stage 7 | Deploy on managed hosting, find three production faults | retain | R-19 |  |
| OB-18 | CAP p6 Stage 8.1, 8.2, 8.5, 8.6 | Safe passwords, emails, errors and sessions | retain | R-02 |  |
| OB-19 | CAP p6 Stage 8.3, 8.4, 8.8, 8.10 | Validation, rate limits, protected routes, direct request test | retain | R-23 |  |
| OB-20 | CAP p6 Stage 8.7 | Identity from the session, never the request body | retain | R-09 |  |
| OB-21 | CAP p6 Stage 8.9; p21; p27 | No secret anywhere in git history | retain | R-20 |  |
| OB-22 | CAP p6 Stage 9 | Seven-section readme, tested on a real person | retain | R-21 |  |
| OB-23 | CAP p6 Stage 9.5 | Numbers near the top, though listed fifth | clarify | R-21 |  |
| OB-24 | CAP p8 Step 1 | Three or more real roles, a category map, one card for one role | retain | R-04 |  |
| OB-25 | CAP p8 Step 2 | Role, permission and join tables, assigned separately | retain | R-03 |  |
| OB-26 | CAP p8 Step 3 | Visibility on every card and chunk, ingestion fails without it | retain | R-07 |  |
| OB-27 | CAP p8 Step 4.1 | Retrieval receives the caller's role from the session | clarify | R-09 |  |
| OB-28 | CAP p8 Step 4.2 to 4.4 | Filter, similarity, threshold and limit in one query | retain | R-09 |  |
| OB-29 | CAP p8 to 9 Step 5 | Query plans before and after an index, explained | clarify | R-14 |  |
| OB-30 | CAP p9 Step 6 | Identical refusal that never says restricted | retain | R-10 |  |
| OB-31 | CAP p9 Step 7 | Audit log of questions and refusals, with a filtered page | retain | R-12 |  |
| OB-32 | CAP p9 Step 8 | Revocation on the next request, checked every request | retain | R-13 |  |
| OB-33 | CAP p9 | Cross-role attack with ten questions | retain | R-15 |  |
| OB-34 | CAP p9 to 10 | Same-question test with five questions | retain | R-16 |  |
| OB-35 | CAP p10 | Revocation timing in the readme | retain | R-17 |  |
| OB-36 | CAP p10 | Both query plans saved as text | merge | R-14 |  |
| OB-37 | CAP p21 Deliverable 1 | Docs and evidence folders, twenty commits, eight days, one merged branch | retain | R-20, R-21 |  |
| OB-38 | CAP p21 Deliverable 2 | Live, seeded, demo credentials in the readme | retain | R-19 |  |
| OB-39 | CAP p21 to 22 Deliverable 3 | Article | retain | R-22 |  |
| OB-40 | CAP p22 to 23 Deliverable 4 | LinkedIn post | retain | R-22 |  |
| OB-41 | CAP p23 Deliverable 5 | Video | retain | R-22 |  |
| OB-42 | CAP p27 | Name real defects | retain | R-21 |  |
| OB-43 | CAP p26 to 27 | Be able to explain any file line by line | retain | R-27 |  |
| OB-44 | PRO s4.6 | Reception, doctor, cashier, pharmacy and super admin roles | change | R-04 | DEC-05 |
| OB-45 | PRO s4.4, 4.7 | Returning patients identify themselves by patient ID | change | R-02 | DEC-04 |
| OB-46 | PRO s4.1 | Marketing website | defer | none | DEC-03 |
| OB-47 | PRO s4.2, 4.3 | Online and physical booking by slot and location | defer | none | DEC-03 |
| OB-48 | PRO s4.5 | Digital patient files | defer | none | DEC-03 |
| OB-49 | PRO s4.6 | Doctor, cashier and pharmacy workflow screens | defer | none | DEC-03 |
| OB-50 | PRO s4.7 | Refill requests | defer | none | DEC-03 |
| OB-51 | PRO s4.8 | Online payment gateway | change | R-05 | DEC-09 |
| OB-52 | PRO s8 | WordPress hosting and booking plugin | remove | none | DEC-03 |
| OB-53 | PRO s4.2, 4.3, 4.7 | Services, locations, schedules and refill process as information | change | R-06 | DEC-03 |
| OB-54 | CAP p6 Stage 9.2; p26; p27 | The readme never claims something that does not work | retain | R-21 |  |
| OB-55 | CAP p10 Weak version | No filter after retrieval, two roles, revealing refusal, role column, missing audit log or missing plans | retain | R-03, R-04, R-09, R-10, R-12, R-14 |  |
| OB-56 | CAP p20 Section 5 | All five deliverables, or the capstone is incomplete | retain | R-19, R-20, R-22 |  |
| OB-57 | CAP p5 Stage 6.2; p27 | Every measurement can be reproduced live | retain | R-18 |  |

## Conflicts

| ID | Conflict | Proposed resolution |
|---|---|---|
| CF-01 | One step takes the role from the session. Another forbids a role copied into it. | DEC-12 |
| CF-02 | The proposal identifies patients by a typed ID. The guide forbids identity from the request. | DEC-04 |
| CF-03 | The proposal names five staff roles that nobody has confirmed. The guide needs real ones. | DEC-05 |
| CF-04 | The proposal needs a live payment gateway. The guide allows nothing that costs money. | DEC-09 |
| CF-05 | Cards need real named owners, but the repository is public. | DEC-08 |
| CF-06 | Real clinic content would be sent to a free service that asks for no confidential information. | DEC-08 |

## Decisions

| ID | Decision | Reason | Status |
|---|---|---|---|
| DEC-01 | A private clinic is the business. | The owner chose it on 22 December 2026. | approved |
| DEC-02 | Build Brief One, retrieval that knows who is asking. | A clinic has several kinds of staff who may see different things. The evidence is clear: something leaked or it did not. | proposed |
| DEC-03 | Leave out the marketing site, booking, refills, payment gateway, clinical files and WordPress. | They belong to a different product and would take time from the part worth most marks. | proposed |
| DEC-04 | Identify patients by signing in, not by typing a patient ID. | Anyone who knows an ID could pose as that patient. The guide requires identity from the session. | proposed |
| DEC-05 | Start with four roles. Add cashier and pharmacy only if separate people do those jobs. | Fewer roles are easier to prove correct. The clinic must confirm. | proposed |
| DEC-06 | Treat the deadline as 8 January 2027. | The printed 2026 date had already passed. The cohort should confirm. | proposed |
| DEC-07 | Build before the clinic conversation, with unconfirmed content marked. | The owner asked to proceed on 23 December 2026. The conversation is still required by the guide. | approved |
| DEC-08 | Keep the clinic anonymous and change every confidential figure. | The repository is public and free-tier model input may be used by Google. | proposed |
| DEC-09 | Record payments and attempts with synthetic data only. | The guide needs the tables. It does not need real payments. | proposed |
| DEC-10 | Write the GPFE stage posts and articles as private drafts. Publish only the one article and one post the guide asks for. | GPFE drafts twelve posts and three articles. The capstone marks one of each. | proposed |
| DEC-11 | Meet accessibility and small-screen needs even though the guide does not ask for them. | The guide tests the live link from a phone, and patients will mostly use phones. The phone use is an assumption. | proposed |
| DEC-12 | The session holds the user. Roles are read from the database on every request. | This is the only reading that satisfies both steps of the guide. | proposed |
