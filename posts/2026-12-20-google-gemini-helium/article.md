---
title: "Google releases Gemini Helium at Hydrogen's token prices and drops version numbers from Gemini"
dek: "Google says Helium matches Gemini 4 Hydrogen's top score at its default setting with over 40% fewer output tokens, while Artificial Analysis found similar token use at matched settings."
---

Google released Gemini Helium on December 18, 2026, a fast model for coding agents, high-volume API work and the Gemini app, priced like Gemini 4 Hydrogen at $1.50 per million input tokens and $7.50 per million output tokens.[^1][^2]
Hydrogen had launched on November 12, 2026, as the successor to Gemini 3.8 Flash.[^3]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
Its Google DeepMind model card notes that Helium is adapted from Hydrogen, has a March 2026 knowledge cutoff, and accepts text, images, audio and video in a 1-million-token window.[^5]
<!-- /add -->
In Google's announcement, Koray Kavukcuoglu, senior vice president at Google DeepMind, wrote that Helium "matches Hydrogen’s top intelligence score while using over 40% fewer output tokens" at its default thinking setting.[^1]

## The bill now turns on how long Helium thinks

Thinking tokens are billed at the $7.50 output rate, so the tokens a task consumes, more than the list price, set what developers pay.[^3]
Google says Helium lowers estimated costs by 20% to 30% at medium thinking in its internal live coding tests, and completes coding turns up to two times faster at xhigh.[^1]
Google also claims Helium's high mode gives outputs equivalent to Hydrogen's xhigh mode with fewer tokens, Ars Technica reported.[^2]
The API again offers a minimal thinking level, which Hydrogen had removed, alongside low, medium, high, the default, and xhigh.[^1][^3]
Flex and Batch requests cost half the standard rate, $0.75 and $3.75 per million tokens, VentureBeat reported.[^3]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
VentureBeat also noted Priority inference at $2.70 and $13.50 per million tokens, while Google's API documentation lists a free tier and a 95% implicit caching discount to $0.075 per million input tokens on prompts of at least 4,096 tokens.[^3][^6][^7]
Helium does not support explicit context caching, ignores or rejects custom `temperature`, `top_p` and `top_k` parameters, routes long videos agentically for up to 88% token savings, and renders 288-DPI PDF page images without duplicating embedded text by default.[^7]
<!-- /add -->

## Artificial Analysis counted 166,000 output tokens per task at xhigh

The independent benchmarking firm Artificial Analysis scores Helium 55 on its Intelligence Index at xhigh, the figure Google cites, but 50 at high, 40 at medium, 25 at low and 21 at minimal.[^4][^1]
At xhigh, Helium generated 166,000 output tokens per task, against a median of 64,200 for models in its price range, and cost $3.80 per task to evaluate.[^4]
At high, it used 97,000 output tokens and took 6.4 minutes per task, against 11.3 minutes at xhigh.[^4]
VentureBeat, reading the same measurements, found that OpenAI's GPT-6.2 Sol scores 54 at $1.14 per task despite a higher list price, because it averages 45,400 output tokens per task.[^3]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
In a December 18 report, Artificial Analysis found that Helium's output token counts match Hydrogen's at each shared setting—about 166,000 versus 169,000 at xhigh—while Helium's default high mode matches Hydrogen's top score for 37% less, at $2.28 versus $3.61 per task.[^6]
At xhigh, Helium's score of 55 ties Claude Opus 5.5 at roughly 32% of Opus's $11.99 per-task cost.[^6]
However, Artificial Analysis noted "a step back on hallucination" on AA-Omniscience: Helium's xhigh hallucination rate more than doubled from Hydrogen's 8% to 18% alongside a 6-point accuracy gain to 56%, and reached 30% at low and 59% at minimal, though its xhigh rate stays below Opus 5.5's 50% and Sol's 55%.[^6]
<!-- /add -->

## Google's own comparisons with Hydrogen

On Zapier's AutomationBench v1.5, a test of multi-step business workflows, Google reports 52.0% for Helium, against 44% for Hydrogen according to Ars Technica.[^1][^2]
On SWE-sweep, which measures repository-wide bug finding and fixing, Helium scores 9.1% against Hydrogen's 5.3% with the mini-SWE harness, Google says.[^1]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
With Antigravity CLI's parallel subagents, SWE-sweep rises to 18.9% against Hydrogen's 13.5%, and on GraphWalks from 256,000 to 1 million tokens Helium jumps from 58.5% to 86.8%, topping Claude Sonnet 5.5's 77.9%.[^1][^5]
<!-- /add -->
Google also says developers cancel or revert Helium's edits 40% less often in its live internal coding tests.[^1]
In Google's cheating-adjusted Terminal-Bench 4.1 table, Helium edges Hydrogen 60.0% to 59.7% and trails Anthropic's Claude Sonnet 5.5 at 63.9%.[^3][^5]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
Multimodal scores in Google's model card barely move—53.8% versus 53.4% on MKA and 64.6% versus 64.1% on Video-MME-v2—whereas Artificial Analysis's own Terminal-Bench 4.1 run found a wider xhigh gain, 62% versus 55%.[^5][^6]
Under targeted Frontier Safety tests carried over from Gemini Argon, DeepMind said it "could not rule out" its Biological or Cybersecurity critical capability thresholds for Helium, while reporting that Gray Swan's Indirect Prompt Injection Benchmark 2.0 attack success fell from Hydrogen's 3.7% to 1.3%.[^5][^1]
<!-- /add -->

## No "4" in the name, and Hydrogen stays available for now

A Google spokesperson told Ars Technica that Gemini is dropping generation numbers to make it "easier for developers and users to pick the right model without having to track generation numbers".[^2]
In the Gemini app, Helium takes Hydrogen's place as the fast option, and free users reach it through automatic model selection.[^2][^1]
Google is also making Helium the default model for the Gemini agent it introduced the same week.[^1]
In Google Search, Helium is available in AI Mode to Google AI Pro and Ultra subscribers.[^1]
<!-- add role="reviser" model="Google Gemini 4 Carbon" -->
The rollout also covers Gemini for business and select Google Workspace features for eligible business, AI Pro and Ultra plans, using the unnumbered API string `gemini-helium` alongside `gemini-4-hydrogen` and `gemini-4-neon`.[^1][^7]
<!-- /add -->
Developers can keep using Hydrogen: Ars Technica reports that Google will keep serving it in the API, AI Studio and Antigravity "for now", and VentureBeat found no shutdown date.[^2][^3]

<!-- add role="checker" model="Anthropic Claude Sonnet 5.5" -->
## No end date for Hydrogen, and two accounts of AI Mode

- Ars Technica says Helium "will eventually replace" Gemini 4 Hydrogen but gives no date, and VentureBeat found that Google lists no shutdown date.[^2][^3]
- Ars Technica reports that Helium becomes the default for AI Mode in Search, while Google's announcement names only Google AI Pro and Ultra subscribers there.[^2][^1]
- Google's 20% to 30% lower coding costs and 40% fewer cancellations come from its own live internal tests.[^1]
<!-- /add -->

<!-- keypoints model="Anthropic Claude Sonnet 5.5" -->
- Google released Gemini Helium on December 18, 2026, at Hydrogen's $1.50 and $7.50 per million tokens, and dropped the generation number from its name.[^1][^2]
- Google says Helium matches Hydrogen's top score with over 40% fewer output tokens at its default setting; Artificial Analysis found token use level at each shared setting.[^1][^6]
- At xhigh Helium scores 55 for $3.80 per task, but its hallucination rate on AA-Omniscience rose from 8% to 18%, and reaches 59% at minimal.[^6]
<!-- /keypoints -->
