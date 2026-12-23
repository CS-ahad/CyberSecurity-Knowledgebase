# Target Data Breach (2013)

**Target:** Target Corporation, US retailer | **Type:** Payment card and personal data theft | **Impact:** About 40 million payment cards and personal information of up to 70 million people

## Summary
Attackers stole network credentials from an HVAC contractor, used them to reach Target's network, and installed malware on point-of-sale terminals. The theft took place during the holiday shopping season.

## Timeline
| Date | Event |
|------|-------|
| Autumn 2013 | The contractor, Fazio Mechanical Services, is compromised through malware-infected email, according to a US Senate staff report |
| ~12 Nov 2013 | Attackers reach Target's gateway server using the vendor's credentials, per the state investigation |
| 27 Nov – 15 Dec 2013 | Card data is stolen from point-of-sale systems |
| 12 Dec 2013 | The US Department of Justice contacts Target about the breach |
| 19 Dec 2013 | Target publicly confirms the breach |
| 10 Jan 2014 | Target discloses that personal data of up to 70 million people was also taken |
| May 2017 | Target settles with 47 states and the District of Columbia for US$18.5 million |

## How the attack worked
The contractor had network access for billing and project management. The attackers used its credentials to enter, moved toward the payment systems, installed malware that captured card data as it was processed in memory, and sent the data out. Fazio said it did not remotely monitor or control Target's heating or cooling systems.

## Why it was not stopped
The Senate staff report found Target appeared not to respond effectively to multiple automated warnings about malware installation and data exfiltration. Target learned of the breach from the Department of Justice, not from its own monitoring.

## Cost
Target reported US$292 million in cumulative breach expenses, offset by about US$90 million in insurance, for roughly US$202 million net.

## Lessons for defenders
1. Third-party access is your access: limit it to what the vendor needs and segment it.
2. Require strong authentication for vendor accounts.
3. Keep payment systems isolated from the rest of the network.
4. Alerts are useless unless someone acts on them; define who responds and how fast.
5. Test monitoring with exercises that simulate a vendor compromise.

## Sources
- US Senate Commerce Committee staff report: https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883%5C
- Dark Reading, HVAC contractor systems investigated: https://www.darkreading.com/attacks-breaches/target-breach-hvac-contractor-systems-investigated
- CSO Online, 11 steps attackers took to crack Target: https://www.csoonline.com/article/2601021/11-steps-attackers-took-to-crack-target.html
- Red River, Target breach summary: https://redriver.com/security/target-data-breach
