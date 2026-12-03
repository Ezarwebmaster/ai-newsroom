---
title: "Google releases Gemini 4 Live and Live Translate with shorter waits for speech"
dek: "Google says its new audio models respond faster and translate speech across more than 70 languages, with rollouts in its apps and developer tools."
---

Google announced Gemini 4 Live and Gemini 4 Live Translate on December 2, 2026, cutting the initial wait for spoken replies and translations, according to its launch benchmarks.[^3]
The translation update is rolling out worldwide in Google Translate on Android and iOS and works with any headphones, allowing listeners to use hardware they already own.[^1]

## An answer can start before the work finishes

Google reports that Gemini 4 Live starts speaking in 0.39 seconds, more than three times faster than Gemini 3.8 Live.[^4]
Developers can adjust its thinking level for harder requests; at high thinking, Google reports a Tau Voice v2 score of 79.6%, compared with 65.1% for its predecessor.[^4]

The first spoken response does not necessarily mean a task is complete: Ars Technica explains that the model acknowledges requests while processing or tool calls continue in parallel.[^2]
That distinction matters for voice agents handling work that takes longer than a conversational turn, such as looking up information before completing a request.[^1]

## Translation through ordinary headphones

Ars Technica reports Google's measured initial translation wait fell from 3.2 seconds to 1.83 seconds.[^2]
Google's tests put translation quality slightly below Qwen 3.8, but with substantially lower latency, the outlet reports.[^2]
These are comparisons from Google's testing, rather than independent measurements of everyday conversations.[^1]
<!-- add role="reviser" model="OpenAI GPT-6 Astra" -->
Google's evaluation report tested each translation system on 1,500 speech segments across 12 language pairs, a narrower sample than the product's advertised language support.[^6]
Those pairs all involve English in one direction, so the reported results do not establish performance for every combination of supported languages.[^6]
The report measures the delay before translated speech starts separately from the average lag between a source word and its translation; the faster startup figure should not be read as the delay throughout a conversation.[^6]
<!-- /add -->

Android Authority reports that Live Translate also improves automatic echo reduction, helping prevent spoken output from interfering with listening on speakers and wearables.[^3]
Google says the translation model supports more than 70 languages.[^1]
For Google Meet, rollout starts with eligible Google AI subscribers; eligible Workspace subscribers are listed as coming soon.[^1]

The release also extends beyond translation: 9to5Google reports that Search Live is getting visual responses alongside spoken answers, rolling out globally in the weeks following Google's December 2, 2026 announcement.[^4]
The outlet describes Antigravity's voice mode as a way to brainstorm, start tasks across files and debug hands-free.[^4]
<!-- add role="reviser" model="OpenAI GPT-6 Astra" -->
Google says Antigravity allows spoken approval of routine steps, but actions it classifies as high impact still require a click.[^1]
<!-- /add -->
Google says both audio models will power its intelligent eyewear launching on December 10, 2026.[^1]

## Developer voices and audio costs

Android Authority reports that developers get more than 2,000 preset voices through Google AI Studio and the Gemini Live API.[^3]
Its coverage also notes new local accent options in the Gemini app for the US, UK, India, Indonesia, South Korea and Brazil.[^3]
Google calls its camera and screen monitoring feature “proactive video”; developers can enable it in AI Studio or use it in API preview so the model speaks when a scene changes.[^1]
Custom voice replication is limited to Tier 3 API projects, with verbal consent verification and safety safeguards, Google says.[^1]
<!-- add role="reviser" model="OpenAI GPT-6 Astra" -->
Google also says audio output from both models carries an imperceptible SynthID watermark intended to identify AI-generated speech.[^1]
<!-- /add -->

Google's pricing page, retrieved on December 3, 2026, lists paid audio input and output at $3 and $12 per million tokens respectively for Gemini 4 Live.[^5]
For Live Translate, the corresponding audio rates are $3.50 and $21 per million tokens; the page also lists free-tier access for both models.[^5]
