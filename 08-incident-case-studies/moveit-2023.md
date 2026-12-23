# MOVEit Transfer Mass Exploitation (2023)

**Target:** Customers of MOVEit Transfer, a managed file transfer product | **Type:** Zero-day exploitation and mass data theft | **Impact:** About 2,771 organizations and 95.8 million individuals, per a May 2024 tally

## Summary
The Cl0p group exploited an unknown SQL injection flaw in MOVEit Transfer, a product organizations use to exchange sensitive files. It stole data from many victims in a short time and then extorted them.

## Timeline
| Date | Event |
|------|-------|
| 27 May 2023 | Mandiant sees exploitation of the flaw; earlier injection attempts were observed from 9 May |
| 31 May 2023 | Progress Software discloses the flaw and releases patches |
| 2 Jun 2023 | The flaw is assigned CVE-2023-34362 (CVSS 9.8) |
| 9 Jun 2023 | Patch for a second flaw, CVE-2023-35036 |
| 15 Jun 2023 | Patch for a third flaw, CVE-2023-35708 |
| 15 May 2024 | Emsisoft tally: 2,771 organizations and about 95.8 million individuals affected |

## How the attack worked
The flaw let an unauthenticated attacker reach the product's database through its web interface. Cl0p installed a web shell called LEMURLOOT that looked like a legitimate component, then took files stored in the product. Because MOVEit holds files that move between organizations, a single flaw exposed data of many victims at once.

## Attribution
CISA and other agencies attribute the campaign to Cl0p, also tracked as TA505, a Russian-speaking ransomware group. Cl0p claimed responsibility and said it deleted data taken from government victims.

## Impact
Victims included governments, universities, healthcare providers, and companies. Counts include overlap, since one person may be affected through several organizations.

## Lessons for defenders
1. Keep an inventory of file transfer and other internet-facing tools; they are favorite targets.
2. Be ready to patch within hours when a zero-day is announced.
3. Check for compromise after patching: the patch does not remove a web shell already installed.
4. Do not keep sensitive files in a transfer tool longer than needed.
5. Ask suppliers how they handle your data and how they notify you.

## Sources
- Emsisoft, Unpacking the MOVEit breach: https://www.emsisoft.com/en/blog/44123/unpacking-the-moveit-breach-statistics-and-analysis/
- Canadian Centre for Cyber Security, TA505 / Cl0p profile: https://cyber.gc.ca/en/guidance/profile-ta505-cl0p-ransomware
- SecurityWeek, MOVEit vulnerability: https://www.securityweek.com/ransomware-group-used-moveit-exploit-to-steal-data-from-dozens-of-organizations/amp/
- Cybersecurity Dive, MOVEit timeline: https://cybersecuritydive.com/news/moveit-breach-timeline/687417/
