# Checking destination IP and ports

```spl
index="thc_firewall" src_ip="185.243.115.20"
| stats count by dest_ip
| sort -count
```

![Destination IP](screenshots/07_destination_ip_investigation.png)

All events targeted `10.10.1.15`. I then checked the destination ports.

```spl
index="thc_firewall" src_ip="185.243.115.20"
| stats count by dest_port
| sort -count
```

![Destination ports](screenshots/08_destination_port_analysis.png)

The 256 events targeted 256 distinct ports on the same system, suggesting possible port scanning.

---

[Back to project overview](README.md)
