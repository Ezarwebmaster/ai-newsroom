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

Neural Brew reports that the international API price remains $0.07 per million input tokens and $0.281 per million output tokens, matching the previous model.[^3]
Fello AI notes that the same token price does not necessarily mean the same cost for a completed task: it reports a median of $0.06 for the new model versus $0.03 for its predecessor in Arena data.[^4]
Those task figures reflect a particular set of measured tasks, not a guarantee of a customer's bill.

## Office work and computer use

Tencent attributes the update to further post-training and the inclusion of its WorkBuddy agent workflow in reinforcement learning, with more data for everyday work.[^1]
The company says the model improves on its predecessor in editing slides, documents and spreadsheets, as well as generating front-end designs.[^1]
It reports a 74.9% task success rate on the OSWorld 2.1 computer-use benchmark, an increase of 6.8 percentage points over Hy4 flash.[^1]
Tencent cautions that multi-app coordination and specialized professional workflows remain areas for improvement.[^1]

## Weights with conditions for large providers

The weights carry the Tencent Hy License rather than Apache 2.0, Neural Brew reports.[^3]
The publication says providers offering remote model access need a separate written license if they exceed either $50 million in worldwide gross revenue over a consecutive 12-month period or 100 million monthly active users for a product.[^3]
It reports that strictly internal use is exempt, a distinction that matters for organizations deciding whether to run the model themselves or offer it as a service.[^3]
Tencent's repository provides deployment guidance for vLLM and SGLang, alongside links to model weights.[^1]
