# Firewall traffic baseline

I checked the distribution of allowed and blocked events.

```spl
index="thc_firewall"
| stats count by action
```

![Firewall actions](screenshots/04_firewall_action_analysis.png)

| Action | Count | Percentage |
| --- | ---: | ---: |
| Allowed | 1,197 | 76.63% |
| Blocked | 365 | 23.37% |

I also noticed an unusual increase in traffic on 20 November 2026, which led me to investigate blocked source IPs.

---

[Back to project overview](README.md)
