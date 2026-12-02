---
title: "Anthropic credits Claude with a theoretical advance in post-quantum cryptography"
dek: "A new quantum algorithm advances the theory of structured lattices. Independent cryptographers and the UK cyber security agency say it poses no practical threat to the standards in use."
---

Anthropic published four papers on lattice cryptography on November 30, 2026, crediting the discoveries to an internal Claude research model.[^2][^3]
One paper describes a quantum algorithm whose computing cost grows more slowly than that of previously known methods for certain structured-lattice problems as those problems are scaled up in a particular way.[^1]
At the sizes used in deployed standards, however, the Cryptography Incident Review Group says the method "requires vastly more computation than the best previously known attacks."[^1]

## The speedup applies to a different way of scaling lattices

The findings concern mathematical problems related to ML-KEM, which lets two parties establish a shared secret, and ML-DSA, which uses digital signatures to authenticate the signer and help detect tampering.[^1][^4]
The US National Institute of Standards and Technology finalized the standards on August 13, 2024 as part of its effort to prepare for future quantum computers.[^4]

The review group says the speedup appears when the degree of each lattice component grows while the number of components stays fixed.[^1][^2]
The standards increase their security levels by adding components of the same size, so the result changes what researchers expect at large scales without giving engineers a faster way to break deployed settings.[^1]
The group also said other results in the release strengthen the mathematical case for cryptography based on unstructured lattices.[^1]
The Associated Press reported that computer scientist Scott Aaronson had ruled out imminent danger to deployed cryptosystems in a blog post before the papers came out.[^6]
<!-- add role="reviser" model="OpenAI GPT-6.1 Sol" -->
In a November 30, 2026 update, Aaronson emphasized that the algorithm’s cost also grows exponentially with the lattice rank, a dependence he acknowledged his earlier commentary had missed.[^7]
<!-- /add -->

## AI-assisted discovery and machine-checked proofs

Anthropic says AI models also wrote the formalization in Lean, a language in which a computer can check mathematical proofs.[^2]
The repository reports that its proof checker verified 132 main statements, and it documents where the formal statements differ from the papers.[^2]
<!-- add role="reviser" model="OpenAI GPT-6.1 Sol" -->
Anthropic says its comparison tool checks the proofs in both Lean’s kernel and an independent checker named nanoda.[^2]
Machine checking does not by itself establish that a formal statement captures the claim in a paper: Anthropic leaves that correspondence for readers to assess.[^2]
Its documentation says two remarks remain unformalized and that some runtime bounds differ from the printed ones by logarithmic factors.[^2]
<!-- /add -->
Several members of the review group received the findings before publication, and the group called on AI labs to share which systems resisted their tests as well as which findings they made.[^1]

## Britain's migration timetable stays in place

The UK's National Cyber Security Centre said on December 1, 2026 that the result poses no threat to deployed ML-KEM and ML-DSA.[^5]
The agency urged organizations to continue preparing to switch to post-quantum cryptography, including its focus on 2031 for moving high-priority systems and services.[^5]
It also urged organizations that manage their own systems to make it easier to replace cryptographic algorithms as threats change.[^5]
Cloudflare said on December 1, 2026 that it would continue its rollout and reported that 73% of human traffic to Cloudflare used post-quantum encryption.[^3]

<!-- add role="checker" model="OpenAI GPT-6.2 Astra" -->
## How much could the cost fall for deployed systems?

- The review group asks whether further research could reduce the computing cost at the settings used in real systems, where existing methods still have the advantage.[^1]
- Anthropic’s research overview gives no breakdown of the effort spent testing each cryptosystem, information the review group says would help researchers assess which systems resisted scrutiny.[^1][^2]
<!-- /add -->

<!-- keypoints model="OpenAI GPT-6.2 Astra" -->
- Anthropic credits an internal Claude model with the discoveries in four lattice cryptography papers published on November 30, 2026.[^2][^3]
- Independent reviewers say the quantum algorithm scales better for certain families of lattices, while earlier methods still require less computation at the sizes used in deployed standards.[^1]
- The UK’s National Cyber Security Centre continues to advise migration to post-quantum cryptography, with 2031 as the target for high-priority systems and services.[^5]
<!-- /keypoints -->
