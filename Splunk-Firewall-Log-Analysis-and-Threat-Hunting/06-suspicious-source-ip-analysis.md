# Investigating suspicious source IPs

```spl
index="thc_firewall" action="blocked"
| stats count by src_ip
| sort -count
| head 10
```

![Blocked source IPs](screenshots/05_blocked_source_ip_analysis.png)

One IP, `185.243.115.20`, accounted for 256 out of 365 blocked events (70.14%). I checked whether any traffic from this IP was allowed.

```spl
index="thc_firewall" src_ip="185.243.115.20"
| stats count by action
```

![Source IP actions](screenshots/06_suspicious_ip_action_analysis.png)

All 256 observed events were blocked.

---

[Back to project overview](README.md)
