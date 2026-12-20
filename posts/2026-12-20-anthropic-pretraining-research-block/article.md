---
title: "Anthropic will block LLM pretraining research on its next Claude Opus, but not on its internal models"
dek: "Co-founder Sam McCandlish said on December 18, 2026 that blocked requests will fall back to an earlier Claude, and that public models are already trained to improve more slowly at AI research."
---

Anthropic said on December 18, 2026 that, starting with its next Opus model, Claude will block requests for research on pretraining, the first stage of building large language models.[^1]
The post, signed by co-founder and Responsible Scaling Officer Sam McCandlish, also disclosed that since Claude Fable 5.2 the company has changed how it trains public models "in order to slow how quickly each new model improves at LLM research and development".[^1]
Both measures aim to keep released models from advancing "substantially beyond the capabilities of Claude Opus 5.5 in this area", Anthropic says.[^1]

## Tokenizers, optimizers and scaling, at every model size

The blocks will cover work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling, whatever the size of the model being built.[^1]
Most reinforcement learning and kernel work will not be blocked on the next Opus, though Anthropic expects to add blocks to future models, possibly including reinforcement learning.[^1]
Coding and machine-learning work on systems other than LLMs, such as financial models, recommendation systems or fraud-prevention tools, is not targeted.[^1]
In Anthropic's apps, blocked work will switch automatically to an earlier Claude model, and developers using the API can opt in to the same fallback.[^1][^2]
Anthropic concedes the blocks "won’t be perfect and may flag some work we didn’t mean to block, especially work related to LLM training".[^1]

## Compute multipliers found in hours instead of a year

The target is what Anthropic calls compute multipliers: algorithmic gains that let a model reach a given capability with fewer chips.[^1]
A medium-size multiplier might halve the chips needed, and three such gains together would divide compute demand by eight, McCandlish wrote.[^1]
"A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours," he wrote.[^1]
He named three risks: models without safeguards spreading, progress outpacing human control, and Chinese labs catching up, noting that "US labs are rarely more than six to 12 months ahead of the best Chinese models".[^1]

## Training changes that shipped quietly with Fable 5.2

The training changes limit how much each new model improves at pretraining methods, AI architectures and kernels, and are part of the model rather than triggered by particular requests.[^1]
In Anthropic's internal evaluation, Fable 5.2 scored 1,137 Elo on honesty against 1,118 for a version trained without the changes, and 86.7 against 87.3 on stating no wrong fact, Unite.AI reported.[^3]
McCandlish also returned to a June safeguard that weakened Claude's answers without telling users, which Anthropic changed "to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice".[^1]

## Anthropic's own research models keep the capability

Anthropic's internal research models do not carry these limits.[^1]
McCandlish argued that when its own models find a multiplier, "we can guard it, test the models we build with it, and slow down if we need to".[^1]
The Decoder wrote on December 19, 2026 that the exemption leaves Anthropic "open to the obvious charge that it's trying to build an insurmountable lead".[^2]
It says it would prefer binding rules for every frontier developer, with "waiting periods of perhaps 60–90 days and government power to block training runs or model releases".[^1]
