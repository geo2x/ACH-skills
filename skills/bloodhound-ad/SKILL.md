---
name: bloodhound-ad
description: >-
  Active Directory attack-path reference for authorized red-team / pentest work.
  Covers BloodHound CE edge types (ACL abuse, Kerberos, delegation, DCSync, GPO),
  how to abuse and remediate each, and the MITRE ATT&CK technique each maps to.
  Use when analyzing a BloodHound export, planning an AD privilege-escalation
  path, explaining an edge, or writing the AD section of an engagement report.
---

# BloodHound / Active Directory attack paths

Reference for **authorized** Active Directory assessment. Every technique below is
for engagements you are contracted or explicitly permitted to run. When explaining
an edge, always pair the abuse with its remediation. That is what a report needs.

## How to read a BloodHound graph

Nodes are AD objects (User, Computer, Group, Domain, GPO, OU, Container, Cert
templates in CE). Edges are relationships that let the source control or reach the
target. An *attack path* is a chain of edges from a principal you control to a
high-value target (HVT) such as Domain Admins, a DC computer object, or the domain
root. You walk **outbound** edges from owned principals toward HVTs.

High-value targets to anchor on: `Domain Admins`, `Enterprise Admins`,
`Administrators`, Domain Controllers (computer objects), `DNSAdmins`, `Cert
Publishers`, AdminSDHolder-protected principals, accounts with SPNs that are
privileged.

## Edge reference (abuse + remediation + ATT&CK)

The edge names below match BloodHound CE and the `EdgeType` set used by AutoHound.

### ACL-based control edges

- **GenericAll**: full control over the target object. On a user: force-change
  password or set an SPN (targeted kerberoast). On a group: add yourself as a
  member. On a computer: configure RBCD or read LAPS. On the domain: grant yourself
  DCSync. ATT&CK: T1098 (Account Manipulation).
- **GenericWrite**: write non-protected attributes. On a user: set an SPN for
  targeted kerberoasting or set `msDS-AllowedToActOnBehalfOfOtherIdentity`. On a
  computer: RBCD. On a GPO: push a malicious policy. ATT&CK: T1098.
- **WriteOwner**: set yourself as owner, then grant yourself full control
  (WriteDacl). Two-step to GenericAll. ATT&CK: T1098.
- **WriteDacl**: rewrite the object's DACL to grant yourself any right (e.g.
  DCSync on the domain, GenericAll on the object). ATT&CK: T1098 / T1222.
- **AddMember**: add a principal to a group. Primary way to land in Domain Admins
  via a nested group chain. ATT&CK: T1098, T1078 (Valid Accounts).
- **ForceChangePassword**: reset a user's password without knowing the old one.
  Hijack the account. Noisy (password change is logged). ATT&CK: T1098, T1110.
- **Owns**: object owner implicitly can modify the DACL. Same control as
  WriteOwner. ATT&CK: T1098.

### DCSync / replication

- **DCSync** (composite of **GetChanges** + **GetChangesAll**/`GetChangesInFilteredSet`)
  Replicate directory secrets, i.e. dump all domain password hashes including
  `krbtgt`. The endgame edge: once you have it, you have the domain (Golden Ticket).
  Tooling: `secretsdump.py -just-dc`, mimikatz `lsadump::dcsync`. ATT&CK: T1003.006
  (OS Credential Dumping: DCSync).

### Kerberos / delegation

- **AllowedToDelegate** (constrained delegation): impersonate users to the target
  SPNs via S4U2Proxy. If the target service is on a DC, path to DA. ATT&CK: T1558.003
  / T1134.
- **AllowedToAct / AddAllowedToAct** (resource-based constrained delegation, RBCD)
  Write `msDS-AllowedToActOnBehalfOfOtherIdentity` on a computer so a controlled
  account can impersonate any user to it (S4U2Self + S4U2Proxy). Classic:
  GenericWrite on a computer, then RBCD, then local admin on that host. Tooling: `rbcd.py`,
  Rubeus `s4u`. ATT&CK: T1558.
- **Kerberoastable** (user has an SPN): request a service ticket, crack offline for
  the plaintext. Target privileged SPN accounts. ATT&CK: T1558.003 (Kerberoasting).
- **ASREPRoastable** (DONT_REQ_PREAUTH): request AS-REP, crack offline. ATT&CK:
  T1558.004 (AS-REP Roasting).

### Execution / lateral movement edges

- **CanRDP**: RDP into the target host. ATT&CK: T1021.001.
- **CanPSRemote**: WinRM / PowerShell Remoting to the host. ATT&CK: T1021.006.
- **AdminTo**: local admin on the computer; dump creds, SYSTEM. ATT&CK: T1078,
  T1021.
- **ExecuteDCOM**: DCOM lateral execution. ATT&CK: T1021.003.
- **SQLAdmin**: sysadmin on MSSQL; xp_cmdshell to code exec. ATT&CK: T1190/T1210.

### GPO / OU

- **GPOApply / GpLink**: a GPO you control is linked to an OU/domain; push a
  scheduled task or script to every object under it. Mass compromise. ATT&CK:
  T1484.001 (Group Policy Modification).
- **Contains**: structural (OU contains objects); not directly abusable but shows
  blast radius of a GPO edge.

### Trust

- **TrustedBy**: domain/forest trust. Cross-domain/forest escalation (SID history,
  trust key). ATT&CK: T1482 (Domain Trust Discovery), T1134.005.

## ADCS (certificate) note

BloodHound CE adds certificate edges (ESC1 to ESC16 families). If you see
`ADCSESC*` / enrollment edges, the path is usually: enroll in a misconfigured
template, request a cert as a privileged user, then authenticate with it (PKINIT /
Rubeus `asktgt /certificate`). Tooling: Certipy, Certify. ATT&CK: T1649.

## Scoring a path (what makes one worse)

Rank paths by: (1) how privileged the end target is (DA/DC = max), (2) path length
(shorter = more reliable), (3) how noisy/detectable each edge is (AddMember and
password resets are logged; reading LAPS is quiet), (4) whether any step needs a
user to log in (session-dependent edges like `HasSession` are fragile).

## Remediation summary (for the report)

- Tier your admins; keep Tier-0 (DA, DCs, ADCS) accounts off workstations.
- Audit and remove dangerous ACLs (GenericAll/WriteDacl) on privileged objects and
  the domain head. Watch AdminSDHolder.
- Managed/Group Managed Service Accounts for SPNs; 25+ char passwords to kill
  kerberoasting. Remove `DONT_REQ_PREAUTH`.
- Disable unconstrained delegation; scope constrained/RBCD tightly.
- LAPS for local admin passwords. Restrict RDP/WinRM to jump hosts.
- Harden ADCS templates (no `ENROLLEE_SUPPLIES_SUBJECT` + client-auth EKU for low-
  priv enrollers; enable manager approval).

## Working with AutoHound

The user maintains **AutoHound** (`github.com/geo2x/AutoHound`): it ingests a
BloodHound JSON export or live Neo4j, walks paths to HVTs, scores them, maps each
step to ATT&CK, and emits a Markdown report + ATT&CK Navigator layer. The
`EdgeType` enum in `autohound/models.py` is the canonical edge list this skill
mirrors. When analyzing an export by hand, produce the same shape of output:
ranked paths, per-step technique IDs, remediation.
