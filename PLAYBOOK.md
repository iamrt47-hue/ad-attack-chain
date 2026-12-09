# AD Attack Chain — Playbook
# 陽炎 (Kagero) Lab · kagero.local
# Author: iamrt47 · 2026-12-09

## Topology
- DC01 (192.168.1.104) — Windows Server 2022, Domain Controller
- Kali (192.168.1.XXX) — Attack box
- Domain: kagero.local
- DNS: DC01 (192.168.1.104)

## Attack Chain Overview
guest-01 (偵察) ──Kerberoast──▶ svc-sql (上忍)
shogun (忍頭) ────DCSync──────▶ ALL domain hashes
shogun (忍頭) ────psexec──────▶ DC01 (full compromise)

## Phase 1: Recon (偵察)

### When to use:
- First contact with a new domain
- You have low-priv credentials (guest/service account)
- Goal: enumerate attack surface before committing to a path

### Commands:
impacket-GetUserSPNs kagero.local/guest-01:'Guest!Pass1' -request
impacket-lookupsid kagero.local/guest-01:'Guest!Pass1'@192.168.1.104
impacket-smbclient kagero.local/guest-01:'Guest!Pass1'@192.168.1.104 -L

### Decision point:
- SPN found → Kerberoast (Phase 2)
- Domain Admin credentials known → DCSync (Phase 3)
- Local admin on target → psexec (Phase 4)

## Phase 2: Kerberoasting (下忍 → 上忍)

### When to use:
- You found an SPN on a service account
- You have ANY valid domain user (even guest)
- The service account has a crackable password

### Commands:
impacket-GetUserSPNs kagero.local/guest-01:'Guest!Pass1' -request 2>/dev/null | grep '^\$krb5tgs' > kerberoast/ticket.hash
echo 'SvcSql!Kagero1' > /tmp/guess.txt
hashcat -m 13100 kerberoast/ticket.hash /tmp/guess.txt
hashcat -m 13100 kerberoast/ticket.hash /usr/share/wordlists/rockyou.txt

### Key notes:
- -request flag actually requests the ticket from the KDC
- Without -request, it just lists SPNs
- Mode 13100 = Kerberos 5, etype 23, TGS-REP
- Service accounts are the target (not regular users)
- In OSCP+: the password will be in rockyou or a custom wordlist

### Detection (blue team):
- Event 4769 on DC: "Kerberos service ticket issued"
- Look for: ticket encryption = RC4 (0x17) = crackable
- Mitigation: use AES-only service account passwords, monitor for RC4 TGS requests

## Phase 3: DCSync (上忍 → 忍頭)

### When to use:
- You have Domain Admin (or Enterprise Admin) credentials
- You want ALL domain hashes in one shot
- This is the "game over" move

### Commands:
impacket-secretsdump kagero.local/shogun:'Kagero!Domain1'@192.168.1.104
impacket-secretsdump kagero.local/shogun:'Kagero!Domain1'@192.168.1.104 2>&1 | tee dcsync/secretsdump.txt

### What you get:
- All user NTLM hashes (Pass-the-Hash ready)
- KRBTGT hash (ticket forging — impersonate ANY user)
- Machine account hash (impersonate the DC itself)
- AES/DES Kerberos keys

### Key notes:
- Requires: Domain Admin, Enterprise Admin, Account Operator, or Key Admin
- Uses MS-DRSR protocol (Directory Replication)
- DC thinks you're another DC requesting a sync
- In OSCP+: you'll rarely have DA upfront. You'll escalate TO DA first, then DCSync.

### Detection (blue team):
- Event 4662: "DS-Replication-Get-Changes-All"
- Source: non-DC machine requesting replication
- Mitigation: restrict replication rights, alert on 4662 from non-DC sources

## Phase 4: Pass-the-Hash / psexec (Lateral Movement)

### When to use:
- You have NTLM hash (from DCSync, SAM dump, or LSASS)
- Target is a domain-joined machine
- You need remote code execution

### Commands:
impacket-psexec kagero.local/shogun:'Kagero!Domain1'@192.168.1.104 whoami
impacket-psexec kagero.local/shogun:'24cdc5cabc101f5518441c3c09677404'@192.168.1.104 whoami
impacket-wmiexec kagero.local/shogun:'Kagero!Domain1'@192.168.1.104 whoami

### Key notes:
- Requires: Local Admin (or Domain Admin) on target
- psexec: copies a service binary to ADMIN$, runs it, deletes it
- wmiexec: uses WMI, no file dropped (stealthier)
- In OSCP+: you'll chain this — crack a hash from DCSync, use it on another box

### Detection (blue team):
- Event 4624: Type 3 (network) logon with unusual source
- Event 4672: Special privileges assigned (SeRemoteShutdown, etc.)
- psexec: new service created (Event 7045)
- Mitigation: restrict admin shares, monitor 7045, use LAPS

## Tool Quick Reference

| Tool | Phase | Purpose | Port |
|------|-------|---------|------|
| impacket-GetUserSPNs | 1 (Recon) | Find Kerberoast targets | 88 (Kerberos) |
| impacket-lookupsid | 1 (Recon) | Enumerate users/SIDs | 445 (SMB) |
| impacket-smbclient | 1 (Recon) | List shares | 445 (SMB) |
| hashcat -m 13100 | 2 (Kerberoast) | Crack TGS ticket | N/A (local) |
| impacket-secretsdump | 3 (DCSync) | Dump all domain creds | 135, 445 |
| impacket-psexec | 4 (PtH) | Remote execution | 135, 445 |
| impacket-wmiexec | 4 (PtH) | Remote execution (stealthier) | 135, 445 |

## Stealth Constraints (忍 Rule)

Every command in a real engagement must answer:
1. Source IP — Does it look like a normal internal machine?
2. Username — Does it match the source machine's expected admin?
3. Timing — Is it during business hours?
4. Volume — Are you making 1 request or 500?
5. Logs — What Event IDs does this generate? Can you explain them if asked?

## OSCP+ Exam Mapping

| Lab Phase | OSCP+ Domain | Points |
|-----------|-------------|--------|
| Recon (SPN enum) | AD Enumeration | 40 pts (26%) |
| Kerberoast + crack | AD Attack | 40 pts (26%) |
| DCSync | AD Attack (domain takeover) | 40 pts (26%) |
| psexec / PtH | Lateral Movement | 40 pts (26%) |

## Next Steps (Hardening the Lab)

- [ ] Add a member server (SRV-01) for    

