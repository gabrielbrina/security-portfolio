# Tuning Guidelines

Populate allowlists and thresholds before production:
- `allowlists/corp_cidrs.txt` — corporate egress/NAT ranges
- `allowlists/svc_accounts.txt` — service/automation accounts
- `allowlists/updater_parents.txt` — legitimate software updaters (e.g., SCCM)
- `allowlists/allow_domains.txt` — approved destinations
- `sensitive_tables.txt` — business-specific sensitive tables (e.g., hr_profile, sys_user)

Thresholds (starting points):
- Brute force: FAIL_MIN=10, DISTINCT_IP_MIN=3, FAIL_WINDOW=15m, SUCCESS_WINDOW=5m
- Phish outcome: egress window ≤60s, suspicious args regex tuned to your estate
- SaaS query: MIN_RECORDS=500 or MIN_BYTES=1MB; restrict to off-hours and first-seen logic

False-positive tips:
- Suppress corp IP + MFA PASS successes (or lower severity)
- Maintain per-app maintenance windows
- VIPs: keep alerts but route P1 in SOAR
