---
name: mitre-attack
description: >-
  MITRE ATT&CK mapping and lookup for red-team planning, detection engineering,
  and report writing. Resolve a technique to its ATT&CK ID and tactic, map an
  observed action or AD edge to the right technique, and build an ATT&CK Navigator
  layer. Use when tagging findings with technique IDs, planning coverage, or
  translating between tool activity and ATT&CK.
---

# MITRE ATT&CK mapping

Use ATT&CK to give every finding a shared label a blue team can act on. The
authoritative source is attack.mitre.org; verify an ID there if unsure rather than
guessing (IDs drift as sub-techniques are added).

## Tactics (the "why", in kill-chain order)

Reconnaissance (TA0043), Resource Development (TA0042), Initial Access (TA0001),
Execution (TA0002), Persistence (TA0003), Privilege Escalation (TA0004), Defense
Evasion (TA0005), Credential Access (TA0006), Discovery (TA0007), Lateral Movement
(TA0008), Collection (TA0009), Command and Control (TA0011), Exfiltration (TA0010),
Impact (TA0040).

## High-frequency AD / internal technique map

| Action / edge | Technique | ID |
|---|---|---|
| Kerberoasting (SPN TGS crack) | Steal or Forge Kerberos Tickets: Kerberoasting | T1558.003 |
| AS-REP roasting | …: AS-REP Roasting | T1558.004 |
| Golden/Silver ticket | …: Golden/Silver Ticket | T1558.001 / .002 |
| DCSync (replicate secrets) | OS Credential Dumping: DCSync | T1003.006 |
| LSASS dump | OS Credential Dumping: LSASS Memory | T1003.001 |
| SAM/registry dump | OS Credential Dumping: Security Account Manager | T1003.002 |
| NTDS.dit extraction | OS Credential Dumping: NTDS | T1003.003 |
| ACL abuse (GenericAll/WriteDacl/AddMember) | Account Manipulation | T1098 |
| ADCS cert theft/forge | Steal or Forge Authentication Certificates | T1649 |
| Pass-the-Hash | Use Alternate Auth Material: PtH | T1550.002 |
| Pass-the-Ticket | …: PtT | T1550.003 |
| Password spraying | Brute Force: Password Spraying | T1110.003 |
| Valid account reuse | Valid Accounts | T1078 |
| RDP lateral | Remote Services: RDP | T1021.001 |
| SMB/admin shares | Remote Services: SMB/Windows Admin Shares | T1021.002 |
| WinRM / PS Remoting | Remote Services: WinRM | T1021.006 |
| DCOM | Remote Services: DCOM | T1021.003 |
| Service exec (psexec) | System Services: Service Execution | T1569.002 |
| WMI exec | Windows Management Instrumentation | T1047 |
| Constrained/RBCD delegation | Access Token Manipulation | T1134 (+ T1558) |
| GPO abuse | Domain Policy Modification: GPO | T1484.001 |
| Domain trust abuse | Domain Trust Discovery / Rogue DC | T1482 / T1207 |
| LLMNR/NBT-NS poisoning | Adversary-in-the-Middle: LLMNR/NBT-NS | T1557.001 |
| Unsecured creds in files/GPP | Unsecured Credentials | T1552 (.006 GPP) |
| SharpHound/AD enumeration | Domain Account/Group Discovery | T1087.002 / T1069.002 |

## Mapping method

1. Describe the *action* in plain terms (what was done, to what).
2. Pick the **tactic** (the attacker goal at that step).
3. Pick the most specific **(sub)technique** under that tactic. Prefer the
   sub-technique ID (e.g. T1003.006, not bare T1003) when it fits.
4. Record procedure (the exact tool/command) separately. ATT&CK is the taxonomy,
   your command is the procedure example.

## ATT&CK Navigator layer (JSON shape)

A layer file renders your coverage on the matrix at mitre-attack.github.io/attack-navigator.
Minimum shape:

```json
{
  "name": "Engagement: paths to DA",
  "versions": {"layer": "4.5", "navigator": "4.9.1", "attack": "15"},
  "domain": "enterprise-attack",
  "techniques": [
    {"techniqueID": "T1558.003", "score": 90, "color": "#c0392b",
     "comment": "Kerberoasted svc_sql, cracked it, reached DA"}
  ],
  "gradient": {"colors": ["#ffffff","#ff6666"], "minValue": 0, "maxValue": 100}
}
```

AutoHound already emits this (see `autohound/reporting/attack_navigator.py`):
each path step carries `attack_technique_id`, aggregated into one layer scored by
path severity. When hand-building a layer, mirror that: one entry per technique,
`score` = worst path severity that used it, `comment` = which paths.

## Report usage

Tag every finding with its ID and tactic so coverage and gaps are visible. Pair
with `bloodhound-ad` (edge to technique) and `pentest-report` (write-up). For
detections, `sigma-detection` turns a technique into a hunt/alert rule.
