# Shamoon: The Saudi Aramco Attack (2012)

**Target:** Saudi Aramco | **Type:** Destructive wiper malware | **Impact:** About 30,000 workstations (some sources say up to 35,000) and the main corporate network down for over a week

## Summary
On 15 August 2012 a wiper called Shamoon erased the disks of computers across Saudi Aramco. It stole nothing for profit. Its purpose was destruction and disruption.

## Timeline
| Date | Event |
|------|-------|
| Mid-Aug 2012 | A group calling itself "Cutting Sword of Justice" claims responsibility |
| 15 Aug 2012, 11:08 | Time at which the malware's built-in trigger starts wiping |
| Following days | Corporate network is shut down for more than a week while systems are rebuilt |
| Later years | Shamoon variants return and hit organizations in the Gulf |

## How the attack worked
Shamoon spread to workstations and overwrote disk data, making machines unusable. Researchers found a hard-coded trigger time that matched the time the claiming group stated, which supported the claim's authenticity.

## Why it matters
Recovery speed, not prevention alone, decided how long the company was disrupted. The case is a standard example for backup, rebuild, and crisis-management planning.

## Attribution
The group claimed the attack as protest against the Saudi government. Saudi authorities stated that an organized foreign group was responsible. Many analysts assess it as a state-backed operation linked to Iran, but this has not been conclusively established in public, so treat it as assessed, not proven. Some analysts have speculated about motives tied to oil-market tensions in 2012; that remains speculation.

## Lessons for defenders
1. Test full restore from backup, not just that backups exist.
2. Plan and rehearse a rebuild of thousands of endpoints.
3. Segment networks so a wiper cannot reach everything.
4. Prepare communication and fallback operations for long outages.
5. Wiper attacks need a different mindset from data theft: speed of containment matters most.

## Sources
- Council on Foreign Relations, Compromise of Saudi Aramco and RasGas: https://www.cfr.org/cyber-operations/compromise-of-saudi-aramco-and-rasgas
- Dark Reading, Shamoon, Saudi Aramco, and Targeted Destruction: https://www.darkreading.com/attacks-breaches/shamoon-saudi-aramco-and-targeted-destruction
- Computerworld, kill timer found in Shamoon: https://www.computerworld.com/article/2491501/malware-vulnerabilities/kill-timer-found-in-shamoon-malware-suggests-possible-connection-to-saudi-ar.html
- SecurityWeek, Shamoon wiper attacks return to the Gulf: https://www.securityweek.com/shamoon-wiper-attacks-return-gulf/amp/
