# <Attack name>  (MITRE <Txxxx[.xxx]>)

> **TL;DR:** one sentence — what it is and why it matters.

**Kill Chain phase:** <e.g. Credential Access>
**MITRE tactic / technique:** <Tactic> / <Txxxx>
**Platform:** <Windows / Linux / network>

---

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
