# Threat Actors

Profiles of groups that appear in this repository. Attribution is based on public statements by governments and researchers, and is stated with its level of certainty. Group names differ between vendors, and the names below may overlap with other tracking labels.

---

## Sandworm
**Believed affiliation:** Russian military intelligence (GRU), per US, UK, and allied governments
**Seen in:** [NotPetya (2017)](../08-incident-case-studies/notpetya-2017.md), [Poland energy attack (2025)](../08-incident-case-studies/poland-energy-dynowiper-2025.md)
**Goal:** Disruption and destruction, often against energy and critical infrastructure

**How it operates**
- **Initial Access:** Supply chain compromise (the M.E.Doc update in NotPetya) and attacks on energy companies, including in Poland over a decade.
- **Lateral Movement and Credential Access:** Leaked exploits such as EternalBlue combined with credential theft.
- **Impact:** Wiper malware (ZOV, DynoWiper) and, in earlier operations, attacks on Ukraine's power grid in 2015 and 2016.

**Certainty:** The US charged six GRU officers in 2020. ESET attributes DynoWiper to Sandworm with medium confidence.

**Defender notes:** Tested rebuild plans, network segmentation, endpoint protection that blocks wipers, and strong controls on domain controllers.

---

## APT29 (Cozy Bear, The Dukes)
**Believed affiliation:** Russia's Foreign Intelligence Service (SVR); the US and UK attributed SolarWinds to it in April 2021; Russia denies involvement
**Seen in:** [SolarWinds (2020)](../08-incident-case-studies/solarwinds-2020.md)
**Goal:** Long-term espionage against governments and technology companies

**How it operates**
- **Initial Access:** Compromise of a software build process, so the attack arrives as a signed, trusted update.
- **Defense Evasion:** Malware that waits, checks for security and analysis tools, and blends in with normal traffic.
- **Selectivity:** Of about 18,000 organizations that received the update, only a much smaller number were actively exploited.
- **Tools reported:** SUNBURST, SUNSPOT, Raindrop, TEARDROP.

**Defender notes:** Monitor behavior after installation of trusted software, log outbound connections from management servers, and demand supplier build-pipeline security.

---

## Lazarus Group
**Believed affiliation:** North Korea, per the US, UK, Australia, Canada, and Japan in the case of WannaCry; North Korea denies it
**Seen in:** [WannaCry (2017)](../08-incident-case-studies/wannacry-2017.md)
**Goal:** Revenue under sanctions and, in some operations, disruption

**How it operates (in the case here)**
- **Lateral Movement:** A self-spreading worm using a Windows file-sharing flaw.
- **Impact:** Encryption with a ransom demand, though the campaign earned little relative to the damage.

**Certainty:** Governments attribute with confidence and the US filed charges in 2018. Evidence cited includes code similarities to earlier Lazarus work.

**Defender notes:** Patch critical flaws with public exploits fast, restrict file-sharing protocols, and keep offline backups.

---

## ShinyHunters
**Type:** Financially motivated extortion group
**Seen in:** [Canvas (2026)](../08-incident-case-studies/canvas-2026.md), [Telus Digital (2026)](../08-incident-case-studies/telus-digital-2026.md)
**Goal:** Steal data and pressure victims to pay

**How it operates (as publicly reported)**
- **Initial Access:** Voice phishing against employees (Aura, March 2026), abuse of a free tier on a platform (Canvas), and credentials taken from another company's breach (Telus Digital).
- **Credential Access:** Searching stolen data for passwords, API keys, and cloud credentials.
- **Impact:** Data theft with public deadlines, leak sites, and, in the Canvas case, defaced login pages. It often does not encrypt data.

**Certainty:** Many numbers come from the group's own claims and are not independently verified.

**Defender notes:** Train staff on voice phishing, rotate secrets after any supplier breach, secure free and trial tiers, and rehearse a communication plan for extortion.

---

## Cl0p (TA505)
**Type:** Russian-speaking ransomware and extortion group
**Seen in:** [MOVEit (2023)](../08-incident-case-studies/moveit-2023.md)
**Goal:** Mass data theft and extortion

**How it operates**
- **Initial Access:** Exploiting a zero-day flaw in a widely used file transfer product, hitting thousands of organizations in days.
- **Persistence and Collection:** A custom web shell named LEMURLOOT posing as a legitimate component, used to take stored files.
- **Impact:** Extortion over stolen data rather than encryption.

**Certainty:** CISA and other agencies attribute the campaign to Cl0p, which claimed it.

**Defender notes:** Inventory internet-facing file transfer tools, be ready to patch within hours, and check for compromise after patching.

---

## Sources
- US National Counterintelligence and Security Center, SolarWinds summary: https://www.dni.gov/files/NCSC/documents/SafeguardingOurFuture/SolarWinds Orion Software Supply Chain Attack.pdf
- MITRE ATT&CK, SolarWinds Compromise: https://attack.mitre.org/campaigns/C0024/
- ESET Research, DynoWiper and Sandworm: https://eset.com/blog/en/research/dynowiper-update-technical-analysis-attribution/
- Council on Foreign Relations, NotPetya: https://www.cfr.org/cyber-operations/notpetya
- Council on Foreign Relations, WannaCry: https://www.cfr.org/cyber-operations/wannacry
- Canadian Centre for Cyber Security, TA505 / Cl0p: https://cyber.gc.ca/en/guidance/profile-ta505-cl0p-ransomware
- Halcyon, ShinyHunters and Instructure: https://www.halcyon.ai/ransomware-alerts/education-sector-in-the-crosshairs-shinyhunters-extortion-campaign-against-instructure
