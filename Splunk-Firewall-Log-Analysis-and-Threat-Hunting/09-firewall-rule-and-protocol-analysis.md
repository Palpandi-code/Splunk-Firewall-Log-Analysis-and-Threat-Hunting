# Checking firewall rules and protocols

```spl
index="thc_firewall" src_ip="185.243.115.20"
| stats count by rule
```

![Firewall rule](screenshots/10_firewall_rule_analysis.png)

All 256 events were associated with `inbound-deny`.

```spl
index="thc_firewall" src_ip="185.243.115.20"
| stats count by protocol
```

![Protocol analysis](screenshots/11_protocol_analysis.png)

All events used TCP. Together with the earlier findings, this supported suspected automated TCP port scanning.

---

[Back to project overview](README.md)
