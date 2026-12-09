# AD Attack Chain / AD攻撃チェーン

> 陽炎 (Kagero) Lab · kagero.local
> A complete Active Directory attack chain from initial access to full domain compromise.
> 初期アクセスから完全なドメイン乗っ取りまでのActive Directory攻撃チェーン。

## Overview / 概要

This project documents a full AD attack chain executed against a Windows Server 2022 domain controller in a home lab environment. The chain demonstrates four core AD attack techniques mapped to the OSCP+ exam (Active Directory domain, 40 pts / 26%).

本プロジェクトは、家庭用ラボ環境のWindows Server 2022ドメインコントローラーに対して実行した完全なAD攻撃チェーンを文書化したものである。OSCP+試験（Active Directoryドメイン、40点/26%）に対応する4つのコアAD攻撃手法をデモンストレーションする。

## Attack Chain / 攻撃チェーン
   guest-01 (偵察) ──Kerberoast──▶ svc-sql (上忍)
shogun (忍頭) ────DCSync──────▶ ALL domain hashes
shogun (忍頭) ────psexec──────▶ DC01 (full compromise)


| Phase | 日本語 | Technique | Tool | Result |
|-------|--------|-----------|------|--------|
| 1 | 偵察 (Recon) | SPN Enumeration | impacket-GetUserSPNs | Found Kerberoast target |
| 2 | 下忍→上忍 | Kerberoasting | hashcat -m 13100 | Cracked service account password |
| 3 | 上忍→忍頭 | DCSync | impacket-secretsdump | All domain NTLM hashes + KRBTGT |
| 4 | 忍頭→DC | Pass-the-Hash | impacket-psexec | Remote code execution on DC |

## Lab Topology / ラボ構成

| Host | IP | Role |
|------|----|------|
| DC01 | 192.168.1.104 | Windows Server 2022, Domain Controller |
| Kali | 192.168.1.XXX | Attack box (Kali Linux Rolling) |

**Domain:** kagero.local
**OU Structure:** 本丸 (HQ) / 上忍 (Elite) / 中忍 (Mid) / 下忍 (Trainees) / ゲスト (Guests)

## Files / ファイル

| File | Description |
|------|-------------|
| `PLAYBOOK.md` | Full methodology: when/why/how for each phase + blue team detection |
| `topology.md` | OU structure, users, groups, attack paths |
| `kerberoast/ticket.hash` | Captured TGS ticket (etype 23) |
| `dcsync/secretsdump.txt` | Full DCSync output (all domain hashes) |
| `pth/psexec.txt` | Remote execution proof |

## Prerequisites / 前提条件

- Kali Linux (rolling) with `python3-impacket` and `hashcat` installed
- Windows Server 2022 VM with AD-Domain-Services role installed
- Static IP, DNS pointing to self
- Network: 192.168.1.0/24

## OSCP+ Mapping / OSCP+対応

| Lab Phase | OSCP+ Domain | Points |
|-----------|-------------|--------|
| Recon (SPN enum) | AD Enumeration | 40 pts (26%) |
| Kerberoast + crack | AD Attack | 40 pts (26%) |
| DCSync | AD Attack (domain takeover) | 40 pts (26%) |
| psexec / PtH | Lateral Movement | 40 pts (26%) |

## Stealth Constraints / 隠密制約

All commands in a real engagement must answer:
1. Source IP — Does it look like a normal internal machine?
2. Username — Does it match the source machine's expected admin?
3. Timing — Is it during business hours?
4. Volume — 1 request or 500?
5. Logs — What Event IDs does this generate?

実際のエンゲージメントでは、すべてのコマンドが以下に答える必要がある：
1. ソースIP — 通常の内部マシンに見えるか？
2. ユーザー名 — ソースマシンの想定管理者と一致するか？
3. タイミング — 営業時間内か？
4. ボリューム — 1リクエストか500か？
5. ログ — どのEvent IDが生成されるか？

## Author / 著者

**iamrt47** · [github.com/iamrt47-hue](https://github.com/iamrt47-hue)

---

*忍道を極めよ (Master the way of the cyber ninja)*   
