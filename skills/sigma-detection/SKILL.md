---
name: sigma-detection
description: >-
  Detection engineering with Sigma rules for the blue-team / purple-team side of
  an engagement. Author portable Sigma detections, map them to MITRE ATT&CK and
  log sources, and turn an observed red-team action into a hunt or alert. Use when
  writing detections, filling the "detection & remediation" section of a report,
  or running a purple-team exercise.
---

# Sigma detection engineering

Sigma is a vendor-neutral YAML detection format; convert to SIEM queries with
`sigma` / `pySigma` backends (Splunk, Elastic, Sentinel, etc.). Use this for the
defensive half of purple-team work and the detection section every good offensive
report should carry.

## Rule anatomy

```yaml
title: Potential Kerberoasting via Service Ticket Request
id: 4e3b8f2a-...          # stable UUID, generate once
status: experimental       # experimental | test | stable
description: Detects TGS-REQ for user SPNs with RC4 encryption, typical of roasting
references:
  - https://attack.mitre.org/techniques/T1558/003/
author: geo2x
date: 2026/12/03
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4769
    TicketEncryptionType: '0x17'   # RC4-HMAC, weak, roasting signal
    ServiceName|endswith: '$'       # filter machine accounts in the condition
  filter_machine:
    ServiceName|endswith: '$'
  condition: selection and not filter_machine
falsepositives:
  - Legacy apps still negotiating RC4
level: high
tags:
  - attack.credential_access
  - attack.t1558.003
```

Key fields: `logsource` (product/service/category, what feeds it), `detection`
(named selections + a `condition` combining them), `level`
(informational to critical), `tags` (ATT&CK technique as `attack.tXXXX`).

## Field modifiers

`|contains`, `|startswith`, `|endswith`, `|re` (regex), `|all` (every list item
must match), `|base64`/`|base64offset` (encoded command lines), `|cidr` (IP
ranges), `|windash` (normalize `-`/`/` flags). Lists under a key are OR; keys in a
selection are AND; selections combine in `condition` (`1 of selection*`,
`all of them`, `not filter`).

## Detections for the common AD attacks (pair with offensive-tooling-ref)

- **Kerberoast**: 4769, RC4 (`0x17`), non-machine SPN, high request volume from
  one account. T1558.003.
- **AS-REP roast**: 4768 with preauth not required / 4625 patterns. T1558.004.
- **DCSync**: 4662 with replication GUIDs
  `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2` (DS-Replication-Get-Changes) /
  `1131f6ad-...` (…-All) where the requester is **not** a domain controller.
  T1003.006.
- **psexec/service exec**: 7045 (new service) with random service name, 4697,
  4624 type 3 then SYSTEM. T1569.002.
- **Pass-the-Hash**: 4624 logon type 9, `NtlmSsp`, `seclogo`. T1550.002.
- **LLMNR/NBT-NS poisoning (Responder)**: host answering name queries for
  nonexistent hosts; monitor UDP 5355/137 responses. T1557.001.
- **DPAPI / LSASS access**: 4656/4663 handle to lsass.exe by non-AV process; or
  Sysmon EID 10 targeting lsass. T1003.001.
- **ADCS abuse**: 4886/4887 (cert request/issue) for client-auth templates by
  unexpected principals; 4768 with cert-based PKINIT. T1649.

## Log sources that matter

Windows Security (4624/4625/4662/4688/4697/4768/4769/5145), **Sysmon** (process
create EID 1, network EID 3, lsass access EID 10, named pipes 17/18, far richer
than default audit), PowerShell Script Block (4104), DC replication, and for ADCS
the CA audit logs. If Sysmon is not deployed, say so in the report. It is the
single biggest detection-coverage gap on most networks.

## Workflow

1. Take the red-team procedure (from `offensive-tooling-ref`) and its ATT&CK ID
   (from `mitre-attack`).
2. Identify the log source that would witness it.
3. Write the Sigma `selection` on the distinguishing fields; add a `filter` for the
   benign baseline; set `level` and `falsepositives` honestly.
4. Convert and test: `sigma convert -t splunk rule.yml` (or the client's backend),
   then validate against real telemetry. An untested rule is a guess.
5. In a purple-team loop, run the attack, confirm the rule fires, tune, repeat.
