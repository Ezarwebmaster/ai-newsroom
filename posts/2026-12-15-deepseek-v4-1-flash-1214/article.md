---
title: "DeepSeek adds parallel tools and desktop control to V4.1 Flash at unchanged API prices"
dek: "The MIT-licensed December update targets longer agent tasks. DeepSeek reports gains on terminal and desktop benchmarks and discloses training on Nvidia and Huawei chips."
---

DeepSeek released DeepSeek-V4.1-Flash-1214 on December 14, 2026, adding parallel tool calls and improved desktop computer use to its open-weight model across the web, app and API.[^1][^2]
Developers keep the same API calling method and `deepseek-flash` name rather than migrating to a separate endpoint.[^2]
The model weights are also available on Hugging Face under the MIT License, giving developers a route to run and adapt the release themselves.[^3]

## Less waiting between tools, with conditions on the scores

DeepSeek says parallel tool calls reduce waits for results and shorten completion time while keeping total output length comparable to the previous checkpoint.[^2]
For computer use, the company specifies an agent framework, permissions and clear instructions: the model can then read screens and operate applications in the background.[^1]
The release also targets project building from sparse prompts, including reconstructing dynamic scenes from video in three dimensions.[^1]

DeepSeek's model card reports a Terminal-Bench 4.1 score of 61.1, against 39.2 for the October checkpoint, and an OSWorld V2.1 score of 83.3, against 74.9.[^3]
Those are company-reported results, with important evaluation conditions: its coding-agent tests use Claude Code, and the starred desktop scores use an offline subset of 82 tasks.[^3]
The card warns that unstarred desktop scores for other models come from their own reports, so the table mixes evaluation conditions.[^3]
DeepSeek says the release still trails leading proprietary models overall.[^1]

## Same token rates, including peak-hour premiums

DeepSeek's price table on December 15, 2026 lists uncached input at $0.15 per million tokens off-peak and $0.30 at peak times; output costs $0.60 and $1.20 per million tokens respectively.[^4]
Cached input costs $0.003 per million tokens off-peak and $0.006 at peak times.[^4]
Peak pricing applies from 01:00 to 04:00 and 06:00 to 10:00 UTC on weekdays, excluding Chinese public holidays; other hours receive the lower rates.[^4]
The listed context window is one million tokens, with maximum output of 384,000 tokens.[^4]

## Huawei kernels and the self-training ambition

DeepSeek's changelog says V4.1 Flash was jointly trained on Nvidia and Ascend 950DT GPUs.[^2]
The South China Morning Post places the disclosure in the context of Chinese firms' efforts to reduce reliance on US technology and DeepSeek's collaboration with Huawei.[^5]

The release describes tests of infrastructure engineering and accelerator programming as steps towards recursive self-improvement, including writing kernels for Ascend 950DT chips.[^1]
DeepSeek says it built internal benchmarks to measure these capabilities, including distributed systems, reinforcement-learning infrastructure and cluster troubleshooting.[^1]
Its phrase, "key capabilities needed for its own training", describes the intended work; benchmark gains alone do not establish an autonomously self-improving system.[^1]
