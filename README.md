# Find JBoss Network Scanner

![Inspected image](<Inspected image.png>)

This project scans a network segment and inventories systems that appear to run or contain Red Hat JBoss, EAP, or WildFly artifacts. Each discovered IP address is counted only once.

## What this does

- Discovers live hosts in a target CIDR using nmap.
- Attempts SSH checks against each discovered host.
- Detects JBoss/EAP/WildFly artifacts by checking:
  - installed packages
  - running processes
  - systemd unit names
  - common install directories
- For every matching unique IP, reports:
  - running JBoss process count
  - JBoss process user for every matched process (`PID:USER`)
  - system serial number
  - physical CPU socket count
  - physical CPU core count
  - logical CPU count (for reference)
- Prints a summary including:
  - total discovered hosts
  - unique IPs with JBoss artifacts
  - total running JBoss processes
  - unique system serial numbers, CPU sockets, and physical CPU cores across JBoss systems
  - hosts without JBoss artifacts
  - hosts unreachable via SSH
  - list of hosts where JBoss artifacts were found

## Folder structure

- ansible.cfg
- playbooks/scan_jboss_network.yml
- roles/jboss_network_scan/defaults/main.yml
- roles/jboss_network_scan/tasks/main.yml

## Prerequisites

- Ansible installed on the scanner host.
- Scanner host has nmap and nc installed.
- SSH access from scanner host to target systems (key-based access recommended).

Example package install on RHEL-like systems:

    sudo dnf install -y nmap nmap-ncat

## How to run

1. Change into the project directory.

    cd /home/sgallego/GIT/find_jboss

2. Run the scan with defaults.

    ansible-playbook -i localhost, playbooks/scan_jboss_network.yml

Default network is 192.168.0.0/24.

## Common runtime overrides

Scan a specific subnet:

    ansible-playbook -i localhost, playbooks/scan_jboss_network.yml \
      -e jboss_scan_network_cidr=192.168.0.0/24

Set SSH user and private key:

    ansible-playbook -i localhost, playbooks/scan_jboss_network.yml \
      -e jboss_scan_ssh_user=admin \
      -e jboss_scan_ssh_private_key=~/.ssh/id_rsa

Change SSH timeout and port:

    ansible-playbook -i localhost, playbooks/scan_jboss_network.yml \
      -e jboss_scan_ssh_port=22 \
      -e jboss_scan_connect_timeout=8



## Key variables

Defaults are defined in roles/jboss_network_scan/defaults/main.yml.

- jboss_scan_network_cidr: 10.34.95.0/24
- jboss_scan_ssh_user: current shell user
- jboss_scan_ssh_port: 22
- jboss_scan_ssh_private_key: empty
- jboss_scan_connect_timeout: 5
- jboss_scan_require_ssh_port_open: true
- jboss_scan_extra_ssh_options: empty

## AAP launch prompts

Run `aap/configure_jboss_network_scan_template.yml` with the `awx.awx` collection and controller credentials to create or update a **JBoss Network Scan** Job Template. Its launch survey prompts for the network CIDR, SSH user, SSH port, connection timeout, SSH-port probe behavior, and optional SSH options.

Pass the controller objects at runtime, for example:

```bash
ansible-playbook aap/configure_jboss_network_scan_template.yml \
  -e aap_organization='Default' \
  -e aap_inventory='Linux Inventory' \
  -e aap_project='find_jboss' \
  -e '{"aap_machine_credentials": ["JBoss SSH"]}'
```

Use an AAP **Machine Credential** for the SSH private key. If an environment requires a masked launch-time private-key field, add `-e aap_enable_private_key_survey=true`; do not enable it unless required. Controller surveys pass their answers to the job as extra variables, and survey-enabled variables can be supplied by a schedule as fixed extra data. [AAP/AWX survey documentation](https://docs.ansible.com/projects/awx/en/24.6.1/userguide/job_templates.html#surveys) and the [`awx.awx.job_template` module reference](https://docs.ansible.com/projects/ansible/13/collections/awx/awx/job_template_module.html) describe those behaviors.

## How to read results

At the end of the run, look for the summary block labeled:

- JBoss scan summary for <network>

The most important line for your goal is:

- Unique IPs with JBoss artifacts: <count>

That value is the number of discovered systems where JBoss signals were detected, deduplicated by IP address. A machine with several JBoss JVMs still has one inventory row; its `running JBoss processes` value shows the process count.

`CPU sockets` and `physical cores` are derived from `lscpu` topology. `logical CPUs` includes hyperthreads. System serial numbers are read from DMI when permissions and hardware expose them; unavailable serials are shown as `unknown` and excluded from the unique-serial total.

## Dashboard and history

Each scan writes or appends a timestamped record to `reports/jboss_scan_history.json` by default. Open `dashboard_site/dist/index.html` through a web server, then use **Import history JSON** to load that file. The dashboard stores the imported data in the browser, supports daily, weekly, monthly, and custom date-range views, and its report buttons open the browser print dialog so the selected report can be saved as a PDF.

Reusable daily, weekly, monthly, and historical PDF HTML layouts are in `dashboard_site/templates/pdf/`. The live dashboard applies the equivalent printable layout when a **Save … PDF** button is selected.

Set `jboss_scan_write_history=false` to disable creation of the local history file. The report location is configurable with `jboss_scan_report_directory` or `jboss_scan_history_file`.

## Troubleshooting

No hosts discovered:

- Confirm routing and network reachability from scanner host.
- Verify CIDR is correct.
- Check local firewall rules.

Hosts discovered but all unreachable via SSH:

- Validate SSH key and username.
- Ensure target SSH service is running and reachable on the configured port.
- Set jboss_scan_require_ssh_port_open=false if you want SSH attempts even when nc port probe fails.

Permission denied during SSH checks:

- Use a user with enough privileges to inspect services/processes/packages.
- Consider adding sudo logic in the role if your environment requires it.

## Edit history

- `2026-12-02T14:58:23Z` — Requested by: user — Change: add a JBoss dashboard, PDF reports, history, and process users — Synopsis: Documented the per-process user inventory field and the local scan-history/dashboard workflow.
- `2026-12-02T15:05:31Z` — Requested by: user — Change: add dashboard and PDF templates — Synopsis: Documented the reusable daily, weekly, monthly, and historical report templates.
- `2026-12-02T15:36:46Z` — Requested by: user — Change: add Inspected image.png below the README title — Synopsis: Embedded the repository image immediately below the main title.
- `2026-12-02T15:59:52Z` — Requested by: user — Change: make scan settings launch prompts in an AAP template — Synopsis: Documented the controller Job Template survey and secure Machine Credential workflow.
# find_jboss
