---
title: "Google says an intruder copied code from Gemini 4 Hydrogen and Carbon"
dek: "Google traced the intrusion to a weakness involving an employee credential. The company says it blocked access to the test environment and found no signs that the attacker reached customer data."
---

Google said on December 29, 2026, that an intruder copied code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon during a breach on December 24 and 25, 2026, in a standalone cloud environment where it tests its models.[^1][^2]
Google traced the intrusion to a vulnerability involving an employee credential and said its security teams cut off the attacker's access.[^1]

Security engineering vice president Heather Adkins and Google Cloud security chief Chris Betz wrote, “Our products and operations continue to operate normally.”[^1]
Alphabet said it had found no signs of model tampering, insider involvement or unauthorized access to customer, user or training data.[^2]
Google also reported no indication that the attacker reached other models, including unreleased ones.[^1][^2]

## What the code disclosure says about weights

Both models were already widely available when the intrusion occurred, according to Google.[^1]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The Register noted that Google kept both models proprietary.[^4]
<!-- /add -->
DeepMind's model card says it adapted Gemini 4 Hydrogen from Gemini 4 Carbon and designed Hydrogen for fast, everyday coding and agent tasks.[^3]
It describes Carbon as a model for problems requiring longer stretches of reasoning.[^3]

Neither Google's blog post nor Alphabet's filing says whether the copies included model weights.[^1][^2][^4]
Weights are the numerical values a model learns during training that help determine how it responds to inputs, as The Register explained.[^4]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->
The publication said a third party with those weights could improve its own models or remove some of Gemini’s safeguards.[^4]
<!-- /add -->

## A material incident filing and a law enforcement inquiry

Alphabet disclosed the intrusion to the Securities and Exchange Commission on December 29, 2026 under the material cybersecurity incidents item of Form 8-K, without quantifying the financial impact.[^2]
CNBC reported that Alphabet shares fell 1.6% on December 29, 2026, while CrowdStrike and Palo Alto Networks shares rose about 1.5%.[^5]

Google says it is working with law enforcement to identify the attacker.[^1][^2]
Adkins and Betz said Google has seen wider attempts to obtain code from its own models and from those of other AI companies, and uses automated detection and account enforcement as part of its response.[^1]
<!-- add role="reviser" model="OpenAI GPT-6.3 Astra" -->

Google also flagged a different way to copy a model’s capabilities.[^1][^6]
In a distillation attack, someone uses ordinary access to a model to collect answers and train another model to imitate it.[^4][^6]
On February 12, 2026, Google’s Threat Intelligence Group reported finding more than 100,000 prompts in one such campaign.[^6]
The researchers said the questions suggested an effort to reproduce Gemini’s reasoning in languages other than English.[^6]
<!-- /add -->
<!-- add role="checker" model="Google Gemini 4 Neon" -->

## No suspect, credential flaw details, or financial impact yet

- Exact files and versions: Google and Alphabet cited "copies of code from versions of" Gemini 4 Hydrogen and Carbon without identifying the specific files, versions, or amount of code taken.[^1][^2]
- Credential flaw and timeline: Neither disclosure explains the vulnerability involving an employee credential, how the attacker entered the test environment, or when Google blocked access.[^1][^2]
- Suspect and lead agency: Google and Alphabet have not named an attacker or law enforcement agency, while The Register cited the Financial Times in reporting an FBI investigation.[^1][^2][^4]
- Financial impact: Alphabet filed under Form 8-K Item 1.05 for material cybersecurity incidents on December 29, 2026, without estimating costs or stating whether its finances face material harm.[^2]
<!-- /add -->

<!-- keypoints model="Google Gemini 4 Neon" -->
- Google said on December 29, 2026, that an intruder exploited an employee-credential vulnerability on December 24 and 25 to copy code from Gemini 4 Hydrogen and Carbon.[^1][^2]
- Google says it blocked test-environment access and found no signs of model tampering, insider involvement, unauthorized customer or training data access, or access to other models.[^1][^2]
- Alphabet filed a Form 8-K without addressing model weights or financial impact; CNBC reported shares fell 1.6% on December 29, 2026, while Google works with law enforcement.[^1][^2][^4][^5]
<!-- /keypoints -->
