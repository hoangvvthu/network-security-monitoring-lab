# Evidence index

Selected screenshots extracted from lab evidence document. The private original document is not included. Page references identify the source; screenshots may show different test times. The Discord screenshot is cropped to omit local action links.

| Screenshot | Source page | Evidence |
|---|---:|---|
| [01-network-segmentation](screenshots/01-network-segmentation.png) | 2 | VMware network editor: isolated VMnet2 and VMnet3, NAT VMnet8. |
| [02-routing-verification](screenshots/02-routing-verification.png) | 49 | Post-reboot ICMP, traceroute and HTTPS access. |
| [03-nat-counter](screenshots/03-nat-counter.png) | 7 | Outbound masquerade rule counters. |
| [04-firewall-testing](screenshots/04-firewall-testing.png) | 50 | HTTP allowed; SSH and metrics connections time out. |
| [05-firewall-ingress-capture](screenshots/05-firewall-ingress-capture.png) | 18 | TCP SYN packets observed on ens37. |
| [06-firewall-egress-capture](screenshots/06-firewall-egress-capture.png) | 18 | No matching TCP SYN packets observed on ens38. |
| [07-suricata-nfqueue](screenshots/07-suricata-nfqueue.png) | 48 | Post-reboot NFQ capture mode and 53,738 loaded rules. |
| [08-ips-blocking](screenshots/08-ips-blocking.png) | 50 | Synthetic IPS marker times out; normal HTTP still returns 200. |
| [09-dashboard-overview](screenshots/09-dashboard-overview.png) | 29 | Dashboard security counts and infrastructure gauges. |
| [10-network-traffic](screenshots/10-network-traffic.png) | 29–30 | Interface RX/TX monitoring. |
| [11-security-dashboard](screenshots/11-security-dashboard.png) | 36 | Blocked ET signature and source IP in Grafana. |
| [12-discord-infrastructure-alert](screenshots/12-discord-infrastructure-alert.png) | 40 | Discord Firing for Node Exporter Down; local URLs cropped. |
| [13-incident-investigation](screenshots/13-incident-investigation.png) | 46 | Loki flow-ID query with one matching record. |
| [14-service-verification](screenshots/14-service-verification.png) | 49 | Post-reboot Nginx, Grafana, Loki and Node Exporter checks. |
| [15-post-reboot-dashboard](screenshots/15-post-reboot-dashboard.png) | 50 | Both monitored targets online and IPS events visible. |
