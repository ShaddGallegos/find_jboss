# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### Added

- Per-IP JBoss inventory with duplicate discovered addresses removed.
- Detection support for JBoss, EAP, and WildFly package, process, service, and filesystem signals.
- Per-system inventory fields for the user of every matched JBoss process (`PID:USER`), system serial number, physical CPU sockets, physical CPU cores, and logical CPUs.
- Persistent scan history at `reports/jboss_scan_history.json`, enabled by default.
- Private HTML dashboard source in `dashboard_site/` with JSON-history import, browser-local persistence, daily/weekly/monthly controls, custom date ranges, inventory trend chart, and print-to-PDF reports.
- Reusable daily, weekly, monthly, and historical HTML print templates in `dashboard_site/templates/pdf/`.
- A controller-configuration playbook and launch-survey template for the JBoss network scan Job Template.

### Changed

- The scan summary now reports unique JBoss IPs, total running JBoss processes, unique serial numbers, and physical capacity totals.
- Documentation and the quick-start checklist now describe the inventory, history, and dashboard workflow.

### Notes

- The dashboard reports inventory trends, not live CPU or memory utilization. Its trends are based on scan snapshots.
- Serial numbers require host DMI access. Missing values are reported as `unknown` and excluded from unique-serial totals.

## Edit history

- `2026-12-02T14:58:23Z` — Requested by: user — Change: create a Markdown audit skill — Synopsis: Added this changelog and recorded the project’s inventory, dashboard, and reporting enhancements.
- `2026-12-02T15:05:31Z` — Requested by: user — Change: add dashboard and PDF templates — Synopsis: Recorded the reusable report-template assets and dashboard preview update.
- `2026-12-02T15:59:52Z` — Requested by: user — Change: make scan settings launch prompts in an AAP template — Synopsis: Recorded the AAP launch-survey configuration and credential guidance.
