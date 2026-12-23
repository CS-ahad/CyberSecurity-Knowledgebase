# Attack Tactics

A plain-language guide to how attackers operate, organized around the tactics of the MITRE ATT&CK® framework and linked to the incidents in this repository.

> This section is an educational summary. MITRE ATT&CK® is a trademark of The MITRE Corporation. For the full, authoritative framework visit https://attack.mitre.org. Technique IDs below can change between framework versions, so confirm them there.

## What is a tactic?
A tactic is the attacker's goal at a stage of an intrusion (the "why"). A technique is the method used to reach that goal (the "how"). An attack usually moves through several tactics, though not always in order.

## The 14 Enterprise tactics

| # | Tactic | Attacker's goal | Example from this repository |
|---|--------|-----------------|------------------------------|
| 1 | Reconnaissance | Gather information about the target | Scanning for vulnerable servers before mass exploitation (MOVEit) |
| 2 | Resource Development | Prepare infrastructure and tools | Servers in several countries used to hide origin (Equifax) |
| 3 | Initial Access | Get a first foothold | Stolen VPN password (Colonial Pipeline) |
| 4 | Execution | Run malicious code | Malware run on point-of-sale terminals (Target) |
| 5 | Persistence | Keep access over time | Web shells left on servers (Equifax, MOVEit) |
| 6 | Privilege Escalation | Gain higher permissions | Harvested credentials to reach domain controllers (NotPetya) |
| 7 | Defense Evasion | Avoid detection | Backdoor that checks for security tools first (SolarWinds) |
| 8 | Credential Access | Steal accounts and passwords | Passwords and keys found inside stolen data (Telus Digital) |
| 9 | Discovery | Learn the internal environment | Thousands of database queries to find sensitive data (Equifax) |
| 10 | Lateral Movement | Move between systems | Self-spreading worm using a Windows flaw (WannaCry) |
| 11 | Collection | Gather the data of interest | Files taken from a file transfer product (MOVEit) |
| 12 | Command and Control | Communicate with compromised systems | Backdoor contacting attacker servers (SolarWinds) |
| 13 | Exfiltration | Move data out | Large data volumes taken from cloud storage (Telus Digital) |
| 14 | Impact | Disrupt, destroy, or extort | Disk wiping (Shamoon, NotPetya) or encryption (WannaCry, Colonial) | [Attack Tactics](./10-attack-tactics) | Attacker tactics based on MITRE ATT&CK, incident mapping, and threat actor profiles |

## In this section
- [Incident mapping](./incident-mapping.md): how each case study fits the tactics.
- [Threat actors](./threat-actors.md): profiles of groups seen in this repository.
