# Implementation plan

[Project overview](README.md) · [Troubleshooting log](docs/troubleshooting.md)

Use this checklist to track the build. Mark tasks complete after testing and record the results in the linked phase notes. Save redacted screenshots in `images/`.

## Lab specifications

| Host / Service | OS / Platform | Resources | IP Address | Key Roles & Services |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2022 Eval | 2 vCPU, 4 GB RAM, 50 GB Disk | `192.168.x.10` | AD DS (`phtlab.local`), DNS Server, File Server, Entra Connect Sync |
| **CLIENT01** | Windows 10/11 Enterprise Eval | 2 vCPU, 4 GB RAM, 40 GB Disk | `192.168.x.11` | Domain-joined client, GPO verification, Remote SSH/SMB testing |
| **LNX01** | Ubuntu Server 24.04 LTS | 1–2 vCPU, 2 GB RAM, 20 GB Disk | `192.168.x.20` | Netplan static IP, OpenSSH (Key Auth), UFW Firewall, Samba |
| **Azure Cloud** | Microsoft Entra ID (Free / P2 Trial) | Cloud Tenant | N/A | Hybrid Identity Sync, Azure RBAC, Dynamic Groups, MFA, SSPR |

### Host requirements

- **CPU and memory** — 4+ cores, **16 GB RAM recommended** (10 GB allocated across all 3 VMs when running concurrently).
- **Storage** — ~120 GB free SSD space (including VM snapshots and ISOs).
- **Platform** — VMware Workstation Pro and an Azure for Students / Free Trial subscription.

Replace `x` in `192.168.x.0/24` with the third octet of the VMware NAT subnet. The addresses above are targets for this lab.

## Build checklist

### Phase 0 — Environment Preparation

- [ ] Download Windows Server 2022, Windows 10/11 Enterprise, and Ubuntu Server 24.04 LTS ISOs.
- [ ] Provision `DC01`, `CLIENT01`, and `LNX01` on VMware Workstation Pro using a shared NAT network.
- [ ] Verify network connectivity across VMs and internet access (`ping 8.8.8.8`).
- [ ] Take baseline clean snapshots (`00-Clean-Install`).
- [ ] Set up an Azure for Students or Free Trial subscription and Microsoft Entra ID tenant.

**Verification** — All three VMs can reach each other and the internet. Record their addresses and snapshot names.

### Phase 1 — On-Premises Active Directory, DNS & Domain Join

- [ ] Configure hostname (`DC01`) and static IPv4 settings.
- [ ] Install **AD DS** and **DNS Server** roles and promote `DC01` to Domain Controller (`phtlab.local`).
- [ ] Configure **DNS Forwarder** (`8.8.8.8` / `1.1.1.1`) for external name resolution.
- [ ] Build Organizational Unit (OU) structure (`IT`, `HR`, `Sales`, `Workstations`), Security Groups, and test user accounts with populated `Department` attributes.
- [ ] Point `CLIENT01` Preferred DNS to `DC01`, join `phtlab.local`, and verify domain login.

**Verification** — From `CLIENT01`, resolve the domain and sign in with a domain account. Record the DNS lookup and signed-in identity.

[Phase notes](docs/01-ad-dns-setup.md)

### Phase 2 — File Server Permissions, Group Policy (GPO) & Troubleshooting

- [ ] Create department shared folders (`HR`, `Sales`) and apply **Least Privilege** using combined **Share + NTFS Permissions** by Security Group.
- [ ] Deploy and verify three core GPOs using `gpupdate /force` and `gpresult /r`.
  - Automated department network drive mapping.
  - Password complexity and Account Lockout Policy (via **Default Domain Policy**).
  - Removable USB storage restriction / Control Panel restriction for standard users.
- [ ] Simulate and resolve common Helpdesk incidents (Account Lockout `Event ID 4740`, DNS misconfiguration, NTFS permission conflict).

**Verification** — Compare HR and Sales access to the HR share. Save the applied policy report and document incidents 1–3 in the [troubleshooting log](docs/troubleshooting.md).

[Phase notes](docs/02-gpo-fileserver.md)

### Phase 3 — Hybrid Identity Sync (AD to Microsoft Entra ID)

- [ ] Review and validate on-premises UPN suffixes prior to synchronization (handling non-routable `.local` UPNs vs. Entra ID `.onmicrosoft.com` / custom UPN suffix).
- [ ] Install and configure **Microsoft Entra Connect Sync** (or Entra Cloud Sync) using **Password Hash Synchronization (PHS)** with OU filtering.
- [ ] Verify synced users and groups in Entra ID (`On-premises sync enabled = Yes`).
- [ ] Test cloud sign-in at `myaccount.microsoft.com` with a synced domain user.

**Verification** — Confirm that a selected account syncs and an excluded test account stays out of scope. Record the cloud sign-in result.

[Phase notes](docs/03-hybrid-sync.md)

### Phase 4 — Azure Identity & Governance (AZ-104 Focus)

- [ ] Create test Resource Group (`RG-Lab-Operations`) and assign **Azure RBAC** roles (`Reader` for `Sales`, `Virtual Machine Contributor` for `IT`).
- [ ] Activate the Entra ID P2 trial if available and configure a **Dynamic User Group** (`user.department -eq "IT"`).
- [ ] Enable **Multi-Factor Authentication (MFA)** for admin accounts and configure **Self-Service Password Reset (SSPR)** for end users.

**Verification** — Review effective role assignments at the resource group, check dynamic membership and record MFA and SSPR test results.

[Phase notes](docs/04-az104-rbac-mfa.md)

### Phase 5 — Ubuntu Server Integration (`LNX01`)

- [ ] Configure static IP and point DNS to `DC01` via **Netplan** (`/etc/netplan/*.yaml`) and add a DNS `A` record (`lnx01.phtlab.local`) on `DC01`.
- [ ] Configure **SSH Key-based authentication** and harden access with **UFW Firewall** (allow ports `22`, `445`).
- [ ] Practice Linux user/group administration, `chmod`/`chown` permissions, service management (`systemctl`), and resource monitoring (`df -h`, `free -m`, `top`).
- [ ] Deploy **Samba** file share (`/srv/samba/public-tools`) and verify cross-platform access from `CLIENT01`.
- [ ] Simulate and resolve Linux incidents (UFW blocking SMB, incorrect file permissions).

**Verification** — From `CLIENT01`, resolve `lnx01.phtlab.local`, sign in with an SSH key and test the Samba share. Document incidents 4–5 in the [troubleshooting log](docs/troubleshooting.md).

[Phase notes](docs/05-ubuntu-server-linux.md)
