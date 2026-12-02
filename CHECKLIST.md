# find_jboss — Checklist

Purpose: Scan a network for JBoss/EAP/WildFly systems and inventory each matching IP once.

Prerequisites
- `ansible-core` (for playbooks)

Quick start
```bash
cd find_jboss
ansible-playbook -i localhost, playbooks/scan_jboss_network.yml
```

Verify
- Confirm the `JBoss instance inventory` lists each matching IP once.
- Review the per-IP system serial number, CPU socket count, and physical core count.
- Review the summary totals for unique JBoss IPs, running JBoss processes, unique serials, sockets, and cores.

Notes
- See `README.md` for specific playbook names and variable usage.

## Edit history

- `2026-12-02T14:58:23Z` — Requested by: user — Change: add a JBoss dashboard, PDF reports, history, and process users — Synopsis: Corrected the playbook command and added verification steps for unique inventory and hardware totals.
