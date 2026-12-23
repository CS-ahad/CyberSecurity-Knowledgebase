# Telus Digital Breach (2026)

**Target:** Telus Digital, the outsourcing and digital services arm of Canadian telecom Telus | **Type:** Cloud data theft and extortion | **Impact:** The attacker claims close to 1 petabyte of data; the company confirmed a security incident but the scale is unverified

## Summary
The ShinyHunters group claimed it stole between roughly 700 TB and 1 PB of data from Telus Digital, including data belonging to its business clients. The attack reportedly began not at Telus but with credentials taken from an earlier breach at another company.

## Timeline
| Date | Event |
|------|-------|
| Before 2026 | A breach at Salesloft Drift, a sales platform, exposes data that includes authentication material |
| Jan 2026 | BleepingComputer first contacts Telus about the claimed breach |
| 12 Mar 2026 | Telus Digital confirms it is investigating a security incident |
| Mar 2026 | The group reportedly demands US$65 million and Telus refuses to engage |

## How the attack worked (as reported)
Reporting says ShinyHunters searched the stolen Salesloft Drift data for secrets and found Google Cloud Platform credentials belonging to Telus. With them the group reached cloud data stores, found more passwords and API keys inside, and used those to expand access. These technical details come from third-party analysis and the attacker's claims; Telus has not published a full technical account.

## What is claimed to be stolen
Customer records, call metadata, voice recordings, and source code, spanning data of corporate clients (reportedly at least 28) and Telus's own telecom division. None of these claims is independently confirmed.

## Attribution
ShinyHunters claimed the attack. It is a financially motivated extortion group that has been tied to many breaches in 2026.

## Lessons for defenders
1. A breach at a supplier can hand attackers your credentials; rotate secrets after any third-party incident.
2. Do not store keys, tokens, and passwords in code repositories or cloud metadata.
3. Scan your own repositories for secrets before attackers do.
4. Outsourcers hold data of many clients, so one compromise multiplies; ask vendors how they protect cloud access.
5. Confirm and disclose promptly: the gap between first contact and confirmation was about two months.

## Sources
- BleepingComputer coverage via Telus Digital breach tracking: https://breachhistory.com/blog/telus-digital-breach-shinyhunters-1-petabyte-gcp-credential-chain
- SafeState, Telus Digital data breach: https://www.safestate.com/post/telus-digital-data-breach-exposes-customer-and-call-records
- Breached.company analysis: https://breached.company/telus-digital-shinyhunters-1-petabyte-breach-2026/
