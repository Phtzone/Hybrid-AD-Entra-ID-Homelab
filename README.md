# Hybrid Identity Homelab

[Implementation plan](PLAN.md) · [Troubleshooting scenarios](docs/troubleshooting.md)

This lab models a small company with IT, HR and Sales teams. It follows a test account from a Windows domain sign-in to department file access and cloud authentication. A separate Ubuntu server provides a shared tools directory for Windows clients.

**Status — Planning.** The phase notes describe the intended configuration. Deployment results and verification screenshots are pending.

## Proposed architecture

| <img src="images/vmware-workstation.svg" height="40" alt="VMware Workstation"> | <img src="images/windows-11.svg" height="40" alt="Windows"> | <img src="images/ubuntu-linux.svg" height="40" alt="Ubuntu"> | <img src="images/entra-id.svg" height="40" alt="Microsoft Entra ID"> | <img src="images/microsoft-azure.svg" height="40" alt="Microsoft Azure"> |
| :---: | :---: | :---: | :---: | :---: |
| **VMware Workstation** | **Windows** | **Ubuntu Server** | **Microsoft Entra ID** | **Azure** |
| Virtual machines and NAT | Active Directory and domain client | SSH and Samba | Hybrid identity | Resource access |

```mermaid
flowchart LR
    subgraph Lab["VMware Workstation Pro · NAT"]
        Client["CLIENT01<br/>Windows 10/11"]
        DC["DC01<br/>Windows Server 2022"]
        Linux["LNX01<br/>Ubuntu Server 24.04 LTS"]
        Client -->|"Domain sign-in, policy and file shares"| DC
        Client -->|"SSH and SMB"| Linux
        Linux -->|"DNS"| DC
    end
    subgraph Cloud["Microsoft cloud"]
        Entra["Microsoft Entra ID"]
        RG["RG-Lab-Operations<br/>Azure resource group"]
        Entra -->|"Group-based Azure RBAC"| RG
    end
    DC -->|"Entra Connect Sync<br/>Password hash synchronization"| Entra
```

The design places Entra Connect Sync on the domain controller to limit memory use. The [lab specifications](PLAN.md#lab-specifications) list VM sizes, addresses and host requirements.

## What the lab will test

| Scenario | Expected result | Phase notes |
| --- | --- | --- |
| Domain sign-in | A user signs in to `CLIENT01` with a `phtlab.local` account. | [AD DS and DNS](docs/01-ad-dns-setup.md) |
| Department access | An HR user receives the HR drive mapping. A Sales user cannot open the HR share. | [File services and Group Policy](docs/02-gpo-fileserver.md) |
| Hybrid identity | An in-scope user appears in Entra ID and can sign in to the cloud. | [Directory synchronization](docs/03-hybrid-sync.md) |
| Azure permissions | Sales has Reader and IT has Virtual Machine Contributor on `RG-Lab-Operations`. | [Azure RBAC, MFA and SSPR](docs/04-az104-rbac-mfa.md) |
| Cross-platform access | `CLIENT01` connects to `LNX01` over SSH and opens the Samba tools share. | [Ubuntu Server](docs/05-ubuntu-server-linux.md) |

The [troubleshooting log](docs/troubleshooting.md) outlines five incidents covering account lockout, DNS, Windows permissions, firewall rules and Linux directory permissions. Each runbook will record the symptom, diagnosis, fix and verification.

[Icon credits](images/README.md)
