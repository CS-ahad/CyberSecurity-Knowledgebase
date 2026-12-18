# CyberSecurity-Knowledgebase

A practical cybersecurity knowledge base covering Red Team, Blue Team, Web & API Security, Network Security, Threat Hunting, Cloud Security, and GRC through hands-on labs, vulnerability research, technical analysis, and security documentation.

---

## Table of Contents

- [Domains](#domains)
- [Featured](#featured)
- [Where to Start](#where-to-start)
- [Repository Structure](#repository-structure)
- [Responsible Use](#responsible-use)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Domains

| Domain | What You Will Find |
|--------|--------------------|
| [Red Team](./01-red-team) | Reconnaissance, exploitation, privilege escalation, post-exploitation, and lab write-ups |
| [Blue Team](./02-blue-team) | SOC fundamentals, SIEM and detection engineering, incident response, and digital forensics |
| [Web & API Security](./03-web-and-api-security) | OWASP Top 10, API security testing, and secure coding practices |
| [Network Security](./04-network-security) | Network fundamentals, traffic analysis, firewalls, and IDS/IPS |
| [Threat Hunting](./05-threat-hunting) | Hunting methodology, MITRE ATT&CK mapping, hunting queries, and hands-on labs |
| [Cloud Security](./06-cloud-security) | IAM, storage and network security, containers, and cloud monitoring |
| [GRC](./07-grc) | Security frameworks (ISO 27001, NIST CSF), risk assessment, policies, and audit |

---

## Featured

### Hands-on Labs

- **[MDClinic CTF Lab](./05-threat-hunting/labs/mdclinic-ctf)**: a threat hunting challenge that simulates a breach of a healthcare organization. Investigate Wazuh SIEM logs, correlate Sysmon and Windows events, and use OSINT to recover hidden flags. *Level: Intermediate / Advanced*

### Incident Case Studies

Detailed breakdowns of real breaches: how the attacker got in, what went wrong, and what defenders can learn.

| Incident | Year | Key Lesson |
|----------|------|------------|
| [Equifax](./08-incident-case-studies/equifax-2017.md) | 2017 | An available patch was not applied in time |
| [Shamoon (Saudi Aramco)](./08-incident-case-studies/shamoon-2012.md) | 2012 | Backups and recovery plans decide how fast you return to work |
| [WannaCry](./08-incident-case-studies/wannacry-2017.md) | 2017 | Delayed updates let a self-spreading worm in |

---

## Where to Start

**New to cybersecurity?**
1. Network Security: fundamentals
2. Web & API Security: OWASP Top 10
3. Blue Team: SOC fundamentals
4. Incident case studies: read how real breaches happened

**Already have the basics?**
1. Threat Hunting: MDClinic CTF Lab
2. Blue Team: SIEM and detection engineering
3. Red Team: labs and write-ups
4. Cloud Security and GRC: choose by your career direction

---

## Repository Structure

```
CyberSecurity-Knowledgebase/
├── 01-red-team/
├── 02-blue-team/
├── 03-web-and-api-security/
├── 04-network-security/
├── 05-threat-hunting/
├── 06-cloud-security/
├── 07-grc/
├── 08-incident-case-studies/
├── 09-research/
├── templates/
└── resources/
```

---

## Responsible Use

All content is for **educational and defensive purposes only**.

- Run labs only in isolated environments that you own or control.
- Test real systems only with explicit written authorization.
- Do not use any technique here against systems you do not have permission to test.

The author is not responsible for misuse of this material.

---

## Contributing

Contributions are welcome: new labs, corrections, write-ups, and case studies.

1. Fork the repository
2. Create a branch for your change
3. Follow the matching template in [`/templates`](./templates)
4. Open a pull request with a short description

---

## License

This project is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](./LICENSE).

---

## Author

**Ahad Alotaibi**

