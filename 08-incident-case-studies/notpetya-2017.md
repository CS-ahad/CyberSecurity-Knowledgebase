# NotPetya (2017)

**Target:** Ukraine first, then companies worldwide | **Type:** Destructive wiper disguised as ransomware | **Impact:** About US$10 billion in estimated global damage

## Summary
On 27 June 2017 a malicious update to a Ukrainian tax accounting program released destructive malware. It looked like ransomware, but data could not be recovered even if a payment was made. It spread far beyond Ukraine and hit some of the largest companies in the world.

## Timeline
| Date | Event |
|------|-------|
| Before June 2017 | Attackers compromise the maker of M.E.Doc, an accounting package used by about 90% of Ukrainian firms by some estimates |
| 27 Jun 2017 | A malicious update is delivered through the M.E.Doc update server; the attack spreads within minutes |
| Feb 2018 | The US and UK attribute the attack to the Russian military |
| Oct 2020 | The US Department of Justice charges six Russian GRU officers in connection with NotPetya and other operations |

## How the attack worked
The attackers used a backdoor in M.E.Doc as the entry point. Once inside a network, NotPetya spread using the EternalBlue and EternalRomance exploits plus stolen credentials. At Maersk the malware reportedly spread across the network in minutes.

## Impact
Victims included Maersk, Merck, FedEx/TNT, Mondelez, Saint-Gobain, Rosneft, and others. Maersk recovered by reinstalling about 4,000 servers, 45,000 PCs, and 2,500 applications over roughly ten days. Merck's damages were reported at around US$870 million, and Merck later won its insurance dispute over a "war exclusion" clause.

## Attribution
The US, UK, and allied governments attribute NotPetya to Sandworm, a unit of Russia's GRU. The White House called it a reckless and indiscriminate attack.

## Lessons for defenders
1. Third-party software updates are an entry point, so monitor them like any other.
2. Segment networks and limit credential reuse so one infected host cannot reach everything.
3. Patch known exploits such as EternalBlue; NotPetya used the same flaw as WannaCry.
4. Keep offline backups and rehearse a full rebuild.
5. Check insurance policies for war and state-attack exclusions.

## Sources
- Council on Foreign Relations, NotPetya: https://www.cfr.org/cyber-operations/notpetya
- Axios, White House confirms NotPetya was a Russian military operation: https://www.axios.com/2018/02/15/white-house-confirms-notpetya-1518728781
- Cooperative Cyber Defence Centre of Excellence, NotPetya (2017): https://cyberlaw.ccdcoe.org/wiki/NotPetya_(2017)
- BleepingComputer, Maersk recovery details: https://www.bleepingcomputer.com/tag/petya/
