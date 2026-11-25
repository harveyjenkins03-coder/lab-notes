# A personal knowledge store on Postgres

Dates: 27 October to 15 November 2026. Sources: two stage reports of 27 October, a sources report of 14 November and
a retrieval quality report of 15 November 2026, all in a private repository.

## The question

I keep design notes, decisions and lessons from my projects in a searchable store that AI agents and I both read. It
started as a SQLite file on my PC. Could it move to Postgres without losing anything, keep working when the database
cannot be reached, and find the right document often enough to be worth asking?

## What was built

- **One writer.** Only a small HTTP service writes to the database. Every change is also written to an append-only
  change log whose rows are hash-chained, so a rewritten row would be found. Clients hold scoped tokens; a read-only
  token is refused if it tries to write.
- **Migrations.** Numbered SQL files, five so far, applied by the service. Tests run against a throwaway database.
- **Whole-or-nothing writes.** Each operation in a push is applied as one unit: it lands whole or not at all.
- **Revisions.** A changed source file becomes a new revision of its document. A file that disappears is marked
  retired and hidden from search, never deleted. A temporary failure, such as a missing folder, must never retire
  anything; tests prove it.
- **Search.** Postgres full-text search and pgvector similarity, each giving a ranked list, merged by reciprocal rank,
  with at most two chunks per document.
- **An offline copy.** The PC keeps a mirror and a send queue. Writes made while the database cannot be reached wait
  in the queue and go out on the next sync round.
- **Restore drills.** A restore from backup is run and checked, not assumed.
- **A labelled question set.** 74 questions. 65 of them have an answer in the store and are labelled with the document
  that answers it; the other 9 have no answer there.

## Numbers

Moving the data, 27 October 2026: 268 records moved to the service under their old ids. The PC's copy matched exactly,
with 0 conflicts.

Restores, 27 October 2026: restored from backup in 7 s, and in 11 s after the move. A point-in-time restore aimed at
the moment before a table was dropped on purpose stopped there, and the marker row was back.

Search quality, 15 November 2026, scored over the 65 questions that have an answer. Recall@5 is the share whose
document is in the first five results; MRR@10 is the mean of one over its rank in the first ten. Latency is measured
end to end from the client.

| | Recall@5 | MRR@10 | Median | 95th percentile |
|---|---|---|---|---|
| Full text alone, baseline | 0.52 (34 of 65) | 0.33 | 2,836 ms | 3,497 ms |
| Merged, baseline | 0.71 (46 of 65) | 0.58 | 3,338 ms | 3,985 ms |
| Merged, after the changes below | 0.82 (53 of 65) | 0.63 | 763 ms | 1,051 ms |

Three changes did most of it. Storing the full-text index instead of computing it per query took one query from
2,270 ms to 82 ms inside the database. A small boost for my own recorded decisions lifted recall@5 from 0.71 to 0.75
(49 of 65). Titling each note with its own one-line description then lifted recall on the 44 decision questions from
0.75 to 0.82 (33 to 36 of 44).

## What I decided

The design called for a reranker if recall@5 stayed under 0.80. It reached 0.82, so the reranker stays unbuilt.

## What did not work

- Search was slow before anyone noticed: 2.8 s at the median for full text alone. The cause was the ranking
  recomputing the text index for every matching row at query time.
- A scheduled job ran code before its review. Changes here are checked by a separate AI reviewer agent, then read by
  me. The job ran from the working folder, not from the last reviewed commit, and queued 424 documents from a
  half-finished change. It was switched off within four minutes. The rule now is that the job is disabled before
  anyone edits a module it runs. The same mistake had happened once before, two days earlier.
- The plan's restore steps were in the wrong order, so recovery would have stopped short. The drill found it.
- A timing bug in sync: writes re-queued after a restore waited a whole extra round. The restore test failed four times
  in six before the fix and passed eight in eight after it.
- A secret check on incoming files refused 242 of 462 on false alarms. It now refuses only high-confidence secrets.
- 12 of the 65 answerable questions are still missed in the top five. There is no cut-off yet for saying that nothing
  relevant was found, because the scores of correct answers were not recorded.

## Left out

Where the database runs, how it is backed up, the stored content, the questions themselves and the token scheme.

## My part

I asked for the move, approved each stage, ruled on the reranker gate, spot-checked ten questions of the labelled set
drawn with a fixed seed, and approved each deploy.

## The AI's part

Claude Code wrote the service, the migrations, the sync and the tests, ran the drills, drafted the question set (a
second agent with a fresh context then checked it and changed 31 questions), and wrote the reports.
