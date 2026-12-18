# Password Spraying  (MITRE T1110.003)
 
> **TL;DR:** trying **one** common password against **many** accounts to stay under lockout limits and quietly find a weak credential.
 
**Kill Chain phase:** Exploitation *(gaining access)*
**MITRE tactic / technique:** Credential Access / T1110.003
**Platform:** Windows / Active Directory
 
---
 
## 🗺️ Diagrams
 
**Where it sits in the Kill Chain:**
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
    A[Attacker: Kali] -->|1 password, many users| B[DC01 — Domain Controller]
    B -->|fails: Event 4625 x N| L[(Windows Event Log)]
    L --> W[Wazuh SIEM]
    W -->|5x 4625 from 1 IP in 120s| AL{{ALERT: Password Spraying}}
    B -. possible hit: Event 4624 .-> S[Compromised account]
 
    classDef atk fill:#da373733,stroke:#da3737,color:#fff;
    classDef det fill:#2ea04333,stroke:#2ea043,color:#fff;
    class A,S atk;
    class W,AL det;
```
 
## 🔴 How it works (red)
1. Gather a list of valid usernames (OSINT, enumeration, email naming convention).
2. Pick one or a few common passwords (e.g. `Winter2026!`, `Company123`).
3. Try that **single** password across **all** accounts, slowly — then wait and rotate to the next password.
 
**Tools:** `netexec` (nxc) — *what I used in this lab*; alternatives: `crackmapexec`, `kerbrute`, `hydra`.
 
## 🤔 Why it works
Classic brute force hammers **one account with many passwords** → lockout triggers fast. Spraying flips it: **one password across many accounts** stays under the per-account lockout threshold, so it's quiet and slips past basic monitoring.
 
## 🔵 Detection (blue)
- **Log sources:** Windows Security Event Log → forwarded to Wazuh (+ Sysmon).
- **Key artifacts / Event IDs:** **4625** (failed logon), **LogonType 3** (network). The tell: **many different target accounts** failing from **one source IP** in a short window. A later **4624** (success) from the same IP = possible hit.
- **Detection logic / rule (my lab):**
  ```
  5 failed logons (Event 4625) from one source IP within 120 s  ->  alert
  ```
  *(Wazuh rule ID: `100105`.)*
- **MITRE:** T1110.003
- **False-positive notes:** a service/app with stale credentials, or a user's mapped drive after a password change, can burst 4625 from one host. Tune by excluding known service accounts/hosts and by requiring **multiple distinct target accounts** (spraying hits many users; a broken service hits one).
 
## 🛡️ Response
- **Confirm:** is there a 4624 success from that source IP? Which account?
- **Contain:** block the source IP; if an account was hit → reset its password + force re-auth; review its access.
- **Eradicate:** hunt for follow-on activity (new logons, lateral movement) from that account/IP.
- **Recommend / harden:** enforce **MFA**, strong password policy, account lockout + smart lockout, disable legacy auth, alert on spray patterns.
 
## 🧪 Lab notes
Reproduced in my home SOC lab (AD: `DC01` domain controller + `WS01` workstation, domain `corp.lab`, lab-net `192.168.56.0/24`; Wazuh + Sysmon; Kali attacker):
- **Setup:** created a handful of domain accounts on DC01 (`administrator`, `jan.kowalski`, `svc_sql`, `admin.test`, `anna.nowak`, `piotr.zielinski`), one of them with a weak shared password (`Password123`). Built a `users.txt` list mixing real and non-existent names, so the logs show both "bad password" and "unknown user" failures.
- **Command run:** `nxc smb 192.168.56.10 -u /tmp/users.txt -p 'Password123' --continue-on-success`
- **What showed up:** flood of 4625 from Kali's IP across multiple accounts; one `[+]` hit on `jan.kowalski` (followed by a 4624). My correlation rule `100105` fired after 5 distinct-account failures in 120 s.
- **Screenshot(s):** `img/password-spraying-alert.png`
 
## 📚 References
- MITRE T1110.003: https://attack.mitre.org/techniques/T1110/003/
 
