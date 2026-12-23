# WannaCry Ransomware (2017)

**Target:** Organizations worldwide, including the UK National Health Service | **Type:** Self-spreading ransomware | **Impact:** About 200,000 computers in roughly three days

## Summary
WannaCry encrypted files and demanded payment in Bitcoin. What made it unusual was that it spread on its own across networks, with no user click required.

## Timeline
| Date | Event |
|------|-------|
| Before May 2017 | Microsoft releases a fix for the Windows flaw later exploited |
| 12 May 2017 | WannaCry begins spreading worldwide |
| 12–15 May 2017 | A researcher registers a domain the malware checks, which stops further spread |
| Dec 2017 | The US, UK, Australia, Canada, and Japan attribute it to North Korea |
| Sep 2018 | The US Department of Justice files criminal charges |

## How the attack worked
The worm exploited a flaw in the Windows file-sharing protocol (SMB) using a tool known as EternalBlue. The tool was originally discovered by the US National Security Agency and later leaked publicly by a group called Shadow Brokers. Once on one machine, the worm scanned for other vulnerable machines and infected them.

## Impact
The NHS was among the hardest hit: systems at roughly a third of hospital trusts were disrupted and about 19,000 appointments were cancelled. Other victims included large companies in several countries.

## How it was stopped
A British researcher noticed the malware checked whether a specific internet domain was reachable and stopped if it was. Registering that domain halted the spread, but machines already infected stayed encrypted.

## Attribution
Several governments attribute WannaCry to North Korea, including the Lazarus group, and the US filed charges. North Korea denies this. Reporting suggests the goal was money, yet only about US$140,000 was paid against losses estimated in the billions. UK reporting also suggested the NHS was not a specific target.

## Lessons for defenders
1. Install critical patches fast, especially for flaws with public exploits.
2. Disable or restrict SMB where it is not needed, and segment networks.
3. Keep offline, tested backups.
4. Know which systems are unsupported or unpatchable and isolate them.

## Sources
- Council on Foreign Relations, WannaCry: https://www.cfr.org/cyber-operations/wannacry
- NPR, Britain says North Korea was likely behind WannaCry: https://www.npr.org/sections/thetwo-way/2017/10/27/560392812/britain-says-north-korea-was-likely-behind-wannacry-attack-that-hit-hospitals
- Check Point, WannaCry kill switch: https://blog.checkpoint.com/2017/05/15/wannacry-new-kill-switch-new-sinkhole/
- ITPro, What is WannaCry: https://www.itpro.com/wannacry/34352/what-is-wannacry
