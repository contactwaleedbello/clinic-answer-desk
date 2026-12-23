# Revised technical design

Revision 2. **Proposed.** Stage 08 approves the final version.

## Stack
| Choice | Why, against the alternative |
|---|---|
| Next.js and TypeScript | One codebase for pages and server routes. A separate API adds a second deployment |
| PostgreSQL with pgvector | Roles and vectors share one database, so one query can check both. A separate vector store could not join to live roles |
| Prisma 6 | Already used in class. Its newest default release is still a release candidate |
| Raw SQL for retrieval | Prisma has no vector type. The central query should also be readable as SQL |
| Gemini free tier | Named by the guide |
| Argon2id | Named by the guide, and already used in class |
| Vercel and a hosted Postgres with pgvector | Managed hosting is the expected answer. The database provider is chosen in stage 08 |

## The central query
```sql
SELECT ch.id, ch.position, c.slug, ch.content,
       ch.embedding <=> $question AS distance
FROM chunks ch
JOIN cards c ON c.id = ch.card_id
WHERE ch.embedding <=> $question < $threshold
  AND EXISTS (
    SELECT 1
    FROM user_roles ur
    JOIN role_permissions rp ON rp.role_key = ur.role_key
    WHERE ur.user_id = $user
      AND ur.role_key = ANY (ch.visibility)
      AND rp.permission_key = 'read:' || c.category
  )
ORDER BY distance
LIMIT $k;
```
`$user` comes from the server-side session. Roles are read as the query runs, so a removed role has no effect after its removal.

## Request path
1. Look up the session and get the user.
2. Validate the question.
3. Embed the question.
4. Run the central query.
5. No rows: return the fixed refusal. The model is not called.
6. Rows: ask the model to answer from those chunks only. If it cannot, return the same fixed refusal.
7. Write the audit row, then respond.

## Risks
| Risk | Response |
|---|---|
| A vector index filters after it scans, so a narrow role may get too few results | Test pgvector's iterative scan. Compare with the unindexed result |
| Forty cards are too few for Postgres to use an index | Measure on a larger synthetic set in a separate local database, and label it |
| Google may use free-tier content, and says not to submit sensitive or confidential information | Change every confidential figure. Tell users not to type health details |
| Questions in the audit log may contain health details | Show the notice. Use demo accounts only. Set a retention period in stage 08 |
| The model reveals something in its wording | It only ever receives permitted chunks, and never writes the refusal |
| Rate-limit counters in memory fail on serverless hosting | Keep the counters in Postgres |

## Work already done
A schema and first migration exist on the `foundation` branch. They were written before this process started.
They are input to stage 08, not approved design. The migration has not been run by the agent.
