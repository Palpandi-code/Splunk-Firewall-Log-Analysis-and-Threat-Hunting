# About this project

In this project, I analysed firewall logs using Splunk Enterprise. While checking the overall traffic, I noticed an unusual increase in network activity on 20 November 2026.

I started investigating the blocked traffic and found that a single external IP address was responsible for most of the blocked events. I then checked the destination IP, destination ports, traffic frequency and IP reputation.

Based on my findings, I identified possible automated TCP port scanning and classified the activity as a true positive for scanning behaviour with provisional low severity.

| **Finding** | **Observation** |
|---|---|
| Total Events | 1,562 |
| Duplicate Events | 0 |
| Traffic Anomaly | 20 November 2026 |
| Suspicious Events | 256 blocked TCP events |
| Destination Ports | 256 unique ports |
| Suspicious Activity | Possible automated TCP port scanning |
| Classification | True Positive for scanning behaviour |
| Severity | Low (provisional) |
| Recommendation | Documentation and continued monitoring |
