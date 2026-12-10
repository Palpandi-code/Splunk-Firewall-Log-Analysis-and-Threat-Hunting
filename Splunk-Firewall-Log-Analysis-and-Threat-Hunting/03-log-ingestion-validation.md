# Checking log ingestion

I first checked whether the firewall logs were available in Splunk.

```spl
index="thc_firewall"
```

![Log discovery](screenshots/01_log_discovery.png)

Splunk returned 1,562 events. I then checked the fields needed for investigation.

```spl
index="thc_firewall"
| table _time src_ip dest_ip dest_port protocol action bytes_out rule
```

![Field validation](screenshots/03_field_validation.png)

The required fields were available for further analysis.

---

[Back to project overview](README.md)
