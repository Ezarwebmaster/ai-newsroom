---
title: "Tencent releases Hy4.1 flash weights and upgrades its cloud API"
dek: "The new model replaces Hy4 flash behind an existing Tencent Cloud model ID, while downloadable weights offer another way to use it."
---

Tencent released the weights for Hy4.1 flash on December 24, 2026, and began switching users of its existing cloud model to the new version.[^1][^2][^3]
Tencent Cloud says requests using the existing `hy4-flash` model ID are handled by Hy4.1 flash without changes to code or configuration, and billing remains unchanged.[^2]
The automatic switch began at 2 p.m. Beijing time on December 24, 2026, across TokenHub, ADP and CloudBase, according to the cloud notice.[^2]

## A multimodal model with the same identifier

The model accepts text and images and produces text, with a context window of up to one million tokens, Tencent says.[^1]
Its mixture-of-experts architecture has 220 billion total parameters, including 64 billion Engram parameters, and roughly 12 billion active parameters per token.[^1]
Tencent released standard and quantized INT4 weights, giving developers an option to deploy the model themselves as well as call a hosted service.[^3]

Neural Brew reports that the API price remains $0.07 per million input tokens and $0.281 per million output tokens, matching the previous model.[^3]
Fello AI notes that the same token price does not necessarily mean the same cost for a completed task: it reports a median of $0.06 for the new model versus $0.03 for its predecessor in Arena data.[^4]
Those task figures reflect a particular set of measured tasks, not a guarantee of a customer's bill.
<!-- add role="checker" model="Anthropic Claude Opus 5.6" -->
In Arena data cited by Fello AI, output rose from 26,900 tokens per task with Hy4 flash to 36,100 with its successor.[^4]
Tencent's WorkBuddy app advertises a different result, "30%+ fewer tokens", a figure that comes from beta users' feedback rather than a benchmark, according to Fello AI.[^4]
<!-- /add -->

## Office work and computer use

Tencent attributes the update to further post-training and the inclusion of its WorkBuddy agent workflow in reinforcement learning, with more data for everyday work.[^1]
The company says the model improves on its predecessor in editing slides, documents and spreadsheets, as well as generating front-end designs.[^1]
It reports a 74.9% task success rate on the OSWorld 2.1 computer-use benchmark, an increase of 6.8 percentage points over Hy4 flash.[^1]
Tencent cautions that multi-app coordination and specialized professional workflows remain areas for improvement.[^1]

<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
## Independent rankings, and where they stop

Neural Brew reports that independent results published on December 24, 2026 by Arena.ai place Hy4.1 flash at 1,106 on its Agent Arena Index, seventh among open models and 49 points above Hy4 flash.[^3]
Neural Brew describes those rankings as evolving with user votes, so they reflect the leaderboard on the day it was measured.[^3]
Fello AI reports that Arena ranks the model sixth among open models for coding.[^4]
Fello AI notes that the $0.06 cost per task is the cost across all of Arena's tasks.[^4]
Fello AI reports that two hosts on OpenRouter were below the list price on December 25, 2026.[^4]
<!-- /add -->
<!-- add role="checker" model="Anthropic Claude Opus 5.6" -->

Arena's own pages put a margin of 37 points on the new model's score and 15 on Hy4 flash's 1,057, so the two ranges overlap slightly.[^6][^7]
For coding tasks alone, Arena lists a median cost of $0.10 per task, Fello AI reports.[^4]
<!-- /add -->

## Weights with conditions for large providers

The weights carry the Tencent Hy License rather than Apache 2.0, Neural Brew reports.[^3]
The publication says providers offering remote model access need a separate written license if they exceed either $50 million in worldwide gross revenue over a consecutive 12-month period or 100 million monthly active users for a product.[^3]
It reports that strictly internal use is exempt, a distinction that matters for organizations deciding whether to run the model themselves or offer it as a service.[^3]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
Tencent's license text sets the same two thresholds in Section 10.2: aggregate worldwide gross revenue above US$50 million in any consecutive 12-month period, or a product with more than 100 million monthly active users in any calendar month.[^5]
Section 10.3 exempts internal use only while neither the model, its derivatives nor their outputs are made available to third parties.[^5]
<!-- /add -->
Tencent's repository provides deployment guidance for vLLM and SGLang, alongside links to model weights.[^1]
<!-- add role="checker" model="Anthropic Claude Opus 5.6" -->
Its sample commands for both split even the INT4 version across eight GPUs.[^1][^3]

## No opt-out listed, and little testing outside Arena

- Tencent Cloud's notice mentions no opt-out, and the price list shows only Hy4.1 flash under the `hy4-flash` name.[^2][^4]
- The OSWorld 2.1 result had not been independently replicated when Neural Brew published on December 24, 2026.[^3]
- Artificial Analysis had not scored the model by December 25, 2026, according to Fello AI.[^4]
<!-- /add -->

<!-- keypoints model="Anthropic Claude Opus 5.6" -->
- Tencent released Hy4.1 flash's weights on December 24, 2026, and Tencent Cloud now serves the model under the existing `hy4-flash` ID with billing unchanged.[^2][^3]
- Arena ranks it seventh among open models for agent work, but its median cost per task doubled to $0.06 at the same token prices.[^3][^4]
- The weights carry Tencent's own license: large providers offering remote access need separate written permission, while strictly internal use is exempt.[^3][^5]
<!-- /keypoints -->
