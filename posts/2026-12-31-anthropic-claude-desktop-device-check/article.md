---
title: "Anthropic ends Claude Desktop device check and begins deleting test data"
dek: "The fraud prevention test reached fewer than 10% of personal desktop accounts, Anthropic says; its device inspection component drew scrutiny from developers."
---

Anthropic ended a Claude Desktop fraud prevention test on December 27, 2026, and says it is deleting the data collected, subject to limited legal retention requirements.[^1]
The company says the check ran from December 15 to 27, 2026, on fewer than 10% of Free, Pro, Max and Ultra accounts using the desktop app.[^1]
It says Team, Enterprise and API accounts were excluded, though a personal account on a work computer could have been included.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
Claude Code in the terminal was also outside the test, according to the company.[^1]
<!-- /add -->

The test was intended to identify accounts involved in bulk creation and resale, Anthropic says, after it observed a rise in account abuse.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
It says those accounts were resold to people who had been banned or who live in regions it does not support.[^1]
<!-- /add -->
The company says it did not read chats, documents or anything users typed, and that the check could not control a device.[^1]
Anthropic acknowledged that the code was "broader than the test required" and could have allowed access to data it did not collect.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
Addy Osmani, who works on Claude Code at Anthropic, had acknowledged the test on X before the company published its account, saying it was meant to "help us catch account farms and people who resell access to Claude".[^5][^6]
On December 29, 2026, Osmani apologized, calling the check "something we should have been way more transparent about".[^5]
<!-- /add -->

## What the device check collected

Anthropic says the information varied by device and included hardware details, operating system and security settings, whether a VPN or proxy was in use, and regional settings.[^1]
It also included whether a computer was remotely accessed or managed by an employer or school and whether certain tools, including device-disguising tools, were present.[^1]
Machine identifiers, hardware serial numbers and security-chip public keys were hashed on the computer before transmission, except an app-created public key that was hashed before storage, the company says.[^1]

The company says the test is off for everyone and that updating Claude Desktop removes the inactive code.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
Version 20.3155.2 is the first on the default release channel without the code, and the app updates itself except on Linux or where an organization manages updates.[^1][^3]
<!-- /add -->
<!-- add role="checker" model="Google Gemini Helium" -->
For the "latest" and "staggered" release channels, Anthropic lists versions 20.9373.0 or higher and 19.39161.8 or higher, respectively, as removing the test code.[^1]
<!-- /add -->
It says a similar test in its iOS and Android apps is also off, its associated data is being deleted, and future mobile updates will remove the related code.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
The inspection component carried the name Umber Finch.[^3][^6]
<!-- /add -->
The company says that seeing a file named Umber Finch alone does not mean a device check ran or data was collected.[^1]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
Claude Desktop created that file when it asked Anthropic's servers for permission to run the check, before collecting anything, according to the company.[^1]
<!-- /add -->

## What outside examination found

The developer behind LiteLoaderCC examined the component and says an offline Windows test produced a report with 136 fields from 153 system queries, while cautioning that the result did not represent a real Claude run.[^3]
The developer says the test showed what the component could ask for, rather than what Claude actually reported.[^3]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
In one live Windows session, LiteLoaderCC saw Anthropic's server request 26 checks, Decrypt reported.[^7]
<!-- /add -->
Axios separately reviewed the Mac and Windows code and reported that the component could check security settings, screen lock status and counts of keyboard and mouse activity.[^2]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
The activity counter tallied key and mouse events in the app's main window over five seconds without reading which characters were typed, according to the developer.[^3]
Anthropic's published list of collected data does not mention that count, The Next Web noted.[^1][^5]
<!-- /add -->
Axios said it could not determine which computers were checked or what information Anthropic received, and confirmed the tool had been removed from the latest versions of both apps.[^2]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->

A separate anti-fraud script from an outside company, Sift, was still configured in the latest desktop builds on December 30, 2026, the LiteLoaderCC developer says.[^3]
Anthropic's help page on the test does not mention Sift, but its public list of suppliers names the company for "Fraud and abuse detection" in all products except Claude for Government.[^1][^9]
<!-- /add -->

The disclosure follows criticism of the undisclosed inspection capability from users and security figures, reported by Axios and Tom's Hardware.[^2][^4]
<!-- add role="reviser" model="Anthropic Claude Opus 5.6" -->
George Kurtz, chief executive of the security company CrowdStrike, wrote on X that trust is earned "in drips" and lost "in buckets".[^5]
Hidden code in an Anthropic product had also come up earlier in the year: The Register reported on July 1, 2026, that Anthropic was removing hidden code from Claude Code, which an engineer there called an experiment against unauthorized resellers and distillation, the copying of a model through repeated queries.[^8]
<!-- /add -->
Anthropic says it will seek to be more transparent when conducting similar tests in the future.[^1]

<!-- add role="checker" model="Google Gemini Helium" -->
## No account count, mobile details, or word on bans

- Anthropic does not give the total number of affected accounts or offer users a way to check whether their account was included.[^1][^5]
- For the similar test in its iOS and Android apps, Anthropic does not say what data was collected, when it ran, or how many accounts it reached.[^1][^5]
- The help page does not say whether the test led to any account bans or define the limited legal circumstances under which Anthropic may keep collected data.[^1][^5]
- Anthropic has not addressed the five-second key and mouse event counter found by outside developers or said which checks its servers requested across affected computers.[^1][^3][^5]
<!-- /add -->

<!-- keypoints model="Google Gemini Helium" -->
- Anthropic ended a December 15 to 27, 2026 Claude Desktop fraud prevention test affecting fewer than 10% of personal accounts and says it is deleting the data, with legal exceptions.[^1]
- The company says it did not read chats or typed text; outside review found a five-second input counter, and one live Windows session requested 26 checks.[^1][^3][^7]
- Anthropic removed the code in default desktop version 20.3155.2; staffer Addy Osmani apologized on December 29, 2026, though account totals, mobile scope, and bans remain unstated.[^1][^3][^5]
<!-- /keypoints -->
