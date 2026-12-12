# 🏢 Windows Active Directory Lab: Built From Scratch, Complete Guide

> A small company network, `kashiflab.local`, built from zero in VirtualBox on one 8 GB laptop: Domain Controller, DNS, DHCP, file shares, Group Policy, a Windows 11 client and a Kali Linux machine. Then I checked it like an attacker and hardened it like a defender. Every step has commands, a short explanation and screenshots.

[![Full project repository](https://img.shields.io/badge/Full%20project-Active--Directory--Lab-blue?style=for-the-badge&logo=github)](https://github.com/Kashif-Mashi/Active-Directory-Lab)
![Status](https://img.shields.io/badge/status-complete-brightgreen?style=for-the-badge)
![Phases](https://img.shields.io/badge/phases-10-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/focus-Blue%20Team-1f6feb?style=for-the-badge)

---

## ⚡ 30-Second Summary

| | |
| :--- | :--- |
| **What** | A working Active Directory domain with 3 departments, 6 users, shares and Group Policy |
| **Machines** | `DC01` Windows Server 2019, `CLIENT01` Windows 11 Pro, `KALI01` Kali Linux |
| **Tools** | VirtualBox, PowerShell, Group Policy, Nmap, smbclient, Windows Event Viewer |
| **Attack side** | Port scan, SMB checks and repeated wrong logins from Kali, on my own lab only |
| **Defense side** | Account lockout, password length, audit policy, Events 4625 / 4740 / 4720 / 4728 |
| **Proof** | Every phase has screenshots of the result |

### Best single result

Before hardening, the lockout threshold was `0`, so wrong passwords never locked an account. I changed it to 5 attempts. Then 6 wrong logins from Kali returned `NT_STATUS_ACCOUNT_LOCKED_OUT`, and Event 4740 on the DC showed `Caller Computer Name: KALI`. The attack was blocked and the log named the source.

---

## 🧠 Skills Shown

| Area | What I did |
| :--- | :--- |
| Active Directory | Domain, OUs, users, security groups, domain join |
| Networking | Isolated VirtualBox network, static IPs, DNS, DHCP scope |
| Access control | Share + NTFS permissions with Access-Based Enumeration |
| Group Policy | Block Control Panel, map drives by group, screen lock, block USB |
| Security testing | Host discovery, port scan, SMB enumeration, failed-logon generation |
| Monitoring | Reading Security events and tracing the source of a lockout |
| Hardening | Lockout policy, password policy, audit policy, GPO backup |

---

## 🧪 Lab Design

```mermaid
flowchart TD
    NET["Internal Network adlab - 192.168.10.0/24"]
    DC["DC01 - Windows Server 2019 - 192.168.10.10"]
    CL["CLIENT01 - Windows 11 Pro - DHCP"]
    KL["KALI01 - Kali Linux - 192.168.10.30"]
    DC --- NET
    CL --- NET
    KL --- NET
```

| Item | Value |
| :--- | :--- |
| Domain | `kashiflab.local` (`KASHIFLAB`) |
| Static range | `192.168.10.1` to `.99` |
| DHCP range | `192.168.10.100` to `.200` |
| DNS | `192.168.10.10` (the DC) |
| Host | Windows 11 Pro laptop, 8 GB RAM, VirtualBox 7.2.22 |

---

## 📖 The Complete Guide, Step by Step

Follow the phases in order. Each phase builds on the one before.

| Phase | What you build | What it proves | Guide |
| :-: | :--- | :--- | :-: |
| 0 | Plan and safety rules | Resources checked, goals set | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/blob/main/notes/phase-00-overview-and-planning/README.md) |
| 1 | VirtualBox network | Private `adlab` network exists | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 2 | Domain Controller VM | `DC01` has a static IP | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 3 | Install AD DS | The domain `kashiflab.local` exists | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 4 | DNS and DHCP | Names resolve, clients get addresses | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 5 | OUs, users, groups | Users sit in the right OU and group | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 6 | File shares and permissions | One department opens its share, others are denied | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/tree/main/notes) |
| 7 | Group Policy | 3 GPOs created, linked, backed up | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/blob/main/notes/phase-07-group-policy/README.md) |
| 8 | Windows 11 client | Domain join and policies tested with 3 users | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/blob/main/notes/phase-08-windows11-client-join/README.md) |
| 9 | Kali verify and scan | Open ports and shares seen from outside, failed logons logged | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/blob/main/notes/phase-09-kali-verify-scan/README.md) |
| 10 | Audit and hardening | Lockout works, log names the attacker | [Open](https://github.com/Kashif-Mashi/Active-Directory-Lab/blob/main/notes/phase-10-blue-team-audit-harden/README.md) |

Also in the project: 🛠️ troubleshooting notes and 📘 `THEORY.md` (AD and networking in simple English). See the [full repository](https://github.com/Kashif-Mashi/Active-Directory-Lab).

---

## 🛡️ Blue Team Findings and Fixes

| Finding | Fix | Proof |
| :--- | :--- | :--- |
| Lockout threshold `0` | `5` attempts, 15 minute lockout | `ACCOUNT_LOCKED_OUT` on the 6th try from Kali |
| Most audit categories logged Success only | Success and Failure | `auditpol /get` |
| Minimum password length `7` | `12` | `Get-ADDefaultDomainPasswordPolicy` |
| Lockout source unknown | Event 4740 read | `Caller Computer Name: KALI` |
| Policy changed with no copy | `Default Domain Policy` backed up first | `Backup-GPO` |

---

## 🔧 Real Problems Documented

* Windows Server setup froze until the VM got more RAM
* `VERR_NO_PAGE_MEMORY` when starting VMs on 8 GB
* Pasting several commands at once mixed up the output, so commands are run one at a time

---

## 🚧 Not Covered Yet

Backups and restore tests, a second Domain Controller, LDAPS certificates, a SIEM and Microsoft Entra ID.

---

## 🔗 Related Guides in This Handbook

* 💿 [Windows 11 Installation and Configuration Guide](../Security-Operations/Windows%2011%20Installation%20%26%20Configuration%20Guide)
* 🐉 [Kali Linux Guide](../Security-Operations/Kali%20Linux%20Guide)

---

## ⚖️ Safety

The lab runs on an isolated internal network with throwaway passwords. All scanning was done only against my own lab machines. Never scan a network you do not own.

---

**Author:** Kashif Mashi · [GitHub](https://github.com/Kashif-Mashi) · Released under the MIT License