# jboss_network_scan role

Scans a network segment for reachable systems and checks each reachable host for Red Hat JBoss/EAP/WildFly artifacts. A discovered IP is inventoried once, even if it is returned more than once by discovery.

## What it reports

- Total discovered hosts
- Unique IPs with JBoss artifacts
- Running JBoss process count per matching system and in total
- JBoss process user per matching process, reported as `PID:USER`
- System serial number per matching system and unique serial count
- Physical CPU sockets and physical CPU cores per matching system and in total
- Hosts without JBoss artifacts
- Hosts unreachable via SSH
- List of hosts where JBoss artifacts were detected

## Detection signals

A host is considered to have JBoss artifacts if at least one signal is present:

- Installed package names matching `jboss`, `eap`, or `wildfly`
- Running processes matching `jboss`, `org.jboss`, or `wildfly`
- systemd units matching `jboss`, `eap`, or `wildfly`
- Known filesystem paths:
  - `/opt/jboss`
  - `/opt/wildfly`
  - `/opt/rh/eap7`
  - `/opt/rh/eap8`
  - `/usr/share/jbossas`

## Defaults

Defined in `defaults/main.yml`:

- `jboss_scan_network_cidr: 192.168.0.0/24`
- `jboss_scan_ssh_user: {{ lookup('env', 'USER') }}`
- `jboss_scan_ssh_port: 22`
- `jboss_scan_ssh_private_key: ""`
- `jboss_scan_connect_timeout: 5`
- `jboss_scan_require_ssh_port_open: true`
- `jboss_scan_write_history: true` (appends dashboard data to `reports/jboss_scan_history.json`)

## Run

From `aap_workflow_project`:

```bash
ansible-playbook -i localhost, playbooks/scan_jboss_network.yml
```

Override defaults at runtime:

```bash
ansible-playbook -i localhost, playbooks/scan_jboss_network.yml \
  -e jboss_scan_network_cidr=192.168.0.0/24 \
  -e jboss_scan_ssh_user=admin \
  -e jboss_scan_ssh_private_key=~/.ssh/id_rsa
```

## Notes

- The scanner host must have `nmap` and `nc` installed.
- SSH key-based access is recommended for non-interactive scanning.

## Edit history

- `2026-12-02T14:58:23Z` — Requested by: user — Change: add a JBoss dashboard, PDF reports, history, and process users — Synopsis: Documented per-process `PID:USER` reporting and persistent dashboard history.
