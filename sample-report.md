# Entra ID Privileged Access Review

_Generated 2026-07-01 00:22 UTC · stale threshold: 90 days_

## Summary

- **4** findings (3 high, 1 medium, 0 low)

## Findings

### [HIGH] old-admin@contoso.com — Global Administrator

No interactive sign-in for 214 days (threshold 90).

Related controls:
- **SOC 2 CC6.1** — Logical access is restricted to authorized users
- **SOC 2 CC6.3** — Access is removed when no longer required
- **ISO 27001:2022 A.5.18** — Access rights reviewed and adjusted
- **NIST 800-53 AC-2(3)** — Disable/remove inactive accounts

### [HIGH] consultant_ext#EXT#@contoso.com — Security Administrator

External guest account holds a privileged directory role.

Related controls:
- **SOC 2 CC6.1** — Logical access is restricted to authorized users
- **ISO 27001:2022 A.5.15** — Access control based on business need
- **NIST 800-53 AC-6** — Least privilege

### [HIGH] 9 accounts — Global Administrator

9 Global Administrators exceeds the recommended maximum of 5.

Related controls:
- **SOC 2 CC6.1** — Logical access is restricted to authorized users
- **ISO 27001:2022 A.5.15** — Access control based on business need
- **NIST 800-53 AC-6(5)** — Privileged accounts limited to necessary personnel

### [MEDIUM] svc-legacy@contoso.com — Application Administrator

No interactive sign-in on record for a privileged account.

Related controls:
- **SOC 2 CC6.1** — Logical access is restricted to authorized users
- **SOC 2 CC6.3** — Access is removed when no longer required
- **ISO 27001:2022 A.5.18** — Access rights reviewed and adjusted
- **NIST 800-53 AC-2(3)** — Disable/remove inactive accounts
