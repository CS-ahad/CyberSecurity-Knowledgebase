# Incident Mapping

How the incidents in [08-incident-case-studies](../08-incident-case-studies) map to ATT&CK. Entries follow what public reporting establishes; where the method is not public, the table says so. Verify technique IDs at https://attack.mitre.org.

## Initial access by incident

| Incident | Initial access | Technique (ID) |
|----------|----------------|----------------|
| Shamoon (2012) | Not publicly established | n/a |
| WannaCry (2017) | Self-spreading worm using a Windows file-sharing flaw | Exploitation of Remote Services (T1210) |
| NotPetya (2017) | Malicious update of accounting software, then spread with exploits and stolen credentials | Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Exploitation of Remote Services (T1210) |
| Equifax (2017) | Unpatched web application flaw | Exploit Public-Facing Application (T1190) |
| Target (2013) | Stolen credentials of an HVAC vendor | Valid Accounts (T1078) |
| SolarWinds (2020) | Tainted software update | Compromise Software Supply Chain (T1195.002) |
| Colonial Pipeline (2021) | Compromised VPN password with no multi-factor authentication | Valid Accounts (T1078) |
| MOVEit (2023) | Zero-day SQL injection in a file transfer product | Exploit Public-Facing Application (T1190) |
| DarkSword (2026) | Visiting a malicious or compromised website | Drive-by Compromise (T1189) |
| Telus Digital (2026) | Cloud credentials taken from an earlier third-party breach (as reported) | Valid Accounts (T1078) |
| Canvas (2026) | Reported flaw in the Free-For-Teacher program; method not disclosed | Not publicly established |
| Poland energy (2025) | Not fully public; wiper spread inside the Active Directory domain | n/a |

## Impact by incident

| Incident | Impact | Technique (ID) |
|----------|--------|----------------|
| Shamoon | Disks wiped | Disk Wipe (T1561) |
| NotPetya | Data destroyed, disguised as ransomware | Data Destruction (T1485) |
| Poland energy | Wiper blocked before disruption | Data Destruction (T1485) |
| WannaCry | Files encrypted for ransom | Data Encrypted for Impact (T1486) |
| Colonial Pipeline | Files encrypted; operations shut down by the company | Data Encrypted for Impact (T1486) |
| Equifax, Target, MOVEit, Telus, Canvas | Data theft and, in several cases, extortion | Exfiltration tactic (see tactic page) |

## What the pattern shows
1. Four of twelve incidents began with valid or stolen credentials or a trusted third party. Identity and supplier access are major entry points.
2. Three began with an exploited public-facing flaw, so patch speed and attack-surface inventory matter.
3. Destructive impact (wipers) and encryption have different defenses: wipers need tested rebuild plans, ransomware needs offline backups and containment.
4. Modern extortion groups often skip encryption and just steal data (MOVEit, Telus, Canvas).
