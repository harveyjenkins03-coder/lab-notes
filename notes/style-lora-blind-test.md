# Training a style LoRA and testing whether it helped

Date of the test: 11 November 2026. Source: the test's working record and the commit that adopted the result, both
dated 11 November 2026, in a private repository.

## The question

My game's art is drawn in a strict pixel style. Would a LoRA trained on our own approved art bring generated drafts
closer to that style than the setup we already had?

I set the rule for a "yes" before any picture existed: I had to prefer ours on most rows of a blind page, no row could
show a training piece copied, and the takes had to follow their briefs at least as often as the current setup.

My standing rule is not to rent graphics cards. This test was an exception I ordered, with a cap of $10. The rule
stayed in place afterwards.

## Method

- Trainer: ostris/ai-toolkit. Base model: FLUX.2 klein Base 4B, licence Apache-2.0, so a LoRA trained on it and its
  outputs can be used commercially.
- Hardware and time: one rented RTX 6000 Ada. Two LoRAs were trained, in about 20 minutes each. The whole rented
  session ran about 1 hour 50 minutes.
- Comparison: the same briefs and seeds through four arms, the current setup and three configurations using our
  LoRA. 620 takes in all.
- Judging: a blind page with the arms lettered A to D and the key kept in a separate file. I picked a winner per row.
  The automated quality gates we use for finished art also scored every take.

## Numbers

The three rules, as the record has them:

| Rule | Outcome |
|---|---|
| I prefer ours on most rows | Met: ours won 17 of 26 rows |
| No row shows a training piece copied | Met: no copying was seen in a look at every row before my picks |
| Takes follow their briefs at least as often as the current setup | Not measured: the record has no count of brief-following per arm, so I cannot say whether this was met |

My blind picks over 26 rows:

| Arm | Rows won |
|---|---|
| Ours, configuration 1 | 12 |
| The current setup | 9 |
| Ours, configuration 2 | 3 |
| Ours, configuration 3 | 2 |

By kind of subject:

| Kind | Result |
|---|---|
| Human figures | 8 of 8 went to one of ours |
| Interface frames | 5 of 6 went to one of ours |
| Creatures | 7 of 8 went to the current setup |

The automated gates, sprites passing after the finishing step (with a reference image / without one):

| Arm | Passing |
|---|---|
| Current setup | 21 of 44 / 19 of 36 |
| Ours, configuration 1 | 19 of 44 / 19 of 36 |
| Ours, configuration 2 | 16 of 44 / 19 of 36 |
| Ours, configuration 3 | 12 of 44 / 18 of 36 |

## What I decided

I adopted our LoRA where it won on the blind page. A later test with a weaker setting did not change the creature
result, and I chose the current setup for creatures.

## What did not work

- Creatures. Ours made them boxy. A retrain would be needed before trying again.
- The gates. They showed no gain from our LoRA and did not predict which takes I picked. They are good at ordering
  takes and poor at judging appeal.
- Configuration 3, the larger of the two trained LoRAs, was not better than the smaller one.
- ComfyUI v0.22.3 logs six of the LoRA's keys as not loaded. The rest applies. This is noted, not fixed.

## Left out

The training data and its make-up, how the trained models are used in the art pipeline, the trained weights, every
config value, the trigger word, all prompts and seeds, and the pictures. The final bill is not in the written record,
so I do not quote one.

## My part

I ordered the test and set its budget. I chose the training data piece by piece, set the rule for a result before any
picture existed, made the blind picks and ruled on adoption.

## The AI's part

Claude Code prepared the training files and the trainer configuration, wrote the scripts for the rented machine, ran
the training and the comparison arms, built the blind page and its key, and wrote the change to the generation kit
with its tests.
