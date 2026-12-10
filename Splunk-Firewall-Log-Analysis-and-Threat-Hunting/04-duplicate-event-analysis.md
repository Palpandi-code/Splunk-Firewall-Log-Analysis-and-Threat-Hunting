# Checking for duplicate events

```spl
index="thc_firewall"
| dedup _raw
| stats count
```

![Duplicate event analysis](screenshots/02_duplicate_detection.png)

The count remained at 1,562 after deduplication, so no exact duplicate raw events were identified.

---

[Back to project overview](README.md)
