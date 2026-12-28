---
title: "Fermion Research compresses Inkling 2 Mini to 4.8 GB with Neutrino-2"
dek: "Fermion says its compressed reasoning model runs on a 16 GB MacBook Air and retains 98.8% of Inkling 2 Mini’s average benchmark score. Early users reported repeated commands during use."
---

Fermion Research released Neutrino-2 on December 23, 2026, packing the 26.4-billion-parameter Inkling 2 Mini reasoning model from Thinking Machines Lab into about 4.8 GB of downloadable weights.[^1][^5]
That is roughly a quarter of the 19.53 GB official Inkling 2 Mini release, according to Fermion’s launch report.[^1]
The launch supported local use on Apple silicon Macs and on Windows and Linux PCs with Nvidia GPUs from the Turing generation onward and at least 8 GB of video memory.[^4][^5]

## What the MacBook Air speed measures

In its launch tests on an M5 MacBook Air with 16 GB of memory, Fermion reported sustained generation of 102.1 tokens per second for structured output such as JSON, using an optional 131 MB helper that predicts tokens for the main model to verify.[^1][^5]
Fermion measured 80.5 tokens per second on math with the helper, 44.4 tokens per second on the GPU without it, and 17.3 tokens per second with the CPU alone.[^1]
Fermion also reported that its compressed cache held a full 131,072-token context on the same Mac while the model and context together used 6.3 GB of memory in compact mode.[^1]

## Science scores and repeated commands

Thinking Machines Lab’s November 20, 2026, launch described Inkling 2 Mini as a looped transformer, “running the middle layers of the model three times for every token.”[^2]
Fermion kept those repeated internal passes and compressed how the model stores its learned weights.[^1][^2]
Fermion’s launch evaluation put Neutrino-2 at 86.97% on average across nine benchmarks, versus 88.01% for the official release.[^1][^5]
The models tied on MATH-500, while Neutrino-2 scored 78.79% on the GPQA-Diamond science test, compared with 85.61% for the official weights.[^1]

Fermion reported zero repetition loops across its 11,689 evaluation prompts.[^1]
On December 26, 2026, Tom’s Hardware reported that a user logged the model issuing the same command 164 times over about 30 minutes.[^3]
Fermion’s December 28, 2026, server update added a detector that prompts the model to move on from repeated tool calls and disables tools for the turn if the loop persists.[^5]

## Free downloads and commercial terms

Fermion’s license allows free personal, research and educational use and gives organizations up to 30 days to evaluate the model.[^4][^6]
Free commercial use requires advance registration and applies to organizations that, together with their affiliates, had less than US$1 million in gross revenue in their latest fiscal year and have raised less than US$1 million in total funding.[^6]
