# Deployment and configuration notes

These are selected snapshots of the running lab, **not an unattended installer**. A fresh deployment from this repository has not been tested. Keep the original backups privately. Work only in an isolated authorized VM lab and take snapshots before applying changes. Do not apply the gateway firewall to the Windows host or an unrelated server.

## 1. Network and VM prerequisites

Use VMware Workstation with VMnet8 NAT (192.168.199.0/24, gateway 192.168.199.2), VMnet2 (192.168.10.0/24) and VMnet3 (192.168.20.0/24). Disable DHCP and host adapters on VMnet2/3. Create Ubuntu 24.04 VMs for SG and MS, and Kali with one adapter on VMnet2. Refer to the README interface table; verify actual Linux NIC names with `ip -br addr` before applying YAML. The SG WAN uses DHCP, so its address may differ. Kali uses 192.168.10.10/24, gateway 192.168.10.1 and working DNS.

## 2. Security Gateway

Install compatible versions of nftables, conntrack, tcpdump, OpenSSH, Suricata with NFQUEUE support, suricata-update, Node Exporter and Alloy from their trusted package sources. The recorded Suricata version is 8.0.8. The repository does not include installation packages or the downloaded Emerging Threats ruleset.

| Repository path under `configs/security-gateway/` | Destination on SG |
|---|---|
| `netplan/*.yaml` | `/etc/netplan/` (review cloud-init and existing files first) |
| `sysctl/99-lab-router.conf` | `/etc/sysctl.d/99-lab-router.conf` |
| `nftables.conf` | `/etc/nftables.conf` |
| `suricata/*` | `/etc/suricata/` |
| `alloy/config.alloy` | `/etc/alloy/config.alloy` |
| `systemd/suricata.service.d/*.conf` | `/etc/systemd/system/suricata.service.d/` |

Use the VM console to change network and firewall settings. Validate netplan with `sudo netplan generate` and apply only after verifying interfaces and backing up the original files. Use `sudo sysctl --system` to load forwarding. The nftables file contains `flush ruleset`: this is intended for the dedicated SG and would remove unrelated rules on another host. Validate it with `sudo nft -c -f /etc/nftables.conf` before loading it.

Download the ET rules with the locally installed `suricata-update` and verify that `/var/lib/suricata/rules/suricata.rules` exists. `drop.conf` contains SID 2025772. Confirm the generated rule still starts with `drop http`; rule availability and counts can change with upstream updates. Verify local rules and configuration with `sudo suricata -T -c /etc/suricata/suricata.yaml --set stream.inline=yes`. After installing the service overrides, run `sudo systemctl daemon-reload` and enable/start the necessary services. Make sure Suricata is initialized and queue 0 is registered before enabling traffic through the final NFQUEUE firewall configuration. Queue rules are fail-closed; a stopped IPS may interrupt the test path. Verify `sudo suricatasc -c capture-mode` returns NFQ and `sudo cat /proc/net/netfilter/nfnetlink_queue` shows queue 0. Check file permissions so Alloy can read EVE logs (including rotated logs); validate with its service logs. The original service uses the `suricata` user/group. Enable the SSH socket or service as appropriate; Ubuntu may use socket activation.

## 3. Monitoring Server

Install Nginx, Docker Engine/Compose, OpenSSH and Node Exporter. Configure the static MS IP from `netplan/50-cloud-init.yaml` only after checking the active NIC. The Nginx files are selected package configuration, not the complete Nginx installation; retain package-managed includes and the default web root. Copy `monitoring-stack/` to a working directory, then validate and start:

```sh
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
```

The actual Compose file pins the recorded image versions, uses named volumes and `unless-stopped`. A fresh Grafana volume requires initial administrator setup; change the initial password. Prometheus and Loki retain data for seven days in the provided config. Check Loki readiness (it can return 503 while initializing), Nginx HTTP 200, and Grafana `/api/health`. Grafana and Loki bind to the protected IP; Prometheus is Docker-internal. Loki has no authentication in this lab; do not expose it to the public Internet.

## 4. Grafana restoration

Data sources are provisioned with the original UIDs `prometheus` and `loki`. The dashboard is a Grafana 13.4.0 **dashboard.grafana.app/v2** resource export; preserve this format and use a compatible Grafana import/provisioning method. Server-managed metadata was removed from the public copy; the dashboard spec was retained. Import/restore has not been executed in this packaging environment.

Create the Discord contact point named `Security Alerts Discord`, using your own webhook privately. The provided example YAML contains a placeholder; never apply it unchanged or commit a real webhook. Use the exported `alert-rules.yaml` as the file-provisioning definition or recreate the five rules in the UI. Do not provision duplicate rules over an existing instance. Check the resulting data-source UIDs, notification receiver and alert states. Exported rules retain their original UIDs and expressions. A fresh setup needs access to the relevant folder and contact point. If provisioning files, use Grafana's supported provisioning paths and restart/reload as appropriate; the supplied Compose already mounts `./provisioning` read-only.

Windows access (replace WAN IP and username as necessary):

```powershell
ssh -N -L 127.0.0.1:3000:192.168.20.20:3000 hthu@192.168.199.130
```

Open `http://127.0.0.1:3000`. The protected subnet has no direct Windows host adapter.

## 5. Verification

On SG: check forwarding, firewall tables, NFQ mode, loaded rules, and services. On MS: check container status and local health endpoints. From Kali, verify ping/traceroute, ordinary HTTP, outbound HTTPS, and that TCP 22/9100 on MS are denied. Use the benign marker `http://192.168.20.20/?lab-ids-test=1` only inside this lab to confirm a timeout and a corresponding `[Drop]` event, followed by successful ordinary HTTP. Confirm both scrape targets are up, logs arrive in Loki, and Discord receives Firing and Resolved. Repeat after reboot. See the README validation table and evidence index for the observed results.

## 6. Known limitations and configuration review

- The exported `Suricata Telemetry Lost` expression is preserved exactly. Its `absent_over_time(...) or vector(0)` branches can have different labels, yielding distinct alert instances. An optional improvement is to wrap the `absent_over_time` result in `sum(...)` before the `or vector(0)` fallback, keeping the existing static host/service labels. Retest Firing and Resolved if changing it. This correction is proposed, not tested in this package.
- `High Disk Usage` has an empty `service` label in the actual export. Optionally set it to `storage` and retest. RAM/disk threshold firing was not documented.
- Full ruleset, persistent volumes, raw logs, package repository definitions, installed binaries and VM disk images are not included. No real webhook, SSH keys or passwords are needed in the public repository. Local usernames, internal IPv4 addresses and lab event IDs remain intentionally visible in evidence.
- Firewall validation is limited to the tested IPv4 paths. No high-availability, performance benchmark, or full production security assessment was performed.
