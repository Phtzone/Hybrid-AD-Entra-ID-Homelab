# Phase 3: Hybrid Identity Sync (AD to Microsoft Entra ID)

> **Status:** Planned

## Objectives
- Review and validate on-premises UPN suffixes prior to synchronization (handling non-routable `.local` UPNs vs. Entra ID `.onmicrosoft.com` or custom UPN suffix).
- Install and configure **Microsoft Entra Connect Sync** (or Entra Cloud Sync) using **Password Hash Synchronization (PHS)** with OU filtering.
- Verify synced users and groups in Microsoft Entra ID (`On-premises sync enabled = Yes`).
- Test cloud sign-in at `myaccount.microsoft.com` with a synced domain account.

## Implementation Steps
*(Documentation and verification screenshots to be added upon completing Phase 3.)*
