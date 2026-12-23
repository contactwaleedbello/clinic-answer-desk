# Revised scope

Revision 2. **Proposed, waiting for approval.**

## Objective
Build and deploy a clinic knowledge search where the permission check happens inside the search query. Prove it with measurements anyone can rerun.

## In scope
- Sign in, sign out and password reset.
- Four roles backed by real permission tables: patient, reception, doctor, manager.
- At least forty knowledge cards, each with an owner, category, review interval and list of roles.
- One search query that filters by permission and ranks by similarity.
- One refusal message, whatever the reason for refusing.
- An audit log and a page to read it.
- Granting and revoking roles, effective on the next request.
- A small payment record with its attempts, using synthetic data.
- The guide's measurements, documents, article, post and video.

## Out of scope, with reasons
| Left out | Why |
|---|---|
| Marketing website | Does not touch the engineering problem |
| Consultation booking and refill requests | A second product. The desk explains how to book instead |
| Online payment gateway | Payments are recorded, not taken |
| Clinical notes and patient files | Health data. Not needed to prove the point |
| WordPress | Cannot carry the filtered search in the stack the guide names |
| Medical advice | Unsafe. Cards cover clinic information only |

## Constraints
- Submission on 8 January, assumed to be 2027. No extensions.
- Nothing that costs money.
- The clinic is anonymous. No real patient data.
- The owner runs every migration.
- The owner must be able to explain every file.

## Assumptions the clinic must confirm
- The four roles match the people who work there.
- The access map is right.
- Every price, rule and location on a card.
- They agree to be the basis of a public project.
