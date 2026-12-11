# Hybrid Active Directory, Microsoft Entra ID & Linux Homelab

![Windows Server 2022](https://img.shields.io/badge/Windows_Server-2022-0078D6?style=flat&logo=windows&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-Hybrid_Identity-0089D6?style=flat&logo=microsoftazure&logoColor=white)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-24.04_LTS-E95420?style=flat&logo=ubuntu&logoColor=white)
![AZ-104](https://img.shields.io/badge/Focus-Microsoft_AZ--104-5C2D91?style=flat)
![Status](https://img.shields.io/badge/Status-In_Progress-yellow?style=flat)

## Overview
This project documents an end-to-end **Hybrid Enterprise IT Infrastructure Homelab** built on **VMware Workstation Pro** and **Microsoft Azure**. It simulates a real-world corporate environment covering on-premises Windows Server administration, Linux server integration, hybrid cloud identity synchronization, and IT Helpdesk troubleshooting workflows aligned with **Microsoft AZ-104** fundamentals.

---

## Architecture Diagram

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises Environment (VMware NAT Network - 192.168.x.0/24)"]
        direction TB
        DC01["DC01<br/>Windows Server 2022<br/>IP: 192.168.x.10<br/>Roles: AD DS, DNS, File Server<br/>Entra Connect Sync"]
        CLIENT01["CLIENT01<br/>Windows 10/11 Enterprise<br/>IP: 192.168.x.11 (DHCP/Static)<br/>Domain-Joined Workstation"]
        LNX01["LNX01<br/>Ubuntu Server 24.04 LTS<br/>IP: 192.168.x.20<br/>Services: OpenSSH, UFW, Samba"]

        CLIENT01 -- "DNS (53) / Kerberos / GPO / SMB (445)" --> DC01
        LNX01 -- "DNS Resolution (53)" --> DC01
        CLIENT01 -- "SSH (22) / SMB (445)" --> LNX01
    end

    subgraph Cloud["Microsoft Azure Cloud"]
        direction TB
        EntraID["Microsoft Entra ID Tenant<br/>(Hybrid Users & Groups)<br/>MFA / SSPR / Dynamic Groups"]
        RBAC["Azure Resource Group<br/>(RG-Lab-Operations)<br/>RBAC: Reader / VM Contributor"]

        EntraID --> RBAC
    end

    DC01 -- "HTTPS (443)<br/>Password Hash Sync (PHS)" --> EntraID
```

> **Homelab Design Note:** To optimize host RAM usage, **Microsoft Entra Connect Sync** is co-located on `DC01` in this lab. In production environments, Microsoft recommends deploying Entra Connect on a dedicated domain-joined member server (or using lightweight **Entra Cloud Sync** provisioning agents). `192.168.x.0/24` denotes the VMware Workstation NAT subnet.

---

## Lab Specifications

| Host / Service | OS / Platform | Resources | IP Address | Key Roles & Services |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2022 Eval | 2 vCPU, 4 GB RAM, 50 GB Disk | `192.168.x.10` | AD DS (`phtlab.local`), DNS Server, File Server, Entra Connect Sync |
| **CLIENT01** | Windows 10/11 Enterprise Eval | 2 vCPU, 4 GB RAM, 40 GB Disk | `192.168.x.11` | Domain-joined client, GPO verification, Remote SSH/SMB testing |
| **LNX01** | Ubuntu Server 24.04 LTS | 1–2 vCPU, 2 GB RAM, 20 GB Disk | `192.168.x.20` | Netplan static IP, OpenSSH (Key Auth), UFW Firewall, Samba |
| **Azure Cloud** | Microsoft Entra ID (Free / P2 Trial) | Cloud Tenant | N/A | Hybrid Identity Sync, Azure RBAC, Dynamic Groups, MFA, SSPR |

**Host Machine Prerequisites:**
- **CPU / RAM:** 4+ cores, **16 GB RAM recommended** (10 GB allocated across all 3 VMs when running concurrently).
- **Storage:** ~120 GB free SSD space (including VM snapshots and ISOs).
- **Hypervisor & Cloud:** VMware Workstation Pro and an Azure for Students / Free Trial subscription.

---

## Implementation Roadmap & Progress

### Phase 0: Environment Preparation
- [ ] Download Windows Server 2022, Windows 10/11 Enterprise, and Ubuntu Server 24.04 LTS ISOs.
- [ ] Provision `DC01`, `CLIENT01`, and `LNX01` on VMware Workstation Pro using a shared NAT network.
- [ ] Verify network connectivity across VMs and internet access (`ping 8.8.8.8`).
- [ ] Take baseline clean snapshots (`00-Clean-Install`).
- [ ] Set up Azure for Students subscription and Microsoft Entra ID tenant.

### Phase 1: On-Premises Active Directory, DNS & Domain Join
- [ ] Configure hostname (`DC01`) and static IPv4 settings.
- [ ] Install **AD DS** and **DNS Server** roles; promote `DC01` to Domain Controller (`phtlab.local`).
- [ ] Configure **DNS Forwarder** (`8.8.8.8` / `1.1.1.1`) for external name resolution.
- [ ] Build Organizational Unit (OU) structure (`IT`, `HR`, `Sales`, `Workstations`), Security Groups, and test user accounts with populated `Department` attributes.
- [ ] Point `CLIENT01` Preferred DNS to `DC01`, join `phtlab.local`, and verify domain login.
- 📄 *Detailed Guide:* [`docs/01-ad-dns-setup.md`](docs/01-ad-dns-setup.md)

### Phase 2: File Server Permissions, Group Policy (GPO) & Troubleshooting
- [ ] Create department shared folders (`HR`, `Sales`) and apply **Least Privilege** using combined **Share + NTFS Permissions** by Security Group.
- [ ] Deploy and verify 3 core GPOs (`gpupdate /force`, `gpresult /r`):
  - Automated department network drive mapping.
  - Password complexity and Account Lockout Policy (via **Default Domain Policy**).
  - Removable USB storage restriction / Control Panel restriction for standard users.
- [ ] Simulate and resolve common Helpdesk incidents (Account Lockout `Event ID 4740`, DNS misconfiguration, NTFS permission conflict).
- 📄 *Detailed Guide:* [`docs/02-gpo-fileserver.md`](docs/02-gpo-fileserver.md)

### Phase 3: Hybrid Identity Sync (AD to Microsoft Entra ID)
- [ ] Review and validate on-premises UPN suffixes prior to synchronization (handling non-routable `.local` UPNs vs. Entra ID `.onmicrosoft.com` / custom UPN suffix).
- [ ] Install and configure **Microsoft Entra Connect Sync** (or Entra Cloud Sync) using **Password Hash Synchronization (PHS)** with OU filtering.
- [ ] Verify synced users and groups in Entra ID (`On-premises sync enabled = Yes`).
- [ ] Test cloud sign-in at `myaccount.microsoft.com` with a synced domain user.
- 📄 *Detailed Guide:* [`docs/03-hybrid-sync.md`](docs/03-hybrid-sync.md)

### Phase 4: Azure Identity & Governance (AZ-104 Focus)
- [ ] Create test Resource Group (`RG-Lab-Operations`) and assign **Azure RBAC** roles (`Reader` for `Sales`, `Virtual Machine Contributor` for `IT`).
- [ ] Activate Entra ID P2 Trial and configure a **Dynamic User Group** (`user.department -eq "IT"`).
- [ ] Enable **Multi-Factor Authentication (MFA)** for admin accounts and configure **Self-Service Password Reset (SSPR)** for end users.
- 📄 *Detailed Guide:* [`docs/04-az104-rbac-mfa.md`](docs/04-az104-rbac-mfa.md)

### Phase 5: Ubuntu Server Integration (`LNX01`)
- [ ] Configure static IP and point DNS to `DC01` via **Netplan** (`/etc/netplan/*.yaml`); add DNS `A` record (`lnx01.phtlab.local`) on `DC01`.
- [ ] Configure **SSH Key-based authentication** and harden access with **UFW Firewall** (allow ports `22`, `445`).
- [ ] Practice Linux user/group administration, `chmod`/`chown` permissions, service management (`systemctl`), and resource monitoring (`df -h`, `free -m`, `top`).
- [ ] Deploy **Samba** file share (`/srv/samba/public-tools`) and verify cross-platform access from `CLIENT01`.
- [ ] Simulate and resolve Linux incidents (UFW blocking SMB, incorrect file permissions).
- 📄 *Detailed Guide:* [`docs/05-ubuntu-server-linux.md`](docs/05-ubuntu-server-linux.md)

---

## Troubleshooting Log Summary
Planned and completed incident simulations are documented in [`docs/troubleshooting.md`](docs/troubleshooting.md):

| # | Incident / Symptom | Environment | Root Cause | Verification Tools Used |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Domain user unable to log in (Account Locked) | Windows AD | Exceeded failed logon threshold | Event Viewer (`ID 4740`), ADUC |
| 2 | Unable to access domain / File Server by hostname | Windows Client | Misconfigured Preferred DNS | `ipconfig /all`, `nslookup`, `ping` |
| 3 | `Access Denied` on shared department folder | File Server | Conflicting NTFS/Share permissions | Effective Access, Security Tab |
| 4 | Windows client cannot connect to Linux Samba share | Ubuntu Server | Port `445` blocked by firewall | `ufw status`, `ss -tulnp`, `journalctl` |
| 5 | User unable to write files in Samba directory | Ubuntu Server | Insufficient Linux directory permissions | `ls -la`, `chmod`, `chown` |

---

## Repository Structure

```text
Hybrid-AD-Entra-ID-Homelab/
├── README.md                     # Project overview, architecture, specs, and progress tracker
├── docs/
│   ├── 01-ad-dns-setup.md        # Windows Server AD DS, DNS, OU, and Domain Join
│   ├── 02-gpo-fileserver.md      # NTFS/Share permissions and Group Policy Objects
│   ├── 03-hybrid-sync.md         # Microsoft Entra Connect Sync (PHS)
│   ├── 04-az104-rbac-mfa.md      # Azure RBAC, Dynamic Groups, MFA, and SSPR
│   ├── 05-ubuntu-server-linux.md # Ubuntu Server, Netplan, SSH Key, UFW, and Samba
│   └── troubleshooting.md        # Step-by-step incident diagnosis and resolution logs
└── images/                       # Screenshots and Draw.io architecture diagrams
```

---

## Key Skills Demonstrated
- **Windows Server & Active Directory:** AD DS, DNS, OU/Group design, NTFS & Share permissions, Group Policy (GPO).
- **Cloud & Hybrid Identity (AZ-104):** Microsoft Entra ID, Entra Connect (PHS), Azure RBAC, Dynamic Groups, MFA, SSPR.
- **Linux Administration:** Ubuntu Server CLI, Netplan networking, OpenSSH key authentication, UFW firewall, Samba, `systemctl`.
- **IT Support & Troubleshooting:** Structured root-cause isolation, Event Viewer & Linux log analysis, technical runbook documentation.