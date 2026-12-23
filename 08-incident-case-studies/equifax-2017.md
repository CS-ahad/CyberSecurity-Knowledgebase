# Equifax Data Breach (2017)

**Target:** Equifax, a US credit reporting company | **Type:** Data theft | **Impact:** Personal data of about 145 million people

## Summary
Attackers entered through a web application flaw for which a fix had already been published, stayed in the network for weeks, and pulled out names, Social Security numbers, birth dates, addresses, and driver's license numbers. The breach was detected late and disclosed about a month after discovery.

## Timeline
| Date | Event |
|------|-------|
| 7 Mar 2017 | Apache announces a critical flaw in Apache Struts and releases a fix |
| 10 Mar 2017 | First compromise of the dispute portal, according to later forensic analysis |
| ~13 May – 30 Jul 2017 | Attacker activity period described in the US indictment |
| 29 Jul 2017 | Expired security certificate is renewed; suspicious traffic becomes visible |
| 8 Sep 2017 | Equifax publicly announces the breach |
| 2020 | A US grand jury charges four members of the Chinese military |

## How the attack worked
The entry point was the portal where consumers dispute information on their credit reports. It ran a vulnerable version of Apache Struts, which had not been updated in time. Per the indictment, the attackers placed web shells for remote control, sent commands to databases, ran roughly 9,000 queries looking for credentials and personal data, and routed traffic through servers in China, Switzerland, and Singapore to hide the source.

## Why it was not stopped
- A known, fixable vulnerability stayed unpatched.
- An expired certificate prevented a security tool from inspecting traffic, so suspicious activity went unseen until it was renewed.
- Roughly a month passed between discovery and public disclosure.
- Stock sales by some executives in that window drew insider-trading accusations.

## Attribution
In 2020 a US grand jury indicted four members of the Chinese military. This is a criminal charge, not a verdict. Notably, the fraud wave many expected after the leak did not appear, and the indictment also alleges theft of trade secrets, which analysts read as pointing to intelligence collection rather than quick profit.

## Cost
Reporting put the settlement and security spending commitments at at least US$1.4 billion.

## Lessons for defenders
1. A published fix for an exploited flaw is the highest-priority patch.
2. Keep an asset inventory: you cannot patch software you do not know you run.
3. Monitor the security tooling itself, including certificates.
4. Disclosure speed is part of security.
5. Store only the data you need; the size of a leak scales with what you keep.

## Sources
- US Department of Justice press release on the indictment: https://www.justice.gov/opa/press-release/file/1246891/download
- Dark Reading, China's Military Behind 2017 Equifax Breach: https://www.darkreading.com/cyberattacks-data-breaches/china-s-military-behind-2017-equifax-breach-doj
- SC Media: https://www.scworld.com/news/u-s-indicts-four-chinese-military-members-over-equifax-breach
