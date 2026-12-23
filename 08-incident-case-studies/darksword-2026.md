# DarkSword iPhone Exploit Kit (2026)

**Target:** iPhones running iOS 18.4 through 18.7 | **Type:** Zero-day exploit chain used in web-based attacks | **Impact:** Data and cryptocurrency theft and espionage; iVerify estimated up to 270 million devices could be susceptible

## Summary
In March 2026 Google, iVerify, and Lookout revealed DarkSword, a full exploit chain that took over iPhones simply by visiting a malicious or compromised website. It had been used by several groups since at least November 2025.

## Timeline
| Date | Event |
|------|-------|
| Nov 2025 | First observed use, including by a Turkish commercial surveillance vendor, PARS Defense |
| Late 2025 | Google reports the flaws to Apple |
| Early Mar 2026 | The related Coruna exploit kit is disclosed |
| 18 Mar 2026 | Google Threat Intelligence Group, iVerify, and Lookout publish research on DarkSword |

## How it worked
DarkSword chained six vulnerabilities, three of them zero-days, to escape the browser's protections and reach the device. Reported targets were in Saudi Arabia, Turkey, Malaysia, and Ukraine. It deployed three malware families that steal data and cryptocurrency. The attacks were watering-hole style, so they were not individually targeted: any vulnerable visitor to an infected site was at risk.

## Actors
Several groups used it. Google tracks one as UNC6353, which Lookout suggests may be a Russia-backed privateer or criminal proxy. A Turkish commercial surveillance vendor, PARS Defense, also used it. Lookout found signs that a large language model was used to help expand the code.

## Why it matters
The same chain was shared across spies, vendors, and criminals, which shows how exploit tools spread. Both DarkSword and Coruna suggest a secondary market for used exploits.

## What to do
Update to a current iOS version. Researchers advised iOS 26.3.1 or 18.7.6 or later, which patch all six flaws. Turn on automatic updates.

## Lessons for defenders
1. Delayed phone updates are a real risk, not just on computers.
2. Mobile devices need patching policies like laptops do.
3. Mobile device management should flag devices stuck on old OS versions.
4. Expect exploit tools to move from targeted use to wide use over time.

## Sources
- Google Threat Intelligence Group, The Proliferation of DarkSword: https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain
- BleepingComputer, New DarkSword iOS exploit: https://bleepingcomputer.com/news/security/new-darksword-ios-exploit-used-in-infostealer-attack-on-iphones
- SecurityWeek, DarkSword exploit kit used by state-sponsored hackers and spyware vendors: https://www.securityweek.com/darksword-ios-exploit-kit-used-by-state-sponsored-hackers-spyware-vendors/amp/
- CyberScoop, Second iOS exploit kit emerges: https://cyberscoop.com/second-ios-exploit-kit-emerges/
