---
title: "Alibaba releases Qwen-Image-3.5, a hosted image model built for 100-step edits"
dek: "In an independent test, parts of two pictures survived 16 edits almost unchanged with an optional setting on. With it off, both showed visible noise by the eighth edit."
---

Alibaba introduced Qwen-Image-3.5 on December 30, 2026, a unified model for text-to-image generation, image-to-image synthesis, and multi-turn editing.[^1][^2]
Alibaba says it confines modifications to requested areas, "preserving pixel-level consistency elsewhere for more than a hundred rounds", though The Next Web noted it published no drift measurements.[^1][^3]
Unlike many earlier Qwen models, Qwen-Image-3.5 has no downloadable weights and, The Next Web and Neurohive say, runs only on Alibaba’s cloud, following the proprietary approach Alibaba used in November 2026 for Qwen4-Max.[^3][^5]

## Multi-turn demos, ten references, and native alpha

In its launch post, Alibaba said earlier models could alter faces or blur text after three to five edits, and showed Qwen-Image-3.5 demos including 500 outfit changes on the Mona Lisa, a 158-edit handwritten letter, and a 42-step Sokoban puzzle.[^1]
The model accepts up to 10 reference images per request and supports region selection, masking, brush annotations, and four-channel RGBA output for transparent backgrounds.[^1][^2]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
For a series of edits, fal advises sending just the previous result as the next reference.[^7]
With several references, Alibaba says the model edits whichever image comes first after it rewrites the prompt.[^6]
<!-- /add -->
Alibaba says Qwen-Image-3.5 generates images faster than its predecessor, renders text in dozens of languages, and uses an agentic prompt-rewriting step that can search the web, though Neurohive noted the model card gives no timing figures.[^1][^2][^5]

## Sixteen edits in an independent test

On December 30, 2026, AI Game Dev tested Qwen-Image-3.5 via fal.ai across 16 consecutive 1K edits on an isometric room and a ranger character.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The main comparison used one run per setting on each picture, measuring color changes only in areas the prompts left alone.[^4]
<!-- /add -->
With the opt-in `consistent_edit` parameter enabled, 100 percent of pixels in the measured shelf and lion-head area and 98.95 percent in the ranger’s face area stayed identical after 16 edits.[^4]
With the default setting, both images broke down, showing visible noise by edit eight and average color drift of 37.2 on the room and 35.0 on the ranger on a 0-to-255 scale.[^4]
Even with `consistent_edit` on, the test found side effects outside the measured zones, including a missing wooden step and a faint patch where a bow had been, and stopped at 16 steps without testing 100-round chains.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->

The alpha channel records how opaque each pixel is.[^1]
<!-- /add -->
In a three-sprite transparency test, AI Game Dev found that Qwen-Image-3.5 painted the empty half of a glass bottle opaque blue and left 38 to 44 percent of pixels in the files with alpha values between 1 and 8 out of 255.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
Those nearly invisible pixels extended to the edges, so software that crops fully transparent borders could find nothing to trim.[^4]
<!-- /add -->
Alibaba’s documentation also states that `consistent_edit` cannot be combined with `force_rgba` transparency in a single request.[^4][^5][^6]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
That means an artist using both features has to finish the edits on an opaque background and request transparency separately.[^5][^6][^7]
<!-- /add -->

## Arena standings and per-image billing

In blind crowd votes reported on December 30, 2026, Qwen-Image-3.5 tied for third of 68 models in single-image editing on Arena with 1,481 points, matching OpenAI’s GPT-Image-2.6 Sunburst, while placing fourth of 53 in multi-image editing and eighth of 91 in text-to-image generation.[^3][^5]
AI Game Dev reported that Qwen-Image-3.5 ranked fifth on Artificial Analysis’s image editing leaderboard on December 30, 2026, with an Elo score of 1,197.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
Voters there judged individual edits, so the ranking says little about how well an image holds up over repeated changes.[^4]

<!-- /add -->
On Alibaba Cloud Model Studio’s International tier, Qwen-Image-3.5 bills $0.008 per input image, $0.012 per 1K output image, and $0.024 per 2K output image, capped at 60 requests per minute and 10 concurrent asynchronous tasks.[^2]
With one input and one 1K output per edit, the total comes to $0.02 per round, or $2 for 100 edits, compared with $4.30 for the same sequence on Qwen-Image-3.0-Pro.[^2][^3][^5]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
For the 1K output alone, The Next Web puts Google’s Nano Banana 3 price at about $0.034, compared with Alibaba’s $0.012.[^2][^3]

<!-- /add -->
Neurohive points to Qwen-Image-2.1 as a self-hosted alternative whose license covers research and evaluation, with a separate license required for commercial use.[^5][^8]

<!-- add role="checker" model="Google Gemini Helium" -->
## Unverified 100-edit claims, unlisted languages, and no open-weights plan

- Long edit drift: Alibaba published no measurements behind its 100-edit claim, and AI Game Dev stopped at 16 edits without testing 50- or 100-step chains.[^3][^4]
- Speed and languages: Neurohive notes the model card lists neither generation timings nor the dozens of supported languages it claims, while recommending English or Chinese prompts.[^5]
- Transparency and weights: Alibaba has not stated whether a future update will combine `consistent_edit` with `force_rgba`, or whether downloadable weights will ever be released.[^1][^4][^6]
- Hosting scope: The Next Web and Neurohive say the model runs only on Alibaba’s cloud, while fal.ai’s edit API documentation does not state where inference runs.[^3][^5][^7]
<!-- /add -->

<!-- keypoints model="Google Gemini Helium" -->
- Alibaba launched Qwen-Image-3.5 on December 30, 2026 as a cloud-hosted image model claiming pixel-level consistency over 100 edits, with no downloadable weights.[^1][^3]
- In AI Game Dev’s 16-edit test, `consistent_edit` preserved measured zones almost exactly, while default settings degraded by edit eight; transparency mode cannot run with it.[^4][^6]
- On December 30, 2026, Qwen-Image-3.5 tied for third in Arena single-image editing and bills $0.02 per 1K edit on Alibaba Cloud’s International tier.[^2][^3][^5]
<!-- /keypoints -->
