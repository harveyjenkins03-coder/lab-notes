# Lab notes

Short write-ups of things I measured while building my game, Errastra, and the tools around it: the question, what I
did, the numbers, what I decided and what did not work.

| Note | In one line |
|---|---|
| [Training a style LoRA and testing whether it helped](notes/style-lora-blind-test.md) | The LoRA I trained won for people and interface frames on a blind page, lost for creatures, and the automated gates did not see either. |
| [A rented graphics card against my own PC](notes/rented-gpu-vs-own-pc.md) | 1.8 s an image against 12.9 s for the same pictures, and an upgraded setup that a blind reviewer did not rate higher. |
| [Tuning a local model on my PC](notes/local-models-on-my-hardware.md) | Load settings measured one at a time, and why the limit was the model build, not the settings. |
| [A personal knowledge store on Postgres](notes/postgres-knowledge-store.md) | One writer, revisions, timed restores, and search that went from 0.71 to 0.82 recall without a reranker. |

Each note gives its dates and the kind of record its numbers come from. The records themselves are private. Where a
number was estimated rather than measured, the note says so. Where something was not checked, the note says that too.

## What is left out, and why

The notes name the tools, the base models and their licences, the trainer, the hardware, the time and the cost. They
leave out prompts, seeds, the trigger word, the training data and its make-up, how the trained models are used in the
art pipeline, model and LoRA settings, workflow graphs, the finishing step, the gate rules and the trained weights.
Those are the recipe for the game's look. They also leave out hostnames, addresses, ports and where anything runs,
which would map a live server.

## How this was made

I set each question, the budget and the rule for what would count as a result, made the judgements a person had to
make (blind picks, rulings), and approved each step. Claude Code, working under my direction, did most of the hands-on
work: it wrote the scripts and tests, ran the measurements and kept the records. It also drafted these notes from those
records. Each note was checked by a separate AI reviewer agent, then read by me, and is published only after I have
corrected and approved it. Each note ends with my part and the AI's part.

## Licence

All rights reserved. See [LICENSE](LICENSE).
