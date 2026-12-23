# Schedule and workflow

The guide prints 8 January 2026, which had already passed when it was issued. Assumed to be 2027.
This replaces the dates in the approved GPFE plan, which gave measurement two days. The guide asks for four.

## How we work
- The guide's stages decide what gets shipped. Each stage has its own branch.
- GPFE is the process followed inside a stage: research, design, build, check.
- Commit small pieces of real work as they are done.
- When every item in a stage is met, push the branch, open a pull request and merge it.
- Use a merge commit, never a squash. A squash would erase the commits and days the guide counts.
- A stage that is not met is not merged as finished.

## Before every merge
1. Every item the guide lists for the stage is done, or named as missing.
2. The whole git history is searched for secrets.
3. The readme claims only what works.
4. The owner has explained the work back in their own words.

## Dates
| Dates | Guide stage | Branch | GPFE inside it |
|---|---|---|---|
| 23 December | 0 Schedule, 2 Repository | `foundation` | 01 |
| By 26 December | 1 Business conversation | `stage-1-business` | Feeds 01 to 04 |
| 24 December | 3 Data layer | `stage-3-data-layer` | 02 to 04 |
| 25 December | Off | | |
| 26 December | 4 Knowledge base | `stage-4-knowledge-base` | 05 to 08, kept short |
| 27 to 30 December | 5 Core of Brief One | `stage-5-permission-search` | 09 |
| 31 December, 2 to 3 January | 6 Measure | `stage-6-measurements` | 10 |
| 1 January | Off | | |
| 4 January | 7 Deploy | `stage-7-deploy` | 11 |
| 5 January | 8 Harden | `stage-8-harden` | 10 again, on the live application |
| 6 January | 9 Readme | `stage-9-readme` | 12 |
| 6 to 7 January | 10 Article, post, video | `stage-10-write-up` | 12 |
| 8 January | Submit | | |

Database and backend work may start before the GPFE design stages are approved. Screens may not.

The `foundation` branch also holds a draft schema. It has not been applied. Stage 3 finishes it.
