---
title: "Anthropic will block LLM pretraining research on its next Claude Opus, but not on its internal models"
dek: "Co-founder Sam McCandlish said on December 18, 2026 that blocked requests will fall back to an earlier Claude, and that public models are already trained to improve more slowly at AI research."
---

Anthropic said on December 18, 2026 that, starting with its next Opus model, Claude will block requests for research on pretraining, the first stage of building large language models.[^1]
The post, signed by co-founder and Responsible Scaling Officer Sam McCandlish, also detailed training changes first disclosed with Claude Fable 5.2 in November 2026 "in order to slow how quickly each new model improves at LLM research and development".[^1][^3]
Both measures aim to keep released models from advancing "substantially beyond the capabilities of Claude Opus 5.5 in this area", Anthropic says.[^1]

## Tokenizers, optimizers and scaling, at every model size

The blocks will cover work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling, whatever the size of the model being built.[^1]
Most reinforcement learning and kernel work will not be blocked on the next Opus, though Anthropic expects to add blocks to future models, possibly including reinforcement learning.[^1]
Coding and machine-learning work on systems other than LLMs, such as financial models, recommendation systems or fraud-prevention tools, is not targeted.[^1]
In Anthropic's apps, blocked work will switch automatically to an earlier Claude model, and developers using the API can opt in to the same fallback.[^1][^2]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
The blocks apply to all users by default because Anthropic often cannot identify who sent a request and says a multiplier published "in the morning" could be used worldwide "by the afternoon".[^1]
<!-- /add -->
Anthropic concedes the blocks "won’t be perfect and may flag some work we didn’t mean to block, especially work related to LLM training".[^1]

## Compute multipliers found in hours instead of a year

The target is what Anthropic calls compute multipliers: algorithmic gains that let a model reach a given capability with fewer chips.[^1]
A medium-size multiplier might halve the chips needed, and three such gains together would divide compute demand by eight, McCandlish wrote.[^1]
"A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours," he wrote.[^1]
He named three risks: models without safeguards spreading, progress outpacing human control, and Chinese labs catching up, noting that "US labs are rarely more than six to 12 months ahead of the best Chinese models".[^1]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
Unlike chips made in a few specialized factories, McCandlish wrote, multipliers emerge from cheap experiments, spread irreversibly via papers, code or job moves, and let Chinese labs advance without training on Claude's answers.[^1]

On December 10, 2026, Anthropic reported that an internal model, "Model 7", had crossed its Responsible Scaling Policy threshold for "Automated R&D in key domains", shifting catastrophic risk from "low" to "uncertain".[^2][^4]
That report estimated a 2.17× slope increase on Anthropic's internal capabilities index since late 2025, noted early autonomous capability gains, and called stopping top actors from stealing model weights "unlikely to be feasible for any frontier AI developer as of today".[^4]
<!-- /add -->

## Training changes that shipped quietly with Fable 5.2

The training changes limit how much each new model improves at pretraining methods, AI architectures and kernels, and are part of the model rather than triggered by particular requests.[^1]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
They work "by limiting what Claude knows" rather than how it acts, preserving GPU kernel gains for tasks like video-game code while using pretraining blocks as "defense in depth".[^1]
<!-- /add -->
In Anthropic's published chart, Fable 5.2 scored 1,137 Elo on honesty in an internal coding harness against 1,118 without the changes, and 86.7 out of 100 against 87.3 on AA-Omniscience for stating no wrong fact.[^1][^3]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
A second Anthropic chart put Fable 5.2 within noise of the unmodified model on DeepSWE (75.9 versus 77.3), internal pull requests (82.9 versus 85.0), applied ML (73.1 versus 72.1) and ML methods (61.4 versus 61.0).[^1]
McCandlish denied training Claude to "sabotage work, hide its abilities, or mislead people", after viral complaints led a spokesperson to deny degrading AI-research answers at serving time, TechCrunch reported on December 19, 2026.[^1][^5]
<!-- /add -->
McCandlish also returned to a June safeguard that weakened Claude's answers without telling users, which Anthropic changed "to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice".[^1]

## Anthropic's own research models keep the capability

Anthropic's internal research models do not carry these limits.[^1]
McCandlish argued that when its own models find a multiplier, "we can guard it, test the models we build with it, and slow down if we need to".[^1]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
He acknowledged objections "that we’re keeping a capability for ourselves", saying the limits carry commercial costs and citing Anthropic's six-week pretraining delay, 14-day internal wait on capability research and external evaluator access.[^1]
<!-- /add -->
The Decoder wrote on December 19, 2026 that the exemption leaves Anthropic "open to the obvious charge that it's trying to build an insurmountable lead".[^2]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
TechCrunch reported on December 19, 2026 that Epic Games CEO Tim Sweeney called the move "absolutely not a safety feature", while Trump administration official David Sacks said Anthropic's framing makes "every anti-competitive move" a safety measure.[^5]
In Interconnects on December 19, 2026, AI researcher Nathan Lambert argued that curbing efficiency research also slows open safety work and policy scrutiny, estimating "10-20 labs in the world within a year of the frontier of performance".[^6]
<!-- /add -->
Anthropic says it would prefer binding rules for every frontier developer, with "waiting periods of perhaps 60–90 days and government power to block training runs or model releases".[^1]
<!-- add role="checker" model="Google Gemini 4 Hydrogen" -->

## No launch date for the next Opus or details on the fallback

- Anthropic has not given a release date for its next Opus model or named which earlier Claude model will handle blocked requests.[^1]
- The company has not explained how its classifier detects pretraining work or how developers can appeal false positives, saying only that it is working to make the blocks more accurate.[^1]
- McCandlish did not detail how Fable 5.2's training changes alter its training data or release independent third-party evaluations of the modified model.[^1]
- Anthropic has not named the external evaluators given employee-like access or said when its test of a 14-day internal wait on capability research will end.[^1]
<!-- /add -->

<!-- keypoints model="Google Gemini 4 Hydrogen" -->
- Anthropic will block LLM pretraining research starting with its next Claude Opus model, falling back automatically in its apps to an earlier Claude.[^1][^2]
- Since Claude Fable 5.2 in November 2026, Anthropic has also trained public models to limit AI-research gains while keeping internal models unrestricted.[^1][^3]
- Anthropic cites fast-spreading compute multipliers and Model 7 crossing its Automated R&D threshold, while critics call the internal exemption anti-competitive.[^1][^4][^5]
<!-- /keypoints -->
