# SolarWinds Supply Chain Attack (2020)

**Target:** SolarWinds Orion software and its customers | **Type:** Software supply chain compromise, espionage | **Impact:** Up to 18,000 organizations received the tainted update; a much smaller number were actively exploited

## Summary
Attackers broke into SolarWinds' software build environment and inserted a backdoor, known as SUNBURST, into updates of its Orion network management product. Customers who installed the signed update unknowingly gave the attackers a way in.

## Timeline
| Date | Event |
|------|-------|
| 2019 | Attackers gain access to SolarWinds' network and test code injection into Orion (possibly as early as January 2019, per SolarWinds' CEO) |
| Mar–Jun 2020 | Trojanized Orion updates are distributed to customers |
| 13 Dec 2020 | The attack is publicly reported after FireEye discovers it |
| Dec 2020 | A domain used by the backdoor is turned into a kill switch to stop SUNBURST from running |
| 15 Apr 2021 | The US government formally attributes the operation to Russia's Foreign Intelligence Service (SVR) |

## How the attack worked
The malicious code was added to Orion builds, so the update looked legitimate and was digitally signed. Once installed, SUNBURST waited, checked that no security or forensic tools were running, and then contacted the attackers. The attackers then picked a small number of high-value victims for follow-on activity, using additional tools such as TEARDROP.

## Impact
US government assessments say nine federal agencies and about 100 private companies disclosed follow-on compromises. Affected organizations included major technology companies and several US government departments.

## Attribution
The US and UK governments attributed the operation to the SVR, with the US stating high confidence. Russia denies involvement. Researchers track the group as APT29 (also called Cozy Bear).

## Why it was hard to detect
Dwell time exceeded a year. The backdoor blended in with normal SolarWinds activity, avoided analysis tools, and arrived through a trusted channel.

## Lessons for defenders
1. A trusted update is not automatically a safe update: monitor what software does after installation.
2. Secure and monitor your build pipeline, not only your products.
3. Limit what management tools can reach, and segment them from critical systems.
4. Ask suppliers how they protect their build and update process.
5. Log outbound connections from servers that should rarely talk to the internet.

## Sources
- US National Counterintelligence and Security Center summary: https://www.dni.gov/files/NCSC/documents/SafeguardingOurFuture/SolarWinds Orion Software Supply Chain Attack.pdf
- MITRE ATT&CK, SolarWinds Compromise: https://attack.mitre.org/campaigns/C0024/
- SolarWinds 10-K filing for FY2020: https://www.sec.gov/Archives/edgar/data/1739942/000173994221000043/swi-20201231.htm
- NPR, What we know: https://www.npr.org/2020/12/15/946776718/what-we-know-about-russias-latest-alleged-hack-of-the-u-s-government
