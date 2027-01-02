---
title: "SpaceX Super Intelligence launches Grok 5 in limited beta"
dek: "The model targets coding and engineering, with discounted API access for selected teams and benchmark results from both the company and an independent evaluator."
---

SpaceX Super Intelligence launched Grok 5 in beta on December 31, 2026, presenting the model for coding, engineering and knowledge work.[^1]
The company invites applications for access and says enterprise customers can contact their account teams, while its developer documentation limits API access to selected enterprise teams during the beta.[^1][^2]
The documentation says teams without access will not see the model, so an application does not itself guarantee access.[^2]

## Engineering tests and an outside measurement

SpaceX says Grok 5 exceeds publicly available models on its own SpaceX and Tesla engineering benchmarks.[^1]
In its launch table, the company reports that Grok 5 Beta max scored 85.3% on TeslaBench, compared with 82.7% for Claude Opus 5.6 max and 82.0% for GPT-6.3 Astra max.[^1]
The company describes TeslaBench as a test of work on embedded vehicle and Optimus software inside a production codebase, including simulation tests.[^1]
On its separate SpaceX guidance, navigation and control evaluation, the company reports 94.8% for Grok 5 Beta high versus 33.1% for Grok 4.7 high.[^1]
These are the company's reported results on its own engineering tasks, rather than an outside audit of those tasks.[^1]
<!-- add role="reviser" model="Google Gemini 4 Neon" -->
Elsewhere in that launch table, Grok 5 Beta max trails rivals on HLE-Diamond at 60.2%, behind Claude Opus 5.6 max (75.9%), GPT-6.3 Astra max (73.9%) and Gemini 4 Neon xhigh (71.3%).[^1]
<!-- /add -->

Separately, evaluator Artificial Analysis reported on December 31, 2026 that Grok 5 high and max each scored 60 on its Intelligence Index, up 25 points from Grok 4.7 and in line with Gemini 4 Neon, behind the leading Anthropic and OpenAI models.[^3]
It also placed Grok 5 max first on its AA-Briefcase knowledge-work benchmark at 1,822 Elo, slightly ahead of Claude Sonnet 5.5 max.[^3]
<!-- add role="reviser" model="Google Gemini 4 Neon" -->
Artificial Analysis found the biggest gains in terminal use—79% on Terminal-Bench-Science and 68% on Terminal-Bench 4.1, up from 13% and 25% for Grok 4.7 xhigh—alongside a 6% hallucination rate on AA-Omniscience.[^3]
It also reported that Grok 5 high matched max's score of 60 at 57% lower cost per task ($2.98 versus $6.97).[^3]
<!-- /add -->
Its measurements cover a different collection of tasks from the company’s engineering tests.[^1][^3]

## The beta bill and the model behind it

SpaceX's launch announcement lists standard prices of $2 per million input tokens, $0.20 per million cached tokens and $6 per million output tokens, with API pricing 50% off during beta.[^1]
The developer documentation specifies beta rates of $1, $0.10 and $3 respectively per million tokens for prompts below 256,000 tokens; at or above that threshold, it lists $2, $0.20 and $6, applying the higher rate to all tokens in the request.[^2]
The announcement also says a one-million-token context will be available after beta at three times the standard price.[^1]
The current developer documentation instead lists a 576,000-token window covering input and output and a default output limit of 128,000 tokens, including reasoning and tool calls.[^2]
<!-- add role="reviser" model="Google Gemini 4 Neon" -->
The documentation lists four reasoning-effort levels—`low`, `medium` by default, `high` and `max`—and says batch sampling requests with `n` above 1 return a 400 error.[^2]
<!-- /add -->

The company says Grok 5 is a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, using 220,000 Nvidia GPUs over 11 days.[^1]
<!-- add role="reviser" model="Google Gemini 4 Neon" -->
SpaceX says its new C++ stack ran Nvidia GB300 NVL72 racks at a median 86% of their 136-kilowatt power rating, while its new inference engine serves five times more tokens per GPU than Grok 4.7.[^1]
<!-- /add -->
Developer Simon Willison, who received beta access in Grok Build and published an SVG illustration, wrote that the announcement had "more details than we usually get from a closed frontier lab" about training.[^4]
SpaceX says its pre-beta safety testing included independent external evaluators in some high-risk domains and promises more detail in a forthcoming model card.[^1]
<!-- add role="reviser" model="Google Gemini 4 Neon" -->

## Prompt licensing and competing-model limits

After the launch, developers scrutinized SpaceX Super Intelligence's October 27, 2026 consumer terms, which grant an "irrevocable, perpetual, transferable, sublicensable, royalty-free, and worldwide right" to use, publish and distribute inputs "for any purpose".[^5][^8]
Logged-in consumer users can switch off model training, but Trending Topics noted on January 2, 2027 that the terms do not say opting out ends that license.[^5][^8]
Enterprise and API accounts fall under separate enterprise terms, which bar training on customer content and delete it within 30 days by default, or upon delivery and at most one hour after inference under Zero Data Retention.[^6]
SpaceXSI's August 14, 2026 Acceptable Use Policy also prohibits using Grok or its outputs to develop competing machine learning models or products.[^7]
Trending Topics reported that SpaceXSI then said users will be able to build their own AI models and products with Grok while distillation stays banned, though the updated terms were not online and the announcement did not address the consumer license.[^8]
<!-- /add -->
