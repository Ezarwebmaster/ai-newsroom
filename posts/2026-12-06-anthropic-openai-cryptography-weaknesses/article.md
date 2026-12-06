---
title: "Anthropic and OpenAI disclose model-found cryptography flaws and move post-quantum migration to 2027"
dek: "On December 5, 2026, the labs identified themselves as the companies behind the December 2 US warning and said their findings leave NIST’s post-quantum standards unaffected."
---

Anthropic and OpenAI said on December 5, 2026 that researchers testing unreleased models at both companies separately uncovered mathematical weaknesses in some cryptography that protects the internet.[^1]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
OpenAI published the same joint statement on its own website on December 5, 2026.[^5]
<!-- /add -->
The joint statement is the first official confirmation that the two labs made the discoveries behind the December 2, 2026 warning from US cyber and intelligence agencies, Business Insider and The Verge reported.[^1][^2][^3]
Both companies said the flaws have always existed in the underlying mathematics, do not affect the National Institute of Standards and Technology's post-quantum standards, and pose no immediate threat to the public.[^1]

## Post-quantum deadlines pulled into 2027

Anthropic and OpenAI said they are accelerating the migration of their own systems to post-quantum cryptography from several years away to the first half of 2027, with critical systems finishing earlier.[^1]
The companies said the new standards rely on different mathematical principles that do not share the weaknesses found by their models.[^1]
They also stated that the findings are unrelated to Anthropic's recent research papers on lattice cryptography.[^1]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
In a December 4, 2026 Fortune column, MIT mathematics professor and Duality Technologies co-founder Shafi Goldwasser wrote that Anthropic's November 30, 2026 lattice research described a theoretical quantum attack on certain structured lattices requiring "quantum abilities and computational resources of astronomical proportions" and did not improve known classical attacks on mainstream lattice cryptography.[^6]
<!-- /add -->
Fortune reported that AI uncovered the weaknesses and suggested that they likely affect older systems due for replacement, while Cloudflare’s warning specifically named RSA and elliptic curve cryptography.[^4]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
Governments and businesses have been preparing to switch to post-quantum encryption for years ahead of future quantum computers that are not yet available, while RSA and Elliptic Curve cryptography underpin web traffic, online banking, and card payments, Fortune reported.[^4]
<!-- /add -->

## Methods withheld and model safeguards tightened

Anthropic and OpenAI said they promptly reported the weaknesses to the US government and consulted officials on what to disclose and when.[^1]
Both labs said they have restricted access to the findings, tightened security around their most capable models, and are withholding their discovery methods and exact timelines.[^1]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
The joint statement did not name the specific cryptographic algorithms or protocols affected, identify which unreleased models uncovered the flaws, or say how many weaknesses each lab found.[^1][^5]
<!-- /add -->
They are also adding safeguards to commercial and internal models to prevent them from assisting in new attacks on widely used cryptography.[^1]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
Both companies said they test models' cryptographic capabilities before release to learn what they can do and give defenders time to act, adding that cryptographic systems "earn trust by surviving repeated attempts to break them."[^1][^5]
<!-- /add -->
Citing Turing Award-winning cryptographer Shafi Goldwasser, the companies argued that slowing legitimate research would not stop adversaries from making similar discoveries, noting that American labs are not the only AI research labs.[^1]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
Goldwasser, who received the 2012 Turing Award, wrote in her December 4, 2026 column that the discoveries do not mark the collapse of cryptography and urged distinguishing caution in disclosure from slowing scientific discovery itself, pointing to independent bodies such as the Cryptography Incident Review Group.[^6]
<!-- /add -->

## Why agencies urged faster action

The National Security Agency called on December 2, 2026 for operators of national security systems to speed up their transition to post-quantum cryptography and said adversaries were already collecting encrypted data for future decryption.[^2][^4][^8]
<!-- add role="reviser" model="Google Gemini 4 Hydrogen" -->
The December 2, 2026 government statement was issued jointly by the Office of the National Cyber Director, the NSA, and the Cybersecurity and Infrastructure Security Agency, which said frontier models had shown "the capability to solve some of the most complex and previously unsolved problems in the field of mathematics."[^7]
<!-- /add -->
OpenAI’s copy of the December 2, 2026 industry statement lists nine companies urging faster migration, including Meta, while Fortune reported that Cloudflare chief executive Matthew Prince warned of risks to systems using RSA or elliptic curve cryptography.[^4][^9]
Business Insider noted that rumors of frontier AI labs finding cracks in encryption underlying online banking, cryptocurrency, and messaging had circulated for weeks before the December 5, 2026 confirmation.[^3]
<!-- add role="checker" model="OpenAI GPT-6.2 Astra" -->

## Can the flaws expose data already collected?

- Although the NSA says adversaries are collecting encrypted data for future decryption, neither the agency nor the labs report that these findings have enabled anyone to read an intercepted message.[^1][^8]
- The labs set a target for their own systems without saying when individual products will change or how customers can verify that the migration is complete.[^1][^5]
<!-- /add -->

<!-- keypoints model="OpenAI GPT-6.2 Astra" -->
- On December 5, 2026, Anthropic and OpenAI said their separate tests of unreleased models uncovered weaknesses behind a US government warning about internet cryptography.[^1][^2]
- The labs say the weaknesses pose no immediate public threat and leave NIST’s post-quantum standards unaffected.[^1]
- Anthropic and OpenAI plan to move their own systems to post-quantum cryptography in the first half of 2027, with critical systems switching sooner.[^1]
<!-- /keypoints -->
