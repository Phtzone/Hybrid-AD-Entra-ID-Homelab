# Troubleshooting Log

> **Status:** Planned — detailed step-by-step runbooks and screenshots will be added as each incident is simulated and resolved.

## Planned Incident Scenarios

| # | Incident / Symptom | Environment | Root Cause | Verification Tools Used |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Domain user unable to log in (Account Locked) | Windows AD | Exceeded failed logon threshold | Event Viewer (`ID 4740`), ADUC |
| 2 | Unable to access domain / File Server by hostname | Windows Client | Misconfigured Preferred DNS | `ipconfig /all`, `nslookup`, `ping` |
| 3 | `Access Denied` on shared department folder | File Server | Conflicting NTFS/Share permissions | Effective Access, Security Tab |
| 4 | Windows client cannot connect to Linux Samba share | Ubuntu Server | Port `445` blocked by firewall | `ufw status`, `ss -tulnp`, `journalctl` |
| 5 | User unable to write files in Samba directory | Ubuntu Server | Insufficient Linux directory permissions | `ls -la`, `chmod`, `chown` |

---

## Incident Runbook Template

```markdown
### Incident #<N>: <Title>
- **Environment:**
- **Symptom:**
- **Diagnosis & Verification:**
- **Root Cause:**
- **Resolution:**
- **Prevention / Lesson Learned:**
```
