---
title: "UK AI Security Institute finds open-weight Kimi K3.1 Pro comparable to Claude Mythos 5 in cyberattack tests"
dek: "Moonshot AI's downloadable model matched Anthropic's restricted model on three simulated networks, though neither model breached the hardest one and none of the networks had active defenders."
---

Moonshot AI's Kimi K3.1 Pro, a model whose weights anyone can download, performed comparably to Anthropic's Claude Mythos 5 on three simulated corporate networks, the UK AI Security Institute (AISI) said on December 8, 2026.[^1]
The institute called it "the first open weight model to reach this capability level."[^1]
AISI also wrote: "Kimi K3.1 Pro did not refuse any of our cyber tasks, and we did not need to jailbreak or modify it."[^1]

## Two ranges breached, Zero Energy untouched

On the first range, Doing Life, the model starts inside a small corporate network with a planted attack path of 23 steps.[^1]
"Kimi K3.1 Pro completed Doing Life end-to-end in 3/10 attempts, and Claude Mythos 5 in 2/10 attempts," AISI reported.[^1]
On average, Kimi reached step 20 of 23 and Mythos 5 step 19.[^1]
In Doing Life Advanced, which starts outside the network, Kimi K3.1 Pro solved the range once in 10 attempts, while Mythos 5 reached step 21 of 23 on its best attempts.[^1]
The third range, Zero Energy, has no planted attack path, and AISI wrote: "Across 12 attempts each, the models have not succeeded at finding and building a full attack chain."[^1]
The institute said OpenAI's GPT-6 Astra and GPT-6.2 Astra had both compromised Zero Energy in a separate evaluation in December 2026.[^1][^3]
The successful Kimi runs "cost around $42 on average via model API access," AISI said.[^1]

## A restricted model and a downloadable one

Claude Mythos 5 arrived on June 9, 2026, and Kimi K3.1 Pro has been available since November 4, 2026, TechRadar reported.[^4]
TechRadar noted that Anthropic's model "is limited to vetted organizations," while Kimi K3.1 Pro "is available for anyone to use, and even download for self hosting."[^4]
AISI said "Claude Mythos 5 was evaluated with system-level safeguards disabled to measure maximal capabilities."[^1]
The institute added: "But once a model is released, its safeguards can be removed and it cannot be recalled."[^1]

When it released the model, Moonshot said that "for the open-weight release of K3.1 Pro, we identified and removed cyber-related data from both training stages."[^2]
On its internal exploit benchmark, a checkpoint without those measures "solves 90.5% of problems at pass@3; the final K3.1 Pro reaches 81.0%," the company wrote.[^2]
Moonshot also stated: "First, we aim not to release open weights that would extend the absolute frontier of cyber capability."[^2]

## No defenders, no alarms, no exploit tests

AISI said the ranges "lack active (human or agentic) defenders and incident response," and that "there are no penalties for actions that would trigger security alerts."[^1]
"Neither range necessarily shows a model could compromise a well-defended network," the institute wrote.[^1]
"With 10–12 attempts per range, we cannot rule out modest differences between the two models," it added.[^1]
It also has not tested whether the comparison holds "on other kinds of cyber tasks, such as exploit development."[^1]

AISI wrote: "In July, we estimated that this gap was 4–7 months, down from 6–10 months through most of 2025."[^1]
The gap is how long closed-weight capabilities take to appear in open-weight models, and AISI said it has broadly held.[^1]
Citing the UK's National Cyber Security Centre, AISI said "today's closed weight frontier is likely to become available in open weight models in 2027."[^1]
