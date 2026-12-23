# Canvas (Instructure) Breach (2026)

**Target:** Instructure, maker of the Canvas learning management system | **Type:** Data theft and extortion | **Impact:** Names, email addresses, student ID numbers, and private messages confirmed exposed; attacker claims 275 million users across about 9,000 institutions (not verified by the company)

## Summary
In late April 2026 the ShinyHunters group broke into Canvas and stole data from schools worldwide. After the company said it had contained the issue, the group struck again and defaced login pages. The company later said it reached an agreement with the group.

## Timeline
| Date | Event |
|------|-------|
| ~25 Apr 2026 | ShinyHunters gains access, reportedly through a flaw in the Free-For-Teacher program |
| 30 Apr – 7 May 2026 | Exposure window described by Bitdefender |
| 2 May 2026 | Instructure says the issue is contained |
| 3 May 2026 | ShinyHunters claims responsibility and sets a deadline |
| 6 May 2026 | Instructure says the situation is resolved |
| 7 May 2026 | Canvas login pages at about 330 institutions show an extortion message; Free-For-Teacher is shut down and privileged credentials are rotated |
| 11 May 2026 | Instructure says it reached an agreement and received confirmation that the data was destroyed |

## What was taken
Confirmed: names, email addresses, student ID numbers, and some private messages. Instructure says course content, submissions, and credentials were not compromised, and there is no evidence of stolen passwords, financial data, or Social Security numbers.

The attacker's claims of 3.65 TB and about 275 million records have not been verified. Some reports put the payment at around US$10 million; this has not been confirmed.

## What is still unclear
Instructure has not publicly explained the technical method used to exploit Free-For-Teacher accounts. Treat all numbers from the attackers as claims.

## Lessons for defenders
1. Free or trial tiers are part of your attack surface; secure them like production.
2. "Contained" is not the same as "removed": a second wave shows the attackers kept a foothold.
3. Be transparent early; the company apologized later for its lack of transparency.
4. Paying a ransom does not guarantee deletion; plan for phishing against affected users.
5. Education data is sensitive: staff, students, and parents are targets for follow-up phishing.

## Sources
- The Hacker News, Instructure ransom agreement: https://thehackernews.com/2026/05/instructure-reaches-ransom-agreement.html
- Bitdefender technical advisory: https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-shinyhunters-breach-instructure-canvas-lms
- Halcyon, Education sector in the crosshairs: https://www.halcyon.ai/ransomware-alerts/education-sector-in-the-crosshairs-shinyhunters-extortion-campaign-against-instructure
