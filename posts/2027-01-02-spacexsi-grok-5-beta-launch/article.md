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

Separately, evaluator Artificial Analysis reported on December 31 that Grok 5 high and max each scored 60 on its Intelligence Index, up 25 points from Grok 4.7 and in line with Gemini 4 Neon, behind the leading Anthropic and OpenAI models.[^3]
It also placed Grok 5 max first on its AA-Briefcase knowledge-work benchmark at 1,822 Elo, slightly ahead of Claude Sonnet 5.5 max.[^3]
Its measurements cover a different collection of tasks from the company’s engineering tests.[^1][^3]

## The beta bill and the model behind it

SpaceX's launch announcement lists standard prices of $2 per million input tokens, $0.20 per million cached tokens and $6 per million output tokens, with API pricing 50% off during beta.[^1]
The developer documentation specifies beta rates of $1, $0.10 and $3 respectively per million tokens for prompts below 256,000 tokens; at or above that threshold, it lists $2, $0.20 and $6, applying the higher rate to all tokens in the request.[^2]
The announcement also says a one-million-token context will be available after beta at three times the standard price.[^1]
The current developer documentation instead lists a 576,000-token window covering input and output and a default output limit of 128,000 tokens, including reasoning and tool calls.[^2]

The company says Grok 5 is a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, using 220,000 Nvidia GPUs over 11 days.[^1]
Developer Simon Willison, who received beta access in Grok Build and published an SVG illustration, wrote that the announcement had "more details than we usually get from a closed frontier lab" about training.[^4]
SpaceX says its pre-beta safety testing included independent external evaluators in some high-risk domains and promises more detail in a forthcoming model card.[^1]
