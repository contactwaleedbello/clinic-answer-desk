# Stage 01: problem brief

Each claim is marked **told** (from the owner or the guide), **inferred** (our reasoning) or **unknown**.
No user research has been done. The clinic has confirmed nothing yet.

## The problem
Patients and staff at a private clinic ask questions that only the clinic can answer. Some answers are for everyone. Some, such as what staff are paid, are not. If everyone searches one place, a patient could be shown something meant for staff, or could learn that it exists.

**Wanted:** each person gets every answer they are allowed, and no sign of the ones they are not.

| Claim | Basis |
|---|---|
| A real private clinic exists and discussed a digital platform with the owner | Told |
| It offers online, physical and follow-up consultations, and refills | Told, in a proposal that was not carried out |
| It has reception, doctor, cashier, pharmacy and management work | Inferred from that proposal |
| Patients ask the same questions repeatedly | Unknown |
| Staff give different answers to the same question | Unknown |
| Anyone has been shown something they should not have seen | Unknown |

The last three matter most. The clinic conversation must test them.

## Who it is for
| Person | Trying to | Would go wrong if |
|---|---|---|
| Patient | Find out a price, place, rule or preparation step | They act on a wrong answer, or see internal information |
| Reception | Answer quickly and handle exceptions correctly | They guess, or promise something the clinic does not allow |
| Doctor | Check a clinical procedure of the clinic | They follow an old version |
| Manager | Control who sees what, and check what was seen | Someone who has left can still look things up |

**Not for:** people who are not registered, emergencies, or anyone wanting medical advice.

**Unknown:** languages used, how many patients are comfortable reading English, typical phones and connection quality. We assume phones and slow connections until told otherwise.

## Why it might be happening
These are guesses to test.

1. Answers live in people's heads or in chat messages. *False if* the clinic already has a written, shared source.
2. There is no agreed line between public and internal information. *False if* staff agree on what they would not tell a patient.
3. Access depends on who has a phone number or a login, not on their current job. *False if* there is a leaving process that removes access.

## Could something simpler work?
| Option | Good | Not enough because |
|---|---|---|
| Saved replies and a printed price list | Free, today | No record of who saw what. Nothing to revoke |
| Two documents, one public and one for staff | Simple and hard to leak | Every staff member sees everything internal. Copies outlive a job |
| A separate search for each role | Strong separation | Shared cards are copied several times and drift apart |
| One search that checks permission inside the query | One copy of each card. Access changes at once | Harder to build. One mistake in the query affects everyone |

For a very small clinic, two documents may honestly be enough. We build the fourth option because several roles share some cards and not others, and because access must end the moment a role does. If the clinic turns out to have one or two staff, this reasoning weakens and we must say so.

## Goals
| Goal | Measure | Now | Target |
|---|---|---|---|
| Nothing leaks | Leaks in ten cross-role attacks | Unknown | 0 |
| Nothing is hinted at | Refusals that reveal hidden information | Unknown | 0 |
| Access ends at once | Time from revocation to first refusal | Unknown | The next request |
| Answers fit the role | Same-question answers correct | Unknown | 5 of 5 |

## Not goals
Medical advice, booking, live payments, patient files, or replacing the staff who answer questions.

## Limits
- Submission on 8 January, assumed to be 2027.
- Free services only.
- One builder, with an AI assistant. The builder must be able to explain every file.
- Health information is sensitive personal data under Nigerian law, according to secondary sources. We avoid it entirely. A clinic using this for real would need its own legal advice.

## Main risks
| ID | Risk | Response |
|---|---|---|
| RK-1 | The clinic conversation does not happen | Approach another clinic if it has not happened by 26 December |
| RK-2 | The clinic declines to be used in a public project | Keep it anonymous, or change clinic |
| RK-3 | The clinic has fewer than three kinds of staff | Change clinic before cards are written |
| RK-4 | People type health details into the question box | Show a notice, use demo accounts, limit how long logs are kept |
| RK-5 | Someone reads an answer as medical advice | Keep such content out of the cards and say so on the page |
| RK-6 | The GitHub account is still exposed after an earlier attack on another repository | Nothing is pushed until the account is secured |

## Questions for stage 02
| ID | Question | Decides | Priority |
|---|---|---|---|
| RQ-1 | How do existing systems enforce permission during search, and how have they failed? | How the central query works | High |
| RQ-2 | How does filtering affect vector index results when a role can see very little? | The index | High |
| RQ-3 | How do products word a refusal without revealing that something is hidden? | The refusal | High |
| RQ-4 | How do clinics in Nigeria and elsewhere give patients this information today? | Whether this is useful, and which topics matter | High |
| RQ-5 | What do Nigerian data protection rules expect of a system like this? | Notices, log retention | Medium |
| RQ-6 | How do audit pages help a non-technical manager find what matters? | The audit page | Medium |

## Questions only the clinic can answer
They are listed in [business notes](../../business-notes.md). No amount of web research replaces them.
