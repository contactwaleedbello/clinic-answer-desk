# Project rules for the coding agent

## Propose and stop: migrations
The agent never runs a migration, against any database.
It prepares the SQL, explains it, then stops. Aliyu reads it and runs `npm run db:migrate`.
A migration that destroys data cannot be undone.
This covers `prisma migrate deploy`, `migrate dev`, `migrate reset` and `db push`.
`.claude/settings.json` also denies these commands.

## Data
- Never write real patient data anywhere. Patients and payments are synthetic.
- Never name the clinic, its staff or its owner in this repository.
- Never invent a clinic fact. Unknown content stays `UNCONFIRMED` until the clinic confirms it.
- Cards hold clinic information only. No diagnosis, treatment advice or claims of cure.

## Retrieval
- The permission filter lives inside the vector search SQL, never in application code after it.
- The caller comes from the server-side session. Roles are read from the database on every request.
- A refusal never reveals that restricted information exists.

## Numbers
Every threshold, limit, size and interval needs a reason in `docs/design-decisions.md`.
Do not reuse the class values.

## Honesty
The readme never claims something that does not work yet.

## Branches and merging
Each guide stage has its own branch, listed in `docs/schedule.md`.
Push and merge only when the stage is met and the checks in that file pass.
Always use a merge commit. Never squash, force push or change a commit date.
