# Attack on Poland's Energy Sector with DynoWiper (2025)

**Target:** Two combined heat and power (CHP) plants and a renewable energy management system in Poland | **Type:** Destructive wiper malware | **Impact:** Attempted disruption; officials and researchers report no blackout and no confirmed operational disruption

## Summary
On 29–30 December 2025 attackers tried to destroy data on systems in Poland's energy sector using a new wiper called DynoWiper. Polish officials described it as the largest cyberattack against the country in years. The attack was stopped before it caused a power outage.

## Timeline
| Date | Event |
|------|-------|
| 29 Dec 2025 | DynoWiper samples are deployed in a shared directory in the victim's domain; endpoint security blocks execution |
| 29–30 Dec 2025 | Two CHP plants and a renewable energy management system are targeted |
| Jan 2026 | Polish officials blame Russia |
| 30 Jan 2026 | ESET publishes its analysis and attributes DynoWiper to Sandworm with medium confidence |

## How the attack worked
DynoWiper deletes files across fixed and removable drives. Polish reporting says at the CHP plant it was spread through the Active Directory domain with a PowerShell script run on a domain controller. ESET found the malware aimed at the IT environment, with no functionality targeting industrial control components. Installed endpoint protection interfered with execution of all three samples.

## Why it did not cause an outage
The attack was blocked or limited by security tooling, and officials said it was thwarted before it could cause a blackout. Reports say the attackers may have tested their tools on virtual machines first.

## Attribution
ESET attributes it with medium confidence to Sandworm, a Russia-aligned group linked to Russian military intelligence, based on similarities to the ZOV wiper used in Ukraine and on the group's history of targeting Polish energy companies. The timing came on the tenth anniversary of Sandworm's 2015 attack on Ukraine's power grid. Polish officials attribute it to Russia.

## Lessons for defenders
1. Endpoint detection can stop a destructive attack; keep it installed on domain-connected machines and watch for tampering.
2. Domain controllers are the highest-value target; restrict who can run scripts on them and monitor them closely.
3. Separate IT and operational technology networks so an IT intrusion cannot reach industrial control.
4. Keep offline backups for restoring Active Directory.
5. Treat attacks on energy as a continuing campaign, not a single event.

## Sources
- ESET Research, Sandworm attacks energy company in Poland with DynoWiper: https://www.eset.com/us/about/newsroom/research/eset-research-russian-sandwormapt-attacks-energy-company-poland-with-dynowiper
- ESET, DynoWiper update: technical analysis and attribution: https://eset.com/blog/en/research/dynowiper-update-technical-analysis-attribution/
- SecurityWeek, Sandworm blamed for cyberattack on Polish power grid: https://www.securityweek.com/russian-sandworm-hackers-blamed-for-cyberattack-on-polish-power-grid/amp/
- The Hacker News, Poland attributes December cyberattack: https://thehackernews.com/2026/01/poland-attributes-december-cyber.html
