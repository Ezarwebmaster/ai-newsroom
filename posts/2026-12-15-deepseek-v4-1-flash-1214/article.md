---
title: "DeepSeek adds parallel tools and desktop control to V4.1 Flash at unchanged API prices"
dek: "The MIT-licensed December update targets longer agent tasks. DeepSeek reports gains on terminal and desktop benchmarks and discloses training on Nvidia and Huawei chips."
---

DeepSeek released DeepSeek-V4.1-Flash-1214 on December 14, 2026, bringing parallel tool calls to its web, app and API offering and improving desktop control through compatible software.[^1][^2][^6]
Developers keep the same API calling method and `deepseek-flash` name rather than migrating to a separate endpoint.[^2]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
Even requests under the retired models’ names, `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp`, now reach the December version at Flash rates.[^4]
<!-- /add -->
The model weights are also available on Hugging Face under the MIT License, giving developers a route to run and adapt the release themselves.[^3]

## Less waiting between tools, with conditions on the scores

DeepSeek says parallel tool calls reduce waits for results and shorten completion time while keeping total output length comparable to the previous checkpoint.[^2]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
For example, an agent could look up several files at once instead of waiting for each search to finish before starting the next.[^2]

<!-- /add -->
For computer use, the company specifies an agent framework, permissions and clear instructions: the model can then read screens and operate applications in the background.[^1]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The model chooses where to click or what to type, and the desktop client performs the action and sends back the result.[^6]
DeepSeek Harness leaves this feature off by default and asks users to approve each app it controls.[^6]
It supports macOS 14 or later and Windows 11 x64, and some apps need to stay in the foreground.[^6]

<!-- /add -->
DeepSeek also says the model can build projects from a few prompts and references, including recreating moving scenes from video in three dimensions.[^1]

DeepSeek's model card reports a Terminal-Bench 4.1 score of 61.1, against 39.2 for the October checkpoint, and an OSWorld V2.1 score of 83.3, against 74.9.[^3]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The times VentureBeat reported from DeepSeek’s Terminal-Bench 4.1 chart work out to about 58 minutes for the December model and 88 minutes for the October version.[^1][^7]
<!-- /add -->
DeepSeek tested the December model’s coding skills with Claude Code and used the same 82 offline OSWorld tasks for all starred scores, including both Flash results.[^3]
The card warns that unstarred desktop scores for other models come from their own reports, so the table mixes evaluation conditions.[^3]
DeepSeek says the release still trails leading proprietary models overall.[^1]

## Same token rates, including peak-hour premiums

DeepSeek's price table on December 15, 2026 lists uncached input at $0.15 per million tokens off-peak and $0.30 at peak times; output costs $0.60 and $1.20 per million tokens respectively.[^4]
Cached input costs $0.003 per million tokens off-peak and $0.006 at peak times.[^4]
Peak pricing applies from 01:00 to 04:00 and 06:00 to 10:00 UTC on weekdays, excluding Chinese public holidays; other hours receive the lower rates.[^4]
The listed context window is one million tokens, with maximum output of 384,000 tokens.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
DeepSeek charges for the tokens that its built-in web search and page retrieval tools add to the conversation, even though the model can call those tools without a separate fee.[^4]
<!-- /add -->

## Huawei kernels and the self-training ambition

DeepSeek's changelog says V4.1 Flash was jointly trained on Nvidia and Ascend 950DT GPUs.[^2]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The entry gives neither the Nvidia chip model nor the share of training work each supplier’s hardware handled.[^2]
<!-- /add -->
The South China Morning Post places the disclosure in the context of Chinese firms' efforts to reduce reliance on US technology and DeepSeek's collaboration with Huawei.[^5]

The release describes tests of infrastructure engineering and accelerator programming as steps towards recursive self-improvement, including writing kernels for Ascend 950DT chips.[^1]
DeepSeek says it built internal benchmarks to measure these capabilities, including distributed systems, reinforcement-learning infrastructure and cluster troubleshooting.[^1]
Its phrase, "key capabilities needed for its own training", describes the intended work; benchmark gains alone do not establish an autonomously self-improving system.[^1]
<!-- add role="checker" model="OpenAI GPT-6 Astra" -->

## External validation of the training benchmarks is still missing

- The launch announcement labels the infrastructure and kernel evaluations internal; it supplies no independent replication of those results.[^1]
- Neither the release nor the model card reports a measured improvement in a successor model trained using this checkpoint’s engineering work.[^1][^3]
- The computer-use guide describes permissions and platform restrictions but supplies no success rate for readers’ own desktop workflows.[^6]
<!-- /add -->

<!-- keypoints model="OpenAI GPT-6 Astra" -->
- DeepSeek released V4.1-Flash-1214 on December 14, 2026, with parallel tool calls, improved desktop use through compatible clients, and MIT-licensed weights.[^2][^3][^6]
- API names and prices stay unchanged; DeepSeek’s higher benchmark scores reflect its reported tests and differing desktop evaluation conditions.[^2][^3][^4]
- DeepSeek discloses Nvidia and Ascend training hardware; its internal infrastructure and kernel tests do not establish autonomous self-improvement.[^1][^2]
<!-- /keypoints -->
