---
title: "Anthropic ends Claude Desktop device check and begins deleting test data"
dek: "The fraud prevention test reached a minority of personal desktop accounts, Anthropic says, after a device inspection component drew scrutiny from developers."
---

Anthropic ended a Claude Desktop fraud prevention test on December 27, 2026, and says it is deleting the data collected, subject to limited legal retention requirements.[^1]
The company says the check ran from December 15 to 27, 2026, on fewer than 10% of Free, Pro, Max and Ultra accounts using the desktop app.[^1]
It says Team, Enterprise and API accounts were excluded, though a personal account on a work computer could have been included.[^1]

The test was intended to identify accounts involved in bulk creation and resale, Anthropic says, after it observed a rise in account abuse.[^1]
The company says it did not read chats, documents or anything users typed, and that the check could not control a device.[^1]
Anthropic acknowledged that the code was "broader than the test required" and could have allowed access to data it did not collect.[^1]

## What the device check collected

Anthropic says the information varied by device and included hardware details, operating system and security settings, whether a VPN or proxy was in use, and regional settings.[^1]
It also included whether a computer was remotely accessed or managed by an employer or school and whether certain tools, including device-disguising tools, were present.[^1]
Machine identifiers, hardware serial numbers and security-chip public keys were hashed on the computer before transmission, except an app-created public key that was hashed before storage, the company says.[^1]

The company says the test is off for everyone and that updating Claude Desktop removes the inactive code.[^1]
It says a similar test in its iOS and Android apps is also off, its associated data is being deleted, and future mobile updates will remove the related code.[^1]
The company says that seeing a file named Umber Finch alone does not mean a device check ran or data was collected.[^1]

## What outside examination found

The developer behind LiteLoaderCC examined the component and says an offline Windows test produced a report with 136 fields from 153 system queries, while cautioning that the result did not represent a real Claude run.[^3]
The developer says the test showed what the component could ask for, rather than what Claude actually reported.[^3]
Axios separately reviewed the Mac and Windows code and reported that the component could check security settings, screen lock status and counts of keyboard and mouse activity.[^2]
Axios said it could not determine which computers were checked or what information Anthropic received, and confirmed the tool had been removed from the latest versions of both apps.[^2]

The disclosure follows criticism of the undisclosed inspection capability from users and security figures, reported by Axios and Tom's Hardware.[^2][^4]
Anthropic says it will seek to be more transparent when conducting similar tests in the future.[^1]
