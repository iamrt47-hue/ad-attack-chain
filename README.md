# ad-attack-chain
Full AD attack chain: workstation to domain admin. Kerberoast, PtH, DCSync, BloodHound.
# ad-attack-chain

**Active Directory Attack Chain: Workstation to Domain Admin**

Full AD exploitation lab: Kerberoasting, AS-REP Roasting, Pass-the-Hash, Pass-the-Ticket, DCSync, BloodHound path analysis. Built to close the #1 gap for OSCP+ (40 points, 26% of exam domains).

> アクティブディレクトリ攻撃チェーン
> *Active Directory attack chain*

## About the Author

6+ years federal infrastructure (US Dept. of Veterans Affairs). Pursuing OSCP+. Active Directory is the highest-weight domain on the OSCP+ exam (40/100 points). This project exists to ensure mastery before the exam.

## Scope / 範囲

| Attack | Technique | MITRE | Tool |
|--------|-----------|-------|------|
| Kerberoasting | Request TGS for SPN accounts → offline crack | T1558.003 | Rubeus / GetUserSPNs.py |
| AS-REP Roasting | Unconstrained delegation accounts → offline crack | T1558.004 | GetUserSPNs.py |
| Pass-the-Hash | NTLM hash → DCSync / lateral movement | T1550.002 | Mimikatz / Rubeus |
| Pass-the-Ticket | Golden/Silver ticket forgery | T1558.001 | Mimikatz |
| DCSync | Replicate all domain creds via DRSUAPI | T1003.006 | Mimikatz / secretsdump.py |
| BloodHound | Attack path analysis (shortest path to DA) | N/A | BloodHound + SharpHound |

## Attack Chain / 攻撃チェーン

   Workstation (user: john)
│
├── Mimikatz → LSASS → NTLM hash
│
├── Kerberoast (Rubeus) → crack TGS (hashcat -m 13100)
│ └── Service account: SQLSvc (password: Summer2024!)
│
├── AS-REP Roast → crack (hashcat -m 18200)
│ └── Account: backup-admin
│
├── PtH → DCSync (secretsdump.py)
│ └── All domain NTLM hashes
│
├── Crack KRBTGT → Golden Ticket
│
└── Domain Admin / Domain Controller


## Lab Setup / ラブ構成

- Samba DC (Rocky Linux) or Windows Server 2022
- 2 workstations (Windows 11 VMs)
- BloodHound CE + SharpHound
- Impacket suite + Rubeus

## Exam Mapping / 試験対応

| Cert | Objective | Weight |
|------|-----------|--------|
| **OSCP+** | **Active Directory (dedicated domain)** | **40/100 points (26%)** |
| Pentest+ V3 | Domain 5, Obj 5.2 (Lateral Movement) | 14% of exam |

## Status / 状況

🚧 In progress — Session 1: Samba DC setup + initial enumeration

---

*Built by iamrt47. Critical OSCP+ preparation project.*   

