# Network Security & Monitoring Lab

I built a three-VM network in VMware Workstation to answer two questions. Can an untrusted client reach a web server while SSH and host metrics stay restricted? When a connection times out, how can I tell where the traffic stopped?

**Result** — Kali reached Nginx on TCP 80. The gateway blocked new connections from Kali to the server on TCP 22 and 9100. Suricata blocked a synthetic HTTP request on the allowed web port, and an ordinary request immediately afterward returned HTTP 200. I repeated these checks after reboot.

[Deployment notes](docs/deployment.md) · [15 evidence screenshots](docs/evidence.md) · [Incident report INC-001](docs/incident-report.md) · [Grafana dashboard JSON](grafana/network-security-operations.json)

Jump to [network architecture](#network-architecture), [firewall and IPS tests](#firewall-and-inline-inspection), [monitoring](#monitoring-and-alerting), [reboot results](#validation-after-reboot) or [configuration files](#configuration-and-scope).

## Network architecture

![Kali and the Monitoring Server sit on separate VMware networks behind a three-interface Security Gateway. Windows reaches Grafana through SSH.](docs/diagrams/network-topology.png)

Kali and the Monitoring Server (MS) each have one network adapter. I disabled VMware DHCP and host adapters on [VMnet2 and VMnet3](docs/screenshots/01-network-segmentation.png) so traffic between the two subnets crosses the Security Gateway (SG).

| Node | Interface | Network | IPv4 address | Default gateway |
|---|---|---|---|---|
| Security Gateway | ens33 | VMnet8 · WAN | 192.168.199.130/24 (DHCP) | 192.168.199.2 |
| Security Gateway | ens37 | VMnet2 · Untrusted | 192.168.10.1/24 | — |
| Security Gateway | ens38 | VMnet3 · Protected | 192.168.20.1/24 | — |
| Kali Linux | eth0 | VMnet2 · Untrusted | 192.168.10.10/24 | 192.168.10.1 |
| Monitoring Server | ens33 | VMnet3 · Protected | 192.168.20.20/24 | 192.168.20.1 |

- **Between subnets** — I enabled [IPv4 forwarding](configs/security-gateway/sysctl/99-lab-router.conf). A packet capture showed the same source and destination IPs on both interfaces, with the request TTL falling from 64 to 63.
- **Internet access** — The gateway [masquerades both internal subnets](docs/screenshots/03-nat-counter.png) on ens33. In one capture, the source changed from `192.168.10.10` to `192.168.199.130` before the packet reached VMware NAT. The WAN lease can change.
- **Management** — Windows connects to the SG over SSH on VMnet8. The [local port forward](docs/deployment.md#4-grafana-restoration) maps `127.0.0.1:3000` to Grafana on `192.168.20.20:3000` through the SG.

## Firewall and inline inspection

![The gateway filters traffic at priority 0 and queues permitted Kali–MS traffic at priority 10 for a Suricata verdict.](docs/diagrams/ips-packet-flow.png)

The [nftables ruleset](configs/security-gateway/nftables.conf) applies a stateful, default-deny forwarding policy. It allows ICMP echo and HTTP from Kali to MS and permits established replies. Only permitted packets matching the Kali–MS addresses and interfaces in either direction enter NFQUEUE 0. Internet traffic and connections to the gateway stay outside this queue. Without a queue listener, the inspected path fails closed.

### Where did the SSH connection stop?

Kali could [reach HTTP while SSH and metrics timed out](docs/screenshots/04-firewall-testing.png). Both restricted ports accepted connections from the SG, so I checked the forwarding path. During one SSH attempt, tcpdump recorded [five SYN packets on ens37](docs/screenshots/05-firewall-ingress-capture.png) and [no matching packets on ens38](docs/screenshots/06-firewall-egress-capture.png). The repeated SYNs shared a source port and sequence number. The captures placed the loss at the gateway, consistent with the firewall policy.

### What changed when I enabled IPS?

I tested the same benign HTTP marker against Nginx in two stages. The repository contains the [final local rules](configs/security-gateway/suricata/lab-detection.rules) and the [systemd override for inline mode](configs/security-gateway/systemd/suricata.service.d/90-ips.conf).

| Stage | Suricata rule | Observed result |
|---|---|---|
| Passive IDS on ens37 (AF_PACKET) | SID 1000001 rev 1, `alert` | Suricata logged `allowed` and the marker returned HTTP 200. |
| Inline IPS (NFQUEUE 0) | SID 1000001 rev 2, `drop` | Suricata logged `blocked`. The marker timed out and ordinary HTTP still returned 200. |

I also used [drop.conf](configs/security-gateway/suricata/drop.conf) to change one Emerging Threats signature, SID 2025772, from alert to drop. [Grafana recorded the block](docs/screenshots/11-security-dashboard.png). The test exercised a signature against a static Nginx site. No Nagios XI installation or successful exploit was involved.

## Monitoring and alerting

![Prometheus scrapes both host exporters, Alloy sends Suricata logs to Loki, and Grafana queries both data sources and notifies Discord.](docs/diagrams/monitoring-data-flow.png)

[Prometheus](configs/monitoring-server/monitoring-stack/prometheus.yml) scrapes both host-based Node Exporters every 15 seconds. [Alloy](configs/security-gateway/alloy/config.alloy) reads Suricata EVE JSON on the SG and pushes events to [Loki](configs/monitoring-server/monitoring-stack/loki.yml). Grafana queries both [data sources](configs/monitoring-server/monitoring-stack/provisioning/datasources/datasources.yml) over the Compose network.

The 10-panel dashboard combines [host resource usage](docs/screenshots/09-dashboard-overview.png), [gateway interface traffic](docs/screenshots/10-network-traffic.png) and security events. A single packet can match several signatures, so the dashboard counts alert records separately from packet counters.

Grafana evaluates [five alert rules](grafana/alert-rules.yaml) every 30 seconds and sends notifications through a [Discord contact point](grafana/contact-points.example.yaml).

| Alert | Condition | Verification |
|---|---|---|
| Node Exporter Down | Scrape failure for 30 seconds | Stopping the SG exporter triggered a [Discord notification identifying the target](docs/screenshots/12-discord-infrastructure-alert.png). |
| Suricata Telemetry Lost | No EVE stats for 2 minutes | Stopping Alloy triggered the alert. Restarting it restored Normal status. |
| Suricata IPS - Suspicious Traffic Blocked | At least one blocked alert in 5 minutes | Discord delivered Firing and Resolved notifications. |
| High RAM Usage | Above 85% for 2 minutes | Configured. Threshold firing was not verified. |
| High Disk Usage | Root filesystem above 85% for 1 minute | Configured. Threshold firing was not verified. |

### Incident investigation

In [INC-001](docs/incident-report.md), I filtered Loki by source IP and [flow ID](docs/screenshots/13-incident-investigation.png) to identify one blocked HTTP event. I checked the Nginx access log and service status, then confirmed a legitimate request still returned 200. The Discord delivery tests were separate from this incident.

## Validation after reboot

| Check | Observed result |
|---|---|
| [Routing and Internet access](docs/screenshots/02-routing-verification.png) | Kali received 3/3 ICMP replies. Traceroute reached MS via 192.168.10.1. Outbound HTTPS returned HTTP/2 200. |
| [Suricata startup](docs/screenshots/07-suricata-nfqueue.png) | NFQ mode, queue 0 registered, 53,738 rules loaded with zero failures or skips. Both queue counters were zero before testing. |
| [Inline inspection](docs/screenshots/08-ips-blocking.png) | The marker timed out after 5 seconds. The next ordinary request returned HTTP 200. |
| [Service health](docs/screenshots/14-service-verification.png) | Nginx returned 200, Grafana reported a healthy database, Loki was ready and the MS exporter returned metrics. |
| [Dashboard](docs/screenshots/15-post-reboot-dashboard.png) | Both targets were online. The selected 15-minute window showed 21 alerts, including one blocked event. |

Both Ubuntu servers reported zero failed systemd units and all three monitoring containers restarted. After the traffic tests, I recorded 41 packets queued toward MS and 36 in reverse. These 77 packets went to Suricata for inspection. The counters include accepted traffic.

## Configuration and scope

| Component | Files |
|---|---|
| Security Gateway | [Netplan](configs/security-gateway/netplan/) · [Firewall and NAT](configs/security-gateway/nftables.conf) · [Suricata](configs/security-gateway/suricata/suricata.yaml) · [Service overrides](configs/security-gateway/systemd/suricata.service.d/) |
| Monitoring Server | [Netplan](configs/monitoring-server/netplan/50-cloud-init.yaml) · [Nginx](configs/monitoring-server/nginx/) · [Docker Compose](configs/monitoring-server/monitoring-stack/compose.yaml) |
| Grafana | [Dashboard, alert rules and contact point example](grafana/) |

**Recorded versions** — Ubuntu Server 24.04 LTS, Suricata 8.0.8, Nginx 1.24.0, Docker Engine 29.1.3, Compose 2.40.3, Prometheus 3.17.0, Loki 3.7.0 and Grafana 13.4.0.

I verified recovery on the existing VMs. A clean deployment from these selected exports remains untested. Read the [deployment notes](docs/deployment.md) before applying any configuration. The gateway file starts with `flush ruleset` and assumes a dedicated lab gateway.

The lab has one gateway and one monitoring server. Loki runs without authentication on the protected network. Testing covered the documented IPv4 paths. High availability, IPv6 policy validation and IPS throughput benchmarking were outside scope.
