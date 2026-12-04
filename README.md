# NodeSweep

**Find every network device and make sure it's monitored.**

> This is a **showcase** repository: an overview, screenshots and a demo of the project.
> The source code is kept **private**. **Source code and a live walkthrough are available on request.**
> Contact: acabojonna199@gmail.com · https://www.linkedin.com/in/jonna-a-28b55030b/

![NodeSweep dashboard at 100% coverage](docs/dashboard-after.png)
<sub>NodeSweep in my home lab: 100% of discovered devices monitored.</sub>

## The problem

Monitoring often falls behind the network. Devices are added, replaced or readdressed, and Zabbix is
not always updated. Manual onboarding leads to:

- **Unmonitored devices:** new equipment that is never added, so the first "alert" is a customer calling during an outage
- **Stale monitoring:** hosts with the wrong template, an old IP address or an outdated SNMP password that silently stop collecting data
- **Ghost hosts:** decommissioned devices that stay in Zabbix and create false alarms
- **Security gaps:** devices still using default or weak SNMP communities
- **Alert fatigue:** noisy, unreliable alerts that hide real incidents
- **Knowledge gaps:** troubleshooting steps and change history held by individuals instead of shared across shifts

## Purpose

To ensure complete and accurate monitoring coverage by automating device discovery, Zabbix
onboarding and configuration auditing, without generating false alarms.

## Objectives

- **Full coverage:** identify every active device on the network and confirm it is monitored
- **Less manual work:** onboard devices to Zabbix automatically with vendor-appropriate templates
- **Accurate monitoring:** detect drift, including template mismatches, IP changes, SNMP credential mismatches and decommissioned hosts
- **No false alarms:** confirmation sweeps, collector self-checks and maintenance windows
- **Security:** flag devices using default or weak SNMP communities
- **Knowledge sharing:** built-in runbooks and an auditable change history the team can comment on

## What NodeSweep does

NodeSweep runs automatically and answers one question: **is everything on the network actually monitored?**

1. **Discovers** devices across management subnets (ICMP + SNMP).
2. **Fingerprints** each one: vendor and model from SNMP (Cisco, Juniper, Fortinet, ADVA, Linux…).
3. **Decides** what to do using version-controlled rules: access switches, customer demarcs and servers are onboarded **automatically**; core, PE routers and firewalls wait for **human approval**.
4. **Onboards** them into **Zabbix** through its API, with the right template, host group and tags.
5. **Audits drift:**
   - **Unmonitored:** on the network, but not in Zabbix
   - **Ghost hosts:** in Zabbix, but gone from the network (disabled, never deleted automatically)
   - **Mismatches:** default SNMP passwords, wrong templates
   - **Credential / address drift:** the device's SNMP password or IP changed but Zabbix still has the old one, so monitoring is silently failing. One click syncs it.
6. **Shows customer impact:** which customer circuits and SLA tiers ride an unmonitored device.
7. **Keeps history in ClickHouse** (streamed through Kafka) for reports: daily coverage, coverage by site, recurring drift, time to onboard, alerts by type, plus CSV export.
8. **Alerts** via Slack or Telegram, with **maintenance windows** for planned work and a tracked **false-alarm rate**.
9. **Built-in runbooks (knowledge transfer):** every alert has a "How to handle" link to a runbook with what it means, checklists, copy-able commands and escalation contacts. A start-here guide and glossary help new NOC engineers. Runbooks are **editable in the browser**, with revision history.
10. **History tab:** an audit trail of every change (who approved, retired, synced, edited a runbook…), with **comments** on each entry for shift-to-shift context.
11. **Secured** with multi-user login, and secrets never appear in alerts.

## Who benefits

| Who | Benefit |
|---|---|
| **NOC engineers** | No manual onboarding, and no surprise outages on devices nobody was watching |
| **Customers** | Their circuits and demarc devices are monitored from day one |
| **NOC and network managers** | Coverage %, trend and drift report for audits and SLA reviews |
| **Security teams** | Unknown devices and default SNMP credentials flagged automatically |

## Built to avoid false alarms

- A new device must answer **2 sweeps in a row** before any action.
- A host must be missing **3 sweeps in a row** before it's called a ghost.
- If the number of devices found **drops sharply**, NodeSweep assumes **its own** collector has a problem: one self-alert, with no flood of fake "device down" alerts.
- **One alert per problem** (deduplicated), plus **maintenance mode** and **dismiss**.
- A **safety limit** on automatic onboarding per sweep.
- **Maintenance windows** by site, subnet or device.
- Operators rate alerts as **real or false**, and the **false-alarm rate** is tracked (target under 5%).

All of these behaviours are covered by automated tests.

## Demo results (home lab)

Tested in a Docker lab with real Zabbix 7.0 and simulated network devices running real SNMP agents:

| | Before | After |
|---|---|---|
| Coverage | 44% | **100%** |
| Unmonitored devices | 5 | 0 |
| Ghost hosts | 1 | 0 (retired safely) |
| Weak SNMP credentials | 4 | 0 (rotated, with monitoring kept in sync) |

- Found 6 new devices, onboarded the access switches, customer demarcs and (after one new rule) a Linux server automatically
- Held the core switch, PE router and firewalls for approval
- Caught a ghost host that Zabbix independently confirmed as unreachable
- Coverage went from 44% to 100% with no false alarms when a device briefly dropped

**Before:** first sweep after six new devices appeared (44% coverage, drift waiting for action)

![NodeSweep before: 44% coverage](docs/dashboard-before.png)

**In Zabbix:** every host created by NodeSweep through the API, with the template and role tags chosen by the rules. The ghost host `cisco-acc-07` was retired (disabled, not deleted).

![Zabbix hosts onboarded by NodeSweep](docs/zabbix-hosts.png)

**Runbooks:** every alert links to a runbook with checks, copy-able commands and escalation steps. Editable in the browser, with revisions.

![NodeSweep runbook](docs/runbook.png)

**History:** every change by the NOC and by NodeSweep itself, with comments for shift-to-shift context.

![NodeSweep history](docs/history.png)

<!-- Add your Reports page screenshot:
![Reports from ClickHouse](docs/reports.png)
-->

## Architecture

```
 scheduled sweep ─► ICMP + SNMP discovery ─► fingerprint ─► rules (Git) ─► Zabbix API
                                                                            │
          ┌───────────────────────┬──────────────────────┬──────────────────┤
          ▼                       ▼                      ▼                  ▼
     drift audit          customers at risk        alerts (deduped)    Kafka → ClickHouse
 (unmonitored / ghost /   (MySQL circuit DB)       Slack / Telegram    → Reports page
  mismatch / credentials)                          maintenance windows   (SQL, CSV)
```

## Tech

Python · FastAPI · SNMP (net-snmp, fping) · Zabbix 7 API · Kafka · ClickHouse · MySQL · SQLite · Docker Compose · pytest (34 automated tests) · GitHub Actions CI

## Status

**v1.0.1** (light theme). Portfolio project, built and tested in a home lab with simulated devices, not production.

## Licence

© 2026 Jonna Acabo. All rights reserved. The text, images and design in this repository may not be
reused without permission. The software itself is not published here.
