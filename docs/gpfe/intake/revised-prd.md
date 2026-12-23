# Revised PRD

Revision 2. **Proposed, waiting for approval.** Stage 04 approves the final version.

## Problem
Patients and staff at a private clinic ask one place for answers. Some answers, such as staff pay, must not reach patients. Most retrieval systems search first and check permission afterwards. By then the hidden text has already left the database.

## People
| Role | Needs |
|---|---|
| Patient | Quick, correct answers on services, prices, locations and rules |
| Reception | The same answers, plus how to handle exceptions |
| Doctor | The same answers, plus clinical procedures |
| Manager | Everything, plus who asked what, and control of access |

These roles are a draft until the clinic confirms them.

## Success measures
| Measure | Target |
|---|---|
| Leaks in ten cross-role attacks | 0 |
| Refusals that reveal hidden information | 0 |
| Time from revocation to first refusal | The next request. The gap is measured |
| Same-question answers correct for each role | 5 of 5 |

No result exists yet.

## Main screens
Sign in, ask, my payments, audit log, people and roles, password reset.

## Requirements

### R-01 The knowledge base describes a real clinic, kept anonymous.
- AC-001: Business notes hold real answers to the six questions.
- AC-002: No clinic, staff or patient name appears in the repository.
- AC-003: Every unconfirmed card is marked as unconfirmed.

### R-02 People can sign in, sign out and reset a password safely.
- AC-004: Passwords are hashed with Argon2id, trimmed and never lowercased.
- AC-005: Emails are lowercased at signup, login and reset.
- AC-006: Each sign-in creates a new token, and signing out deletes the session row.
- AC-007: A failed login never says which half was wrong.

### R-03 Permissions belong to roles, and people are assigned roles.
- AC-008: Roles, permissions and their join are separate tables.
- AC-009: One person can hold two roles.
- AC-010: No role is stored on the user or the session.

### R-04 At least three real roles see different parts of the knowledge base.
- AC-011: Roles and the category map are documented.
- AC-012: At least one card is visible to exactly one role.
- AC-013: The clinic has confirmed the map.

### R-05 The system records payments and, separately, each attempt.
- AC-014: One payment can hold several attempts.
- AC-015: All payment data is synthetic.

### R-06 There are at least forty single-topic cards.
- AC-016: Every card has a title, timestamp, owner, category, review interval and three sample questions.
- AC-017: Review intervals were agreed with the owner of the card.

### R-07 Every card and chunk states who may retrieve it.
- AC-018: Chunks carry the visibility of their card.
- AC-019: Ingestion fails if visibility is missing, and the database also refuses the row.

### R-08 Cards are chunked, embedded, checked and ingested by command.
- AC-020: Every chunk starts with its card title.
- AC-021: Embedding size is checked before anything is written.
- AC-022: Chunking runs through npm.

### R-09 One SQL query applies permission, threshold, order and limit.
- AC-023: No application code filters results after the query.
- AC-024: The user comes from the server-side session.
- AC-025: Changing the request body cannot change what is returned.

### R-10 A refusal never reveals that hidden information exists.
- AC-026: The response is identical when nothing matched and when a hidden card matched.
- AC-027: A test compares the two strings.

### R-11 Answers come only from chunks the caller may see.
- AC-028: The model receives no other chunks.
- AC-029: Each answer names the card it came from.
- AC-030: The project is not presented as a chatbot.

### R-12 Every question is logged, and a manager can read the log.
- AC-031: Each row holds caller, roles, question, chunks, distances and time.
- AC-032: Refusals are logged.
- AC-033: The page filters by person and date.
- AC-034: Other roles cannot open it.

### R-13 Removing a role ends that access on the next request.
- AC-035: A live session loses access without signing out.
- AC-036: No card is edited.

### R-14 The search is planned and indexed with evidence.
- AC-037: A query plan is saved before and after the index.
- AC-038: One paragraph in docs/performance.md explains the difference.
- AC-039: Synthetic rows used for the plans are labelled.

### R-15 The cross-role attack is measured.
- AC-040: Ten questions are asked as the lowest role.
- AC-041: The response and the raw query result are both recorded.
- AC-042: Leaks and revealing refusals are counted.

### R-16 The same-question test is measured.
- AC-043: Five questions are asked by two roles, with answers side by side.

### R-17 Revocation time is measured.
- AC-044: The gap between revocation and first refusal is recorded and is in the readme.

### R-18 Every threshold, size and limit is derived.
- AC-045: Each number has a reason or measurement on record.
- AC-046: A baseline is recorded before tuning.
- AC-047: Failures are recorded.
- AC-048: Each measurement reruns with one command.

### R-19 The application is live, seeded and usable by a stranger.
- AC-049: It works in a private window and on a phone.
- AC-050: There is a demo account for each role.
- AC-051: Three production faults are found, fixed and written down.

### R-20 The repository is public, clean and shows honest history.
- AC-052: At least twenty commits on at least eight days.
- AC-053: At least one merged branch.
- AC-054: Every commit message says what changed.
- AC-055: A search of the full history finds no secret.

### R-21 The readme and documents are complete and tested.
- AC-056: Seven sections in order, with a headline number near the top.
- AC-057: Real defects are named with file references.
- AC-058: The readme claims nothing that does not work, and its status section is honest.
- AC-059: Evidence files have names that say what they show, and terminal output is saved as text.
- AC-060: A person new to the project ran it from the readme.

### R-22 The article, post and video meet the guide.
- AC-061: Article of 1,200 to 2,000 words with two real prompts and one measurement.
- AC-062: Post under 200 words with one number, tagging Dev and Design HQ.
- AC-063: Video of 8 to 12 minutes in five parts, in the owner's voice, with a measurement run live.
- AC-064: The article has no em dashes, and the post does not say "excited to share".
- AC-065: The article and post both link to the repository and the live application.

### R-23 Every input is validated and sensitive endpoints are limited.
- AC-066: Every endpoint validates input on the server.
- AC-067: Login, signup and reset are rate limited with shared counters.
- AC-068: One direct request that bypasses the forms is recorded.

### R-24 The owner runs every migration.
- AC-069: The rule is written down and the agent is denied the commands.
- AC-070: The first migration output and a database inspector screenshot are saved.

### R-25 No health or confidential data reaches the model.
- AC-071: All patients are synthetic.
- AC-072: A notice asks people not to type health details.
- AC-073: Confidential figures are changed before ingestion.

### R-26 The application is accessible and works on small screens.
- AC-074: Every task works by keyboard.
- AC-075: Text contrast meets WCAG 2.2 AA.
- AC-076: No sideways scrolling at 360 pixels wide.

### R-27 Each part is understood by the owner before the next begins.
- AC-077: The owner explains each slice in their own words.
