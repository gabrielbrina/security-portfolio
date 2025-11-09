# Security Portfolio (Chronicle YARA‑L + SOAR)

This repository showcases three interviewer‑friendly artifacts aligned to identity, phishing‑outcome, and SaaS‑insider scenarios:
- **Detections (YARA‑L 2.0)** in `detectors/`
- **SOAR Playbook** in `playbooks/`
- **Unit‑style tests** in `tests/`
- **Evidence packs & tuning guides** in `docs/`

> These rules are written to be *readable* and *tunable*. Field names follow Google SecOps / Chronicle UDM conventions and may require minor mapping in your tenant.

## Contents
- `detectors/identity_brute_force_success.yaral` — Password‑spray / brute force from ≥3 IPs, then success
- `detectors/phishing_outcome_proc_spawn_egress.yaral` — Mail client/webmail → LOLBin child → egress
- `detectors/saas_sensitive_data_query.yaral` — Large query to sensitive ServiceNow tables by non‑privileged user (bonus)
- `playbooks/pb_contain_compromised_account.json` — Auto/Human‑gated containment for compromised identity
- `tests/*.json` — Positive/negative fixtures for quick validation
- `docs/evidence_pack_templates.md` — Copy‑paste fields/links to attach to tickets
- `docs/tuning_guidelines.md` — Thresholds, allowlists, and false‑positive controls

## Quick Start
1. **Review thresholds** at the top of each rule (FAIL_MIN, DISTINCT_IP_MIN, etc.).
2. Populate allowlists in `docs/tuning_guidelines.md` (VIPs, service accounts, corporate CIDRs).
3. Use `tests/*.json` as mental unit tests (or adapt to your pipeline).
4. Adapt playbook actions to your IdP, EDR, ticketing, and messaging.

## Validation Ideas
- Simulate password sprays (multiple IPs) then a legit success.
- Use Atomic Red Team / TryHackMe to spawn LOLBins and egress.
- Run a ServiceNow dev instance query to sensitive tables with a low‑priv user.

## Notes
- YARA‑L syntax here is Chronicle‑style and illustrative; adjust to your tenant’s exact UDM fields.
- The SOAR JSON is a portable *content pack* representation. Map tasks to your platform actions.
