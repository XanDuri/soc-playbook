# <Attack name>  (MITRE <Txxxx[.xxx]>)
 
> **TL;DR:** one sentence — what it is and why it matters.
 
**Kill Chain phase:** <e.g. Credential Access>
**MITRE tactic / technique:** <Tactic> / <Txxxx>
**Platform:** <Windows / Linux / network>
 
---
 
## 🗺️ Diagrams
 
**Where it sits in the Kill Chain** *(highlight the relevant phase in green):*
```mermaid
flowchart LR
    R[Reconnaissance] --> W[Weaponization] --> DL[Delivery] --> EX[Exploitation] --> IN[Installation] --> C2[Command & Control] --> AO[Actions on Objectives]
 
    classDef base fill:#161b22,stroke:#30363d,color:#c9d1d9;
    classDef active fill:#2ea04333,stroke:#2ea043,color:#fff,stroke-width:2px;
    class R,W,DL,IN,C2,AO base;
    class EX active;
```
 
**Attack flow + detection** *(red = attacker, green = detection):*
```mermaid
flowchart TD
    A[Attacker] -->|action| T[Target]
    T -->|artifact / Event ID| L[(Log source)]
    L --> S[SIEM]
    S -->|detection rule| AL{{ALERT}}
 
    classDef atk fill:#da373733,stroke:#da3737,color:#fff;
    classDef det fill:#2ea04333,stroke:#2ea043,color:#fff;
    class A atk;
    class S,AL det;
```
 
## 🔴 How it works (red)
Step by step:
1. …
2. …
 
**Tools:** <e.g. Mimikatz, crackmapexec, Nmap>
 
## 🤔 Why it works
What weakness / misconfiguration it abuses.
 
## 🔵 Detection (blue)
- **Log sources:** <Windows Event Log / Sysmon / proxy / firewall / Wazuh>
- **Key artifacts / Event IDs:** <e.g. 4625, Sysmon Event ID 10>
- **Detection logic / rule idea:**
  ```
  <e.g. 5 failed logons (4625) from one source IP in 120s -> alert>
  ```
- **MITRE technique:** <Txxxx>
- **False-positive notes:** what legit activity looks similar + how to tune it out.
 
## 🛡️ Response
- **Contain:** …
- **Eradicate:** …
- **Recommend / harden:** …
 
## 🧪 Lab notes
How I reproduced it in my home lab (AD + Wazuh + Sysmon):
- Setup:
- Command(s) run:
- What showed up in the logs:
- Screenshot(s): `img/...`
 
## 📚 References
- MITRE: https://attack.mitre.org/techniques/Txxxx/
- …
 
