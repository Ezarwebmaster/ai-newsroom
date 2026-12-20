---
title: "Google releases Gemini Helium at Hydrogen's token prices and drops version numbers from Gemini"
dek: "Google says Helium needs over 40% fewer output tokens than Gemini 4 Hydrogen at its default setting, while Artificial Analysis measured heavy token use at its top setting."
---

Google released Gemini Helium on December 18, 2026, a fast model for coding agents, high-volume API work and the Gemini app, priced like Gemini 4 Hydrogen at $1.50 per million input tokens and $7.50 per million output tokens.[^1][^2]
Hydrogen had launched on November 12, 2026, as the successor to Gemini 3.8 Flash.[^3]
In Google's announcement, Koray Kavukcuoglu, senior vice president at Google DeepMind, wrote that Helium "matches Hydrogen’s top intelligence score while using over 40% fewer output tokens" at its default thinking setting.[^1]

## The bill now turns on how long Helium thinks

Thinking tokens are billed at the $7.50 output rate, so the tokens a task consumes, more than the list price, set what developers pay.[^3]
Google says Helium lowers estimated costs by 20% to 30% at medium thinking in its internal live coding tests, and completes coding turns up to two times faster at xhigh.[^1]
Google also told Ars Technica that Helium's high mode gives outputs equivalent to Hydrogen's xhigh mode with fewer tokens.[^2]
The API again offers a minimal thinking level, which Hydrogen had removed, alongside low, medium, high, the default, and xhigh.[^1][^3]
Flex and Batch requests cost half the standard rate, $0.75 and $3.75 per million tokens, VentureBeat reported.[^3]

## Artificial Analysis counted 166,000 output tokens per task at xhigh

The independent benchmarking firm Artificial Analysis scores Helium 55 on its Intelligence Index at xhigh, the figure Google cites, but 50 at high, 40 at medium, 25 at low and 21 at minimal.[^4][^1]
At xhigh, Helium generated 166,000 output tokens per task, against a median of 64,200 for models in its price range, and cost $3.80 per task to evaluate.[^4]
At high, it used 97,000 output tokens and took 6.4 minutes per task, against 11.3 minutes at xhigh.[^4]
VentureBeat, reading the same measurements, found that OpenAI's GPT-6.2 Sol scores 54 at $1.14 per task despite a higher list price, because it averages 45,400 output tokens per task.[^3]

## Google's own comparisons with Hydrogen

On Zapier's AutomationBench v1.5, a test of multi-step business workflows, Google reports 52.0% for Helium, against 44% for Hydrogen according to Ars Technica.[^1][^2]
On SWE-sweep, which measures repository-wide bug finding and fixing, Helium scores 9.1% against Hydrogen's 5.3% with the mini-SWE harness, Google says.[^1]
Google also says developers cancel or revert Helium's edits 40% less often in its live internal coding tests.[^1]
The gain is small elsewhere: on Terminal-Bench 4.1, Helium leads Hydrogen by 0.3 points and trails Anthropic's Claude Sonnet 5.5, at 63.9%.[^3]

## No "4" in the name, and Hydrogen stays available for now

A Google spokesperson told Ars Technica that Gemini is dropping generation numbers to make it "easier for developers and users to pick the right model without having to track generation numbers".[^2]
In the Gemini app, Helium takes Hydrogen's place as the fast option, and free users reach it through automatic model selection.[^2][^1]
Google is also making Helium the default model for the Gemini agent it introduced the same week.[^1]
In Google Search, Helium is available in AI Mode to Google AI Pro and Ultra subscribers.[^1]
Developers can keep using Hydrogen: Ars Technica reports that Google will keep serving it in the API, AI Studio and Antigravity "for now", and VentureBeat found no shutdown date.[^2][^3]
