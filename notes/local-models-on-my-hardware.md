# Tuning a local model on my PC

Date: 19 October 2026. Sources: a tuning record of that date and my notes on the local model setup from October 2026,
in a private repository.

## The question

How fast can a large open model run on my own graphics card, and which load settings matter?

## Method

LM Studio served a 27-billion-parameter model in a 1-bit build (prism-ml Bonsai 27B, Q1_0) on the Vulkan runtime, on
a 12 GB AMD card. I changed one load setting at a time and measured with a small benchmark script: an 8,000-token
prompt, then generation with one stream and with three at once.

## Numbers

| Load setting | Read an 8k-token prompt | Generate, 1 stream | Generate, 3 streams together |
|---|---|---|---|
| f16 key-value cache (baseline) | 66 s, about 120 tokens a second | 11.6 tokens a second | 32.6 tokens a second |
| q8_0 key-value cache | 80 s | about 13 tokens a second | 31.4 tokens a second |
| Micro-batch 1024 | 70 s | 12.1 tokens a second | 34.9 tokens a second |

While reading the prompt the graphics card ran at 85 to 90 per cent and the model runner's CPU use was about 1 per cent.
The model used about 6.7 GB of the 12 GB.

## What I decided

The thread count does not matter while a prompt is read, because the card does the work. The q8_0 cache made prompt
reading slower and was not needed, since the model fits. The real limit is the 1-bit kernels on AMD's Vulkan path,
not the settings. So tuning stopped there: the next gain would come from a different model, not a different setting.

## What did not work

- A load through the headless server once came up with an 8,192-token context and fewer threads, because it ignored
  the settings saved in the desktop app. Saving the settings as the model's own default for the server fixed it.
- This model always writes 130 to 200 tokens of reasoning first, and that cannot be turned off. With a small output
  limit, tool calls came back empty. The limit has to stay large.
- Reading a 3,000-token prompt took about 60 s on a first call. For long prompts the local model is slow.

## Left out

Addresses, file paths, the services the model sits behind, and the benchmark script.

## My part

I chose to try a local model first and set the thread count I wanted tested.

## The AI's part

Claude Code wrote the benchmark script, changed one setting at a time and recorded each run, and wrote the record
these numbers come from.
