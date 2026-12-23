# Design decisions

## 768 dimensions for embeddings
Google recommends 768, 1536 or 3072 for `gemini-embedding-001`. The default is 3072.
768 is the smallest of the three, which suits a knowledge base of about forty cards.
It costs some detail in each embedding. We have not measured how much.

## No vector index yet
The brief needs a query plan from before the index exists. The index comes in a later migration.

## Roles are never copied into the session
A session row holds the user and an expiry. A role copied in at login would outlive its removal.

## The database refuses a chunk without visibility
Ingestion will check this too. The constraint covers any code path that skips that check.

## Audit rows copy what they describe
Re-ingesting a card deletes its chunks. The log keeps the card slug, chunk position and distance
as they were, so it can still answer who saw what.

## Money is stored in kobo
Whole numbers avoid rounding errors.

## Still to decide, with evidence
Chunk size, distance threshold, top K, session length and rate limits.
