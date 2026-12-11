# Phase 5: Ubuntu Server Integration (`LNX01`)

> **Status:** Planned

## Objectives
- Configure static IP and point DNS to `DC01` via **Netplan** (`/etc/netplan/*.yaml`); register DNS `A` record (`lnx01.phtlab.local`) on `DC01`.
- Configure **SSH Key-based authentication** and harden access with **UFW Firewall** (allow ports `22`, `445`).
- Practice Linux user/group administration, `chmod`/`chown` permissions, service management (`systemctl`), and resource monitoring (`df -h`, `free -m`, `top`).
- Deploy **Samba** file share (`/srv/samba/public-tools`) and verify cross-platform access from `CLIENT01`.
- Simulate and resolve Linux incidents (UFW blocking SMB, incorrect directory permissions).

## Implementation Steps
*(Documentation and verification screenshots to be added upon completing Phase 5.)*
