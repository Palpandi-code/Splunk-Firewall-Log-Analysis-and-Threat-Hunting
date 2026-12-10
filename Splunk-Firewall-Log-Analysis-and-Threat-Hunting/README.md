# Firewall Log Analysis & Threat Hunting with Splunk

`Splunk Enterprise` · `SPL` · `SOC Analyst Lab`

## About this project

I built this lab to practise investigating firewall logs in Splunk the way a SOC analyst would, starting with log validation, establishing a traffic baseline and investigating suspicious activity.

| Finding | Summary |
| --- | --- |
| Data quality | 1,562 events; no exact duplicates |
| Traffic anomaly | Unusual increase on 20 November 2026 |
| Suspicious source (`185.243.115.20`) | 256 blocked TCP events targeting 256 distinct ports on one internal IP |
| Triage | Suspected automated port scanning; provisional low severity |

## Investigation walkthrough

- [About this project](01-introduction.md)
- [Lab setup](02-lab-setup.md)
- [Checking log ingestion](03-log-ingestion-validation.md)
- [Checking for duplicate events](04-duplicate-event-analysis.md)
- [Firewall traffic baseline](05-firewall-traffic-baseline.md)
- [Investigating suspicious source IPs](06-suspicious-source-ip-analysis.md)
- [Checking destination IP and ports](07-destination-ip-and-port-analysis.md)
- [Checking the activity timeline](08-time-based-analysis.md)
- [Checking firewall rules and protocols](09-firewall-rule-and-protocol-analysis.md)
- [Checking IP reputation](10-ip-reputation-analysis.md)
- [MITRE ATT&CK mapping](11-mitre-attack-mapping.md)
- [Next steps & triage recommendations](12-incident-triage-and-recommendations.md)
- [Scope & limitations](13-scope-and-limitations.md)
- [Key takeaways](14-key-takeaways.md)
- [References](15-references.md)

## Lab setup

| Detail | Value |
| --- | --- |
| Tool | Splunk Enterprise |
| Index | `thc_firewall` |
| Log file | `thc_firewall.ndjson` |
| Sourcetype | `_json` |
| Firewall | `thc-fw01` |
| Time range | All time (16–22 November 2026) |

*(Note: This was an offline lab using saved firewall logs, not a live production incident.)*

## Skills demonstrated

- Splunk SPL and firewall log analysis
- Log validation and traffic baselining
- Suspicious traffic investigation and IP reputation analysis
- MITRE ATT&CK mapping and SOC L1 triage
