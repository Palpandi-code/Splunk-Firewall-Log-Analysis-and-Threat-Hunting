# About this project

I built this lab to practise investigating firewall logs in Splunk the way a SOC analyst would, starting with log validation, establishing a traffic baseline and investigating suspicious activity.

| Finding | Summary |
| --- | --- |
| Data quality | 1,562 events; no exact duplicates |
| Traffic anomaly | Unusual increase on 20 November 2026 |
| Suspicious source (`185.243.115.20`) | 256 blocked TCP events targeting 256 distinct ports on one internal IP |
| Triage | Suspected automated port scanning; provisional low severity |


---

[Back to project overview](README.md)
