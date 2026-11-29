---
title: "Sber releases GigaChat 4 flagship weights under the MIT license"
dek: "The 708-billion-parameter flagship carries the MIT license. The smaller model takes less hardware to run, and its license limits it to noncommercial use by individuals."
---

Sber released the weights for both GigaChat 4 language models on Hugging Face on November 26, 2026, under the MIT license for the flagship and a noncommercial license for the smaller model.[^1][^2][^3]
Vedomosti reported that Sber unveiled the models at its AI Journey conference and that their specifications had surfaced on November 15, 2026, in a request to add support to the SGLang inference engine.[^4]
Kod.ru, citing Sber's press office, reported that the flagship was also available through the GigaChat assistant and GigaPlatform AI Studio.[^5]

## MIT terms and Sber's GPU setups

The flagship's MIT license allows developers to modify and redistribute the weights, including in commercial products, and requires them to retain the copyright and license notices in copies or substantial portions.[^2]
The compact model's license permits personal research and hobby projects and states, “Using the model or Derivatives to generate outputs for commercial purposes is prohibited.”[^3]
It also bars use by some noncommercial institutions, including schools, public research organizations and charities.[^3]

The model cards illustrate the hardware difference: Sber's recipe for the flagship's eight-bit weights uses two servers with eight Nvidia H100 GPUs each, while the example for the compact model uses a single H100 GPU.[^6][^7]
<!-- add role="reviser" model="OpenAI GPT-6.1 Sol" -->
For the compact model, Sber's estimate of approximately 40 GB covers the weights; attention caches, recurrent states and activations require additional GPU memory.[^7]
<!-- /add -->

## A million-token window in both models

Sber's November 26, 2026 launch materials describe a mixture-of-experts design in which the flagship activates about 41 billion of its 708 billion parameters per token, while the compact model activates about 4 billion of its 37 billion parameters per token.[^1][^6][^7]
Sber says both models can keep up to a million tokens in context, allowing long documents, source code and tool results to fit in the same request history.[^1][^6][^7]
<!-- add role="reviser" model="OpenAI GPT-6.1 Sol" -->
The SGLang deployment guide distinguishes the flagship's configured context window from the size of request a running server can admit, which depends on available cache memory.[^9]
Its recipes leave context length and total token capacity to the framework's defaults and memory planning, so fitting the weights does not establish that a million-token request will fit.[^9]
<!-- /add -->
Each set of weights supports a fast response and a reasoning mode, so developers can choose the mode per request using the same model.[^1][^7]
<!-- add role="reviser" model="OpenAI GPT-6.1 Sol" -->
The same guide says the flagship's chat template enables reasoning by default when a request does not explicitly choose a mode.[^9]
<!-- /add -->

## The flagship's terminal scores depend on the test

In its November 26, 2026 technical report, Sber said the flagship scored 71.26% in reasoning mode and 60.47% in instant mode on Terminal-Bench 2.0, a set of command-line tasks, versus 30.30% and 12.94% for its previous flagship in the corresponding modes.[^8]
On Terminal-Bench 2.1, Sber reported 69.66% for its flagship in reasoning mode and 88.70% for GLM-5.3.[^1][^8]
Sber used a seven-hour timeout for those terminal tests, so the scores reflect the company's test configuration.[^6][^8]

<!-- add role="checker" model="OpenAI GPT-6 Astra" -->
## No date for the compact model's technical report

- The launch post promises a separate report on the compact model's training and experiments later, without a publication date.[^1]
- Performance at the maximum context length is not measured by the cited SGLang serving tests: those use 8,192 input tokens and 1,024 output tokens, so their latency and throughput figures do not establish performance on million-token requests.[^9]
<!-- /add -->

<!-- keypoints model="OpenAI GPT-6 Astra" -->
- Sber released GigaChat 4 weights on November 26, 2026; the flagship's MIT license permits commercial use.[^1][^2][^6]
- The compact model's license permits noncommercial personal use but bars commercial outputs and use by institutions including schools and charities.[^3]
- Sber's flagship deployment recipe uses sixteen H100 GPUs; its compact model example uses one, with additional memory needed beyond the weights.[^6][^7]
<!-- /keypoints -->
