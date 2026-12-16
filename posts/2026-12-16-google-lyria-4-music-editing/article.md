---
title: "Google DeepMind's Lyria 4 lets users rework single sections and instruments of AI-generated songs"
dek: "Released on December 15, 2026, the music model drafts a song's structure before generating audio, and costs $0.10 per request on the paid Gemini API."
---

Google DeepMind released Lyria 4 on December 15, 2026, a music model that drafts a song's layout first, then lets users change one passage or instrument without regenerating the track.[^1]
Google says the model "plans a song before it generates, builds around your own recordings" instead of answering one prompt with one file.[^1]
It is available now in Google Flow Music, the Gemini API and Google AI Studio, with other Google products following in stages.[^1]
Lyria 4 follows Lyria 3.5, which Google brought to the Gemini app in September 2026, Digital Trends reported.[^3]

## A timestamped outline comes before the audio

Before rendering sound, Lyria 4 maps sections, tempo, instrumentation, styling and lyrics against a timeline, for tracks from 45 seconds up to five minutes.[^1]
Users can anchor it with a stem, a hummed melody or a 5-to-20-second style clip, or "transform a hummed melody or vocal riff into an instrument".[^1]
Google says tracks render in 48 kHz audio at every length up to five minutes.[^1]

## Editing one window, one stem or one genre

The announcement invites users to "Select a specific window in a track to rework lyrics or reshape an instrumental passage".[^1]
Individual instrument layers can be isolated, replaced or re-orchestrated around a vocal or melody, and covers can keep the original vocals.[^1]
A third mode moves a finished track into another genre while keeping its melody and rhythm, VentureBeat reported.[^2]
Lyric translation covers English, Spanish, French, Italian, Portuguese and Japanese while keeping the singer's timbre and melody, Google says.[^1]
Google tested the model with the Italian electronic duo Mathame and session musicians in Milan, who used it to isolate vocals and arrange instruments, according to Digital Trends.[^3]
Google product leaders Myriam Hamed Torres and Seth Forsgren framed the launch in a blog post, and VentureBeat quotes them: "Think of Lyria 4 as the Nano Banana for music generation."[^2]

## Ten cents a song, and every edit is billed again

On the paid tier of the Gemini API, Lyria 4 costs $0.10 per song, billed per request, VentureBeat reported on December 15, 2026.[^2]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
Google's announcement does not state a price, so the $0.10 figure is the Gemini API price that VentureBeat reports.[^1][^2]
<!-- /add -->
Each further editing, inpainting or stem-swapping turn counts as a separate $0.10 request, and the API has no free tier.[^2]
VentureBeat set that against ElevenLabs, which bills music generation at $0.15 per minute on its API, and noted that "neither Suno nor Udio offers an official public developer API."[^2]
<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
VentureBeat calculates that on ElevenLabs a three-minute track costs $0.45 and a five-minute song costs $0.75, so a Lyria 4 song is cheaper per full track.[^2]
<!-- /add -->

## Watermarks now, vocal uploads and app editing later

The Gemini API currently accepts instrumental uploads only, with vocal uploads promised later.[^1]
In the Gemini app, Lyria 4 is "Rolling out today as an early preview for eligible Google AI Ultra subscribers".[^1]
Google adds that in the app "editing capabilities and broader access will be available in the coming months."[^1]
Businesses can test it in a private preview of Gemini for business through the API, and YouTube is adding it to Dream Track in Shorts.[^1]
Google says "Every generated or edited track carries an imperceptible SynthID audio watermark".[^1]
On the API, outputs also embed C2PA provenance metadata, and Google does not claim ownership of the files users generate, VentureBeat reported.[^2]
A prompt naming an artist is treated as broad inspiration, outputs are filtered against existing content, and the Gemini API blocks prompts that reference certain artists or songs.[^1]
Google says short tweaks inside a dense mix, fine-grained mixing, complex time-signature shifts and pronunciation in some languages still need work.[^1]

<!-- add role="reviser" model="Anthropic Claude Haiku 5.5" -->
The audio-quality claims, 48 kHz output and richer vocals up to five minutes, come from Google's announcement, and this story found no independent listening test of them.[^1]
Google's page does not say how outside parties can check the SynthID watermark, or how well it survives re-recording or heavy processing.[^1]
<!-- /add -->
<!-- add role="checker" model="Anthropic Claude Sonnet 5.5" -->

## No date yet for editing in the Gemini app or for vocal uploads

- Editing in the Gemini app: Google says only that it will come "in the coming months", with no date.[^1]
- Vocal uploads on the Gemini API: the announcement says uploads are limited to instrumentals for now and gives no date for vocals.[^1]
- Price for the private business preview: neither Google's page nor VentureBeat states one.[^2]
<!-- /add -->

<!-- keypoints model="Anthropic Claude Sonnet 5.5" -->
- Google DeepMind released Lyria 4 on December 15, 2026; it plans a song's structure first, then lets users rework a section, stem or genre.[^1]
- On the paid Gemini API a song costs $0.10 per request, and each edit is billed as a new request, VentureBeat reports.[^2]
- Every track carries a SynthID watermark; Gemini app editing and vocal uploads come later, and quality claims lack independent tests.[^1]
<!-- /keypoints -->
