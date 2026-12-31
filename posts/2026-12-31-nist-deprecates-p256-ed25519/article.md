---
title: "NIST deprecates P-256 and Ed25519 now and will disallow them after 2027"
dek: "The December 30, 2026 update ends approval for the widely used curves eight years earlier than NIST’s October report, as five U.S. agencies name the algorithms to move first."
---

The National Institute of Standards and Technology (NIST) declared P-256, Ed25519 and other elliptic curves smaller than 384 bits deprecated on December 30, 2026, and set them to be disallowed after December 31, 2027.[^1]
Deprecated algorithms may still be used but may present some level of security risk, and NIST recommends migrating off these curves now.[^1][^7]
For standalone uses, NIST identifies a legacy-use exception: checking signatures and recomputing keys for information that is already protected.[^1][^7]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
NIST’s detailed table also permits a disallowed signature algorithm as one component of a dual signature if another component is approved for signature generation.[^7]
<!-- /add -->
The change reaches common tools: P-256 protects a large share of HTTPS traffic, and Ed25519 has been OpenSSH’s default for new keys since 2023, SiliconANGLE reported.[^4]

## Eight years sooner for P-256 and Ed25519

NIST’s report IR 8547, dated October 2026, had planned to deprecate quantum-vulnerable public-key cryptography after 2030 and disallow it after 2035.[^3]
The new status page replaces the dates in that report.[^1]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
The October report had already called for federal high-value and high-impact systems to adopt post-quantum key establishment by December 31, 2030, and digital signatures by December 31, 2031.[^3][^9]
<!-- /add -->
RSA and elliptic curves of 384 bits or more become deprecated after December 31, 2028.[^1]
NIST plans to disallow quantum-vulnerable public-key algorithms generally after December 31, 2032.[^1]
Some finite-field Diffie-Hellman and MQV parameters, those of the type defined in FIPS 186, are disallowed already.[^1]

NIST gave two reasons: progress toward a quantum computer able to break cryptography, and attacks on traditional public-key algorithms recently disclosed by U.S. frontier AI labs, which the government calls “super intelligence” (SI) labs.[^1]
The agency said it “remains confident in the security of its PQC standards”, meaning its post-quantum algorithms ML-KEM, ML-DSA and SLH-DSA.[^1]

## Four families named for faster migration

NIST also joined the National Security Agency, the Cybersecurity and Infrastructure Security Agency and the offices of the national intelligence and cyber directors in a joint statement the same day.[^2]
It lists the Digital Signature Algorithm (DSA), deprecated Diffie-Hellman groups, pairing-based elliptic curve cryptography and prime-field elliptic curves other than P-384 or P-521.[^2]
The agencies call the first three the most vulnerable and say they “should be mitigated immediately”.[^2]
Elliptic curve cryptography should be “quickly transitioned”, following NSA, NIST and CISA guidance.[^2]
Where an interim step is needed, industry should move to algorithms still approved under NIST’s revised guidelines.[^2]
High-value assets come first when algorithms and exposure are the same.[^2]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
The agencies also say organizations should weigh long-term confidentiality, trust and authentication keys, exposure to attack and the time needed to transition.[^2]
<!-- /add -->

Officials told reporters the follow-up does not reflect a worse situation than on December 2, 2026, when three agencies first warned of the labs’ discoveries.[^2][^5][^6]
“We haven’t seen anything that has made it more dire,” one senior administration official said, according to CyberScoop.[^6]
The aim, the official said, was to help defenders with limited resources decide what to fix first.[^6]
Officials are particularly concerned about older systems that still use DSA in critical sectors, The Record reported.[^5]
<!-- add role="reviser" model="OpenAI GPT-6.1 Terra" -->
Officials did not say whether adversaries had reproduced the discoveries or broken the named standards, The Record reported.[^5]
Johns Hopkins computer science professor Matthew Green told Axios that cryptographers know of no public attacks capable of breaking DSA at standard key sizes.[^8]
<!-- /add -->
Where rapid migration is difficult, they recommended compensating controls such as taking systems off the internet.[^5]
