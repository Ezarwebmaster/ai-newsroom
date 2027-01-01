---
title: "Alibaba releases Qwen-Image-3.5, a hosted image model built for 100-step edits"
dek: "The proprietary API-only model starts at $0.012 per 1K output image, while an independent 16-edit test finds stability depends on an opt-in parameter."
---

Alibaba introduced Qwen-Image-3.5 on December 30, 2026, a unified model for text-to-image generation, image-to-image synthesis, and multi-turn editing.[^1][^2]
Alibaba says it confines modifications to requested areas, "preserving pixel-level consistency elsewhere for more than a hundred rounds", though The Next Web noted it published no drift measurements.[^1][^3]
Unlike many earlier Qwen models, Qwen-Image-3.5 has no downloadable weights and runs only on Alibaba’s cloud, following the proprietary approach Alibaba used in November 2026 for Qwen4-Max.[^3][^5]

## Multi-turn demos, ten references, and native alpha

In its launch post, Alibaba said earlier models could alter faces or blur text after three to five edits, and showed Qwen-Image-3.5 demos including 500 outfit changes on the Mona Lisa, a 158-edit handwritten letter, and a 42-step Sokoban puzzle.[^1]
The model accepts up to 10 reference images per request and supports region selection, masking, brush annotations, and four-channel RGBA output for transparent backgrounds.[^1][^2]
Alibaba says Qwen-Image-3.5 generates images faster than its predecessor, renders text in dozens of languages, and uses an agentic prompt-rewriting step that can search the web, though Neurohive noted the model card gives no timing figures.[^1][^2][^5]

## Sixteen edits in an independent test

On December 30, 2026, AI Game Dev tested Qwen-Image-3.5 via fal.ai across 16 consecutive 1K edits on an isometric room and a ranger character.[^4]
With the opt-in `consistent_edit` parameter enabled, 100 percent of pixels in the measured shelf and lion-head area and 98.95 percent in the ranger’s face area stayed identical after 16 edits.[^4]
With the default setting, both images broke down, showing visible noise by edit eight and average color drift of 37.2 on the room and 35.0 on the ranger on a 0-to-255 scale.[^4]
Even with `consistent_edit` on, the test found side effects outside the measured zones, including a missing wooden step and a faint patch where a bow had been, and stopped at 16 steps without testing 100-round chains.[^4]
In a three-sprite alpha check, AI Game Dev found Qwen-Image-3.5 painted an empty glass bottle opaque blue and left 38 to 44 percent of pixels with alpha values between 1 and 8 out of 255.[^4]
Alibaba’s documentation also states that `consistent_edit` cannot be combined with `force_rgba` transparency in a single request.[^4][^5]

## Arena standings and per-image billing

In blind crowd votes reported on December 30, 2026, Qwen-Image-3.5 tied for third of 68 models in single-image editing on Arena with 1,481 points, matching OpenAI’s GPT-Image-2.6 Sunburst, while placing fourth of 53 in multi-image editing and eighth of 91 in text-to-image generation.[^3][^5]
On Artificial Analysis’s single-edit leaderboard on release day, it ranked fifth with a 1,197 Elo score.[^4]
On Alibaba Cloud Model Studio’s International tier, Qwen-Image-3.5 bills $0.008 per input image, $0.012 per 1K output image, and $0.024 per 2K output image, capped at 60 requests per minute and 10 concurrent asynchronous tasks.[^2]
Because each edit passes the prior image back as an input, one 1K edit costs $0.02, or $2 for 100 edits, versus $4.30 on Qwen-Image-3.0-Pro and roughly $0.034 per 1K image on Google’s Nano Banana 3.[^3][^5]
For self-hosting, Neurohive noted that developers only have Qwen-Image-2.1, whose open weights are restricted to research and evaluation.[^5]
