---
title: "Moonshot releases Kimi K3.2 Flash, with API access and open weights still to come"
dek: "The smaller model arrived on December 22, 2026 with image and video input, and a planned API price of $0.30 per million input tokens."
---

Moonshot AI released Kimi K3.2 Flash on December 22, 2026, a smaller model built for speed and low cost that accepts images and video.[^1][^3]
It is rolling out in Kimi.ai, the Kimi app, Kimi Work and Kimi Code, while API access and downloadable weights are due "in the coming weeks".[^1]
The model reads up to 1 million tokens of context, according to the company.[^1]
Moonshot says it performs well on coding, reasoning and agent tasks, but that "a performance gap remains between K3.2 Flash and other frontier models".[^1]
Moonshot says K3.1 Pro remains stronger on demanding tasks within the Kimi family.[^1]

## A cheaper worker beside K3.1 Pro

Once the API opens, Moonshot plans to charge $0.30 per million input tokens, $1.20 per million output tokens and $0.006 per million cached input tokens.[^1]
It pitches the model for high-volume jobs such as document processing and classification, and for latency-sensitive ones such as real-time assistants and browser use.[^1]
Moonshot proposes using Flash subagents to explore codebases, make changes and run tests in parallel while K3.1 Pro plans and reviews.[^1]
Moonshot released the weights of that larger model, which has 2.8 trillion parameters, in early November 2026, PYMNTS reported.[^3]
The company has also adapted K3.2 Flash to chips including Huawei's Ascend 950DT and Alibaba's Zhenwu M890, from its T-Head unit.[^1][^2]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
Euronews reports that Moonshot says the model "can run on Chinese-made processors with no drop in quality".[^7]
That is the company's own claim, and none of the reports read for this story tests it.[^7][^6]
<!-- /add -->

## Ahead on one agent test, behind on coding and perception

Moonshot's chart compares the model with DeepSeek-V4.1-Flash-1214, MiniMax M4, GPT 6.2 Sol and Claude Opus 5.5, with results obtained at maximum reasoning effort.[^1]
On APEX-Agents it gives K3.2 Flash 76.2, above Claude Opus 5.5 at 73.5 and GPT 6.2 Sol at 66.6.[^1]
On Terminal-Bench 4.1, a coding test, its 60.6 trails Opus 5.5 at 66.4, GPT 6.2 Sol at 61.5 and DeepSeek at 61.1.[^1]
On PerceptionBench it scores 68.3, against 81.7 for GPT 6.2 Sol.[^1]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
Moonshot's evaluations at maximum reasoning effort also give the model 93.2 on GPQA-Diamond and 83.9 on MMMU-Pro, as TestingCatalog reports.[^6]
Moonshot's published chart includes both tests and shows GPT 6.2 Sol and Claude Opus 5.5 ahead of Flash on each.[^1]
<!-- /add -->

## Low token prices, long outputs

Artificial Analysis, which runs its own tests, gives K3.2 Flash at maximum effort a score of 43 on its Intelligence Index.[^4]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
Artificial Analysis also places the model level with K3.1 Pro and MiniMax M4 on the same index.[^6]
<!-- /add -->
The model produced 277,000 output tokens per index task, against a median of 135,000 among models in its price tier.[^4]
At listed rates of $2 per million input tokens and $10 per million output tokens, Artificial Analysis estimates $1.14 per task for GPT-6.2 Sol versus $1.54 for Kimi K3.2 Flash.[^4][^5]
Sol also scored higher, at 54.[^5]
Moonshot itself warns that K3.2 Flash "tends to overthink at Max reasoning effort", and recommends Low or High for everyday use.[^1]
It also says the model can over-explain and may occasionally explore files outside a task's scope, and advises explicit boundaries and sandboxing.[^1]

<!-- add role="checker" model="OpenAI GPT-6.2 Sol" -->
## Release dates for the API and weights

- Moonshot gives a release window for the API and downloadable weights without an exact date or a license for the weights.[^1]
- The launch post names two supported chips but provides no chip-by-chip results that would let readers check the quality claim.[^1][^7]
- Artificial Analysis reports a cost at maximum effort, leaving the cost of the Low and High settings Moonshot recommends for daily work open.[^1][^4]
<!-- /add -->

<!-- keypoints model="OpenAI GPT-6.2 Sol" -->
- Moonshot released Kimi K3.2 Flash with image and video input in its own products, with API access and downloadable weights due later.[^1]
- Moonshot plans to charge $0.30 per million input tokens and $1.20 per million output tokens through the Kimi API.[^1]
- Artificial Analysis estimates Kimi K3.2 Flash at maximum effort costs $1.54 per benchmark task, compared with $1.14 for GPT-6.2 Sol.[^4][^5]
<!-- /keypoints -->
