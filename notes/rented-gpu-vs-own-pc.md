# A rented graphics card against my own PC for ComfyUI

Date of the test: 9 November 2026. Source: the test's record of that date, in a private repository.

## The question

Would a rented graphics card make the game art we generate better, or only faster? And what would it cost?

My standing rule is not to rent graphics cards. This test was an exception I ordered, with a first budget of $5, and
the rule stayed in place until I had seen the results. It stayed after them too. Two days later I made one more
exception, for the LoRA test in the next note.

## Method

- My PC: an RX 7700 XT with 12 GB. The rented machine: an RTX A6000 with 48 GB, on RunPod's Secure Cloud, at $0.61 an
  hour.
- Model: FLUX.2 klein 4B (Apache-2.0) in ComfyUI v0.22.3.
- Four columns: the PC as it is; the rented card with the same model and settings; the rented card with the base
  model and its template's default settings ("upgraded"); and the upgraded run with an approved piece as a reference
  image.
- The same 13 jobs in each column: icon sheets, enemy sprites, ground tiles and an interface frame. On the PC that
  made 52 takes: 4 icon sheets, 28 sprites, 16 tiles and 4 frames. The upgraded columns ran two seeds, so they made
  twice as many.
- Measured per column: time per image from ComfyUI's own execution history, the pass rate of our quality gates, and a
  blind review by a fresh AI agent shown only shuffled rows labelled A to D.

Keeping the rented machine safe was part of the method. ComfyUI on it listened only on its own loopback address and
was reached through an SSH tunnel. No API key or token went onto it. Every model file was checked by SHA-256 against
the PC's copy before any job ran. One download did not match and was refused; the right file came from a different
official repository. At the end I shut the machine down, and the tunnel was confirmed dead from the PC.

## Numbers

Time and cost:

| | PC | Rented, same setup | Rented, upgraded | Upgraded with reference |
|---|---|---|---|---|
| Takes | 52 | 52 | 104 | 104 |
| ComfyUI time | 671 s | 96 s | 829 s | 976 s |
| Per image | 12.9 s | 1.8 s | 8.0 s | 9.4 s |
| Rendering cost at $0.61 an hour | none | $0.016 | $0.140 | $0.165 |

Our quality gates, after the finishing step. The gates judge single icons, so each icon sheet take is cut into eight
icons first: 4 sheets give 32 icons. The frame is not gated.

| | PC | Rented, same setup | Rented, upgraded | Upgraded with reference |
|---|---|---|---|---|
| Icons passing | 10 of 32 | 10 of 32 | 10 of 64 | 12 of 64 |
| Sprites passing | 3 of 28 | 1 of 28 | 1 of 56 | 1 of 56 |
| Tiles passing | 5 of 16 | 6 of 16 | 21 of 32 | 14 of 32 |

The blind reviewer, takes judged acceptable:

| Kind | PC | Upgraded | Upgraded with reference |
|---|---|---|---|
| Enemy sprites | 19 of 28 | 19 of 56 | 18 of 56 |
| Icon sheets | 3 of 4 | 1 of 8 | 0 of 8 |
| Tiles | 8 of 16 | 10 of 32 | 9 of 32 |
| Frame | 2 of 4 | 4 of 8 | 5 of 8 |
| All | 32 of 52 | 34 of 104 | 32 of 104 |

The rented "same setup" column made the same pictures as the PC, and the reviewer scored it the same, 32 of 52.

The whole rented session ran about 49 minutes, roughly $0.50 by the clock. The real figure was read from the
provider's page and is not in the written record.

## What I decided

The rented card made the same art about seven times faster. The upgraded model made twice as many takes, but for
enemies, icons and tiles the blind reviewer found a smaller share of them acceptable. In number it was level on
enemies, down on icons and up by one or two tiles. Our gates passed far more upgraded tiles (21 of 32 against 5 of 16), and the
reviewer did not agree with them. A reference of the same kind helped the frame. So I did not spend a further $45 on
the test.

## What did not work

- Our older generation check passed every take ever made, including ones I had rejected by eye. A pass rate from that
  check could not tell one machine from another. The stricter gates and a look at every take were needed, and even
  the stricter gates disagreed with the reviewer on tiles.
- Eight days earlier the same kinds of icon job on my PC had taken two to three times longer. On the test day they
  did not, so the earlier slowness was not the card's limit. Part of the case for a bigger card had rested on a
  slowdown that was not the card's fault.
- The blind reviewer could tell rows of eight from rows of four, and it saw that the PC and the rented "same setup"
  pictures were identical. Blind, but not perfectly blind.
- Not tested: Qwen-Image, or any second upgraded model.

## Left out

Prompts, the ComfyUI graphs, the LoRA and model settings, the finishing step and the gate rules.

## My part

I set the question, the budget and the rule. I started and shut down the rented machine and read the bill. I
watched the PC run and ruled on the result.

## The AI's part

Claude Code read the existing pipeline and listed its gaps, built a scratch copy of the generation kit that could talk
to a tunnelled machine and check file hashes (19 tests), ran the four columns, scored them, set up the blind review
and wrote the record.
