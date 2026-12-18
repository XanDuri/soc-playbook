# SOC Playbook — Red + Blue

A hands-on **attack → detection → response** playbook for blue-team / Junior SOC practice.

For each attack technique I document three things:
- 🔴 **Red** — how the attack works and the tools used
- 🔵 **Blue** — how to detect it (log sources, Event IDs, SIEM/correlation rules) mapped to **MITRE ATT&CK**
- 🛡️ **Response** — containment, eradication and recommendations

Everything is reproduced and tested in my home SOC lab (Active Directory + Wazuh + Sysmon), so each entry reflects what the attack actually leaves in the logs — not just theory.

## Why this exists
Good defense starts with understanding the offense. I build each attack myself, watch the artifacts it generates, then write the detection and response. The goal: know *what to look for* in the logs, and *why*.

## How it's organized
Playbooks are grouped by **Cyber Kill Chain** phase / **MITRE ATT&CK** tactic:

| Phase (Kill Chain) | Example techniques |
|---|---|
| Reconnaissance | port/service scanning |
| Delivery / Initial Access | phishing, password spraying (T1110.003) |
| Execution | malicious PowerShell |
| Credential Access | Kerberoasting (T1558.003), LSASS dump (T1003.001) |
| Persistence | scheduled tasks (T1053.005) |
| Defense Evasion | disabling Defender (T1562.001), clearing logs (T1070.001) |
| Command & Control | DNS tunneling, web C2 |
| Exfiltration | DNS exfiltration |

## Structure
```
soc-playbook/
├── README.md
├── playbooks/        # one file per technique (see _TEMPLATE.md)
│   └── _TEMPLATE.md
├── cti/              # daily threat-intel notes
│   └── cti-log.md
└── references/       # cheat sheets, MITRE notes, useful links
```

## Index
*(fill in as you add playbooks)*
- [ ] Password spraying (T1110.003)
- [ ] Kerberoasting (T1558.003)
- [ ] LSASS dump (T1003.001)
- [ ] DNS tunneling / exfiltration
- [ ] Malicious PowerShell

## Related
- Home SOC lab: `home-soc-lab`
- Cheat sheets: `cybersec-cheat-sheets`
