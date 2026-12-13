# Incident Report — INC-001

**Type:** Simulated SQL injection signature detection and prevention  
**Environment:** Isolated network security lab  
**Event date:** 14 December 2026, approximately 00:19:56 ICT (UTC+7)  
**Detection source:** Suricata IPS (inline NFQUEUE)

## Event details

| Field | Observed value |
|---|---|
| Source IP | 192.168.10.10 (Kali Linux) |
| Source port | TCP 41048 |
| Destination IP | 192.168.20.20 (Monitoring Server) |
| Destination port | TCP 80 |
| Signature | ET EXPLOIT Nagios XI SQL Injection |
| SID / revision | 2025772 / 2 |
| Severity | 1 |
| Flow ID | 1238352541024112 |
| IPS action | blocked |

## Investigation

1. The synthetic HTTP request sent from Kali timed out.
2. Grafana showed a blocked security event. The event JSON was reviewed in Loki to identify the source, destination, action and signature.
3. Loki was queried by source IP and flow ID. The captured flow-ID query returned one matching alert record; no additional correlated records were demonstrated by that query.
4. Nginx access logs and service status were checked. The inspected access-log excerpt did not show a corresponding request at the blocked event time. A subsequent legitimate HTTP request returned 200 OK.
5. The dashboard showed both monitored targets online. Suricata, Alloy and Node Exporter were all active on the Security Gateway, and Nginx was active on the Monitoring Server.

## Impact and conclusion

The test confirmed that the inline IPS blocked a request matching the selected signature while legitimate HTTP access remained available in the follow-up test. There was no observed service disruption in those checks. This does not establish successful exploitation, the presence of Nagios XI, or the absence of all other security issues.

Discord notification delivery was verified in separate alerting and post-reboot tests; a Discord screenshot for this particular incident was not documented.

## Evidence

The investigation is documented in Section 8.6 of the technical report. Supporting evidence includes Grafana dashboard observations, Suricata EVE events, Loki queries, Nginx access logs and service health checks. See [flow-ID investigation](screenshots/13-incident-investigation.png) and [evidence index](evidence.md).
