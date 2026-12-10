# Checking the activity timeline

```spl
index="thc_firewall" src_ip="185.243.115.20"
| timechart span=1m count
```

![Activity timeline](screenshots/09_suspicious_activity_timeline.png)

On 20 November, the chart showed 60 events per minute for four consecutive minute buckets, followed by 16 in the fifth. This consistent pattern suggested automation, although the exact tool and individual event intervals were not confirmed.

---

[Back to project overview](README.md)
