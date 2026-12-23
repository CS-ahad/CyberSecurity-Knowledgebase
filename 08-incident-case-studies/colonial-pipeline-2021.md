# Colonial Pipeline Ransomware Attack (2021)

**Target:** Colonial Pipeline, operator of the largest fuel pipeline in the United States | **Type:** Ransomware | **Impact:** Pipeline shut down for about six days, fuel shortages across the US Southeast

## Summary
In May 2021 the DarkSide ransomware group encrypted Colonial Pipeline's IT systems. The company shut down pipeline operations as a precaution, which disrupted fuel supply and triggered a regional emergency declaration across 17 states. The company paid a ransom, and the US government later recovered part of it.

## Timeline
| Date | Event |
|------|-------|
| 6 May 2021 | Initial intrusion and data theft |
| 7 May 2021 | Ransomware is deployed; Colonial detects it, shuts down the pipeline, and calls investigators and law enforcement |
| 7–8 May 2021 | Colonial pays 75 bitcoin (about US$4.4 million) and receives a decryption tool |
| 9 May 2021 | US President declares a regional emergency |
| 10 May 2021 | FBI confirms DarkSide is responsible |
| 12 May 2021 | Pipeline operations restart |
| 7 Jun 2021 | US Department of Justice announces it recovered 63.7 bitcoin (about US$2.3 million) of the ransom |

## How the attack worked
Colonial's CEO told a Senate committee that the attackers got in through a legacy VPN account. The account was protected only by a password, with no multi-factor authentication, and the company believed it was no longer in use. Mandiant, the investigating firm, said the password likely appeared in an unrelated data breach and may have been reused, though investigators could not confirm exactly how the attackers obtained it.

The ransomware hit the company's business (IT) systems. Colonial chose to stop the pipeline itself because it could not be sure it could bill for fuel and operate safely while those systems were down.

## Impact
Fuel supply was disrupted along the US East Coast. In some areas people rushed to buy gasoline, and a US consumer safety agency warned against filling plastic bags with fuel.

## Attribution
The FBI attributed the attack to DarkSide, a ransomware-as-a-service group believed to operate from Russia or Eastern Europe. The attack was carried out by an affiliate of the group. DarkSide later announced it was shutting down.

## Cost
Colonial paid about US$4.4 million, and about US$2.3 million of it was recovered, so the net ransom loss was roughly US$2.1 million, not counting recovery and investigation costs.

## Lessons for defenders
1. Require multi-factor authentication on every remote access path, VPNs included.
2. Find and disable unused accounts and legacy access.
3. Do not reuse passwords; check staff credentials against known breaches.
4. Separate IT and operational systems so an IT incident does not force a shutdown of operations.
5. Decide in advance who can authorize paying a ransom, and talk to law enforcement early.

## Sources
- Dark Reading, Colonial Pipeline CEO on the legacy VPN account: https://www.darkreading.com/attacks-breaches/colonial-pipeline-ceo-ransomware-attack-started-via-pilfered-legacy-vpn-account
- Al Jazeera, Hackers breached Colonial Pipeline with one compromised password: https://www.aljazeera.com/economy/2021/6/4/hackers-breached-colonial-pipeline-with-one-compromised-password
- Fortune, US recovered majority of ransom: https://fortune.com/2021/06/07/colonial-pipeline-ransom-hacking-recovery/
- TechTarget, Colonial Pipeline hack explained: https://www.techtarget.com/whatis/feature/Colonial-Pipeline-hack-explained-Everything-you-need-to-know
