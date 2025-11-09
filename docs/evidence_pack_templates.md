# Evidence Pack Templates

Include these with each alert/ticket:
- **User:** email, manager, groups, VIP/Admin flag
- **Auth Context:** MFA result, session ID, device ID, previous successful login (geo/ASN/device) ±30d
- **Network/Intel:** Src IP/domain, ASN, Geo, TI reputation, first-seen in org
- **Host:** parent/child process, full command line, hashes, EDR verdict
- **Links:** IdP session logs, Chronicle alert, EDR case, Ticket
- **Analyst Notes:** triage outcome, containment actions, next steps
