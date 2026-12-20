---
title: "Meta releases Muse Glimmer 1.5 under Apache 2.0 for local coding agents on single GPUs"
dek: "Meta's 29.6-billion-parameter multimodal model pairs a 1-million-token context window with 4-bit quantization and a local inference engine, while independent tests on December 18–20, 2026 examine its speed, memory use and accuracy."
---

On December 18, 2026, Meta released Muse Glimmer 1.5, an open-weight model for coding agents and tool use on consumer hardware, publishing its weights under the Apache 2.0 license on Hugging Face and its developer platform.[^1][^2]
Built by Meta Superintelligence Labs on the same 29.6-billion-parameter dense architecture as Muse Glimmer 1.0, it adds a roughly 1.8-billion-parameter perception encoder for text, image and video inputs, has a February 28, 2026 knowledge cutoff and lacks audio support.[^2]
Meta says the model achieves "best-in-class agentic and coding performance on a Mac or PC with a single consumer GPU" while fitting a 1-million-token window in 32 GB of RAM with 4-bit KV-cache quantization.[^1]

## Coding benchmarks rise, while knowledge accuracy trails

Meta's table, comparing Muse Glimmer 1.5 at its default `xhigh` reasoning setting against Glimmer 1.0 at `high`, raises DeepSWE v1.1 scores from 4.4 to 74.1 and Terminal-Bench 4.1-AA from 0.5 to 34.9, ahead of Alibaba's Qwen4-35B-A3B at 63.0 and 21.2.[^1][^2]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
Meta also points developers to llama.cpp, which supports CPU-only, mixed CPU and GPU, and full GPU execution; the runtime and hardware chosen affect how the model can be deployed locally.[^7]
<!-- /add -->
Artificial Analysis ranks Muse Glimmer 1.5 at 31 on its Intelligence Index v5.1, above the 17 median for open-weight models between 4 billion and 40 billion parameters, using 74,500 output tokens per task versus an 87,700 median.[^3]
Artificial Analysis recorded 34.8% on Terminal-Bench 4.1, 26.2% on FrontierCode-AA 2.0 and 54.7% on AutomationBench-AA v1.5, below the 65.0 figure Meta listed on AutomationBench-AA.[^3][^1]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
Meta describes speculative decoding as using a smaller draft model to propose candidate tokens for verification by the full model.[^7]
<!-- /add -->
On AA-Omniscience v1.1, which tests factual accuracy, Meta's model card lists minus 5.9 against Qwen4-35B-A3B's 2.0, while Artificial Analysis measures 20.90% accuracy and a 66.08% non-hallucination rate.[^2][^3]

## What 1 million tokens and DFlash-2 cost on an A100

Alongside full-precision BF16 weights, Meta released INT4 and NVFP4 checkpoints trained with quantization-aware distillation and paired with DFlash-2 drafters, estimating 22.1 GiB and 21.8 GiB for weights plus a 1-million-token KV cache before 2.5 GiB to 3.5 GiB of runtime buffers.[^1][^2]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
Meta says a 24 GiB GPU can fit a 512,000-token context, or a million tokens if the vision encoder is offloaded to the CPU; its memory estimates exclude compute and activation buffers.[^1]
<!-- /add -->
In December 20, 2026 tests on a 40 GB Nvidia A100 using a 4-bit GGUF build, the Japanese outlet AI解読局 measured 167.9 tokens per second with DFlash-2, up from 52.0 without drafting but below the 218.8 tokens per second on Meta's A100 chart.[^4][^1]
Both Muse Glimmer 1.5 and Qwen4-35B-A3B fixed all five bugs across two runs on AI解読局's coding task, with Glimmer finishing in 156 seconds and 186 seconds versus 393 seconds and 383 seconds for Qwen4.[^4]
Given 1,008,634 tokens on the A100, Muse Glimmer 1.5 answered all six retrieval questions correctly using 28.4 GB to 28.8 GB of GPU memory, roughly 10 GB less than Qwen4-35B-A3B, but took about 28.5 minutes to read the prompt versus 10 minutes and 15 seconds for Qwen4.[^4]

## Local runtimes, 4-bit trade-offs and open-weight limits

Meta also open-sourced `muse-inference` on GitHub, a local server using PyTorch, ExecuTorch and Helion that supports Apple silicon on macOS 26.2 or newer and Linux with Nvidia CUDA 13.2 or AMD ROCm 10.0, omitting Windows.[^1][^5]
Testing 13 self-made GGUF builds on December 19, 2026, local-app maker Atomic Chat found its 15.22 GB `IQ4_XS` file matched BF16 top tokens 95.668% of the time and reached 68.3 tokens per second on an A100.[^6]
Atomic Chat warned that running an F16 vision projector on CUDA caused repeated characters on images until switching to BF16 or CPU offloading.[^6]
Meta says the model refused 98.3% of jailbreaks on an internal cyber test, while cautioning that modifying open weights can weaken safeguards and recommending human confirmation before irreversible actions.[^2]
