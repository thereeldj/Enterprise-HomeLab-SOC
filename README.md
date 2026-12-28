# Enterprise Homelab SOC & Network Operations Lab

A segmented, multi-VLAN Zero Trust network engineering and Security Operations Center (SOC) lab built on **Proxmox VE**, **pfSense**, **NetBox IPAM**, **NetAlertX**, **Pi-hole**, **Wazuh SIEM**, and **Home Assistant**. Designed to provide authoritative asset inventory, real-time Layer 2 anomaly detection, programmatic firewall kill switches, and automated incident quarantine aligned with the **NIST Cybersecurity Framework (CSF)**.

---

## Core Architecture & Trust Zones

The environment enforces strict network segmentation using 802.1Q tagged VLANs routed through a virtualized pfSense firewall.

| Zone / VLAN | Subnet CIDR | Description & Key Hosts |
| :--- | :--- | :--- |
| **Management / Main LAN (VLAN 10)** | `10.10.10.0/24` | pfSense (`10.10.10.1`), Debian Docker Host `Boston` (`10.10.10.210`: NetBox, NetAlertX, Pi-hole, Portainer, Termix), Wazuh SIEM (`10.10.10.15`), Home Assistant OS (`10.10.10.220`), Synology DS220+ (`10.10.10.241`), Catalyst 9800-CL WLC (`10.10.10.16`), Cisco Switches/APs (`10.10.10.17–19`) |
| **Home Network (VLAN 20)** | `10.10.20.0/24` | Trusted household endpoints with DNS routed through Pi-hole |
| **Enterprise / Cyber Lab (VLAN 30)** | `10.10.30.0/24` | Isolated testing zone hosting Active Directory lab environments, target VMs, and Kali Linux |
| **Work (VLAN 40)** | `10.10.40.0/24` | Isolated corporate workstations separated from personal and IoT broadcast traffic |
| **IoT & Quarantine (VLAN 50 & 55)** | `10.10.50.0/24`, `10.10.55.0/24` | Segregated smart-home and untrusted devices with restricted inter-VLAN routing |
| **Remote Access VPN (WireGuard)** | `10.10.60.0/24`, `10.100.0.0/24` | Encrypted administrative tunnels terminating on pfSense with DNS enforced via Pi-hole (`10.10.10.210`) |

---

## Tech Stack & Integrations

- **Virtualization & Storage:** Proxmox VE hypervisor, Debian Linux (Docker Engine + Docker Compose), Synology DS220+ NAS
- **Routing, Switching & Wireless:** pfSense firewall/router, Cisco Catalyst switching & 9800-CL WLC, Cisco C9105AXW-B APs, WireGuard VPN
- **IPAM & Asset Discovery:** NetBox v4.7 (5-container stack: Web/API, Celery Worker, PostgreSQL, Valkey/Redis queue & cache) paired with NetAlertX (multi-VLAN ARP sweeps, pfSense SNMP polling, Pi-hole API sync)
- **DNS Filtering & Sinkholing:** Pi-hole (`10.10.10.210:8666`) with client group profiles and automated weekly gravity updates
- **SIEM & Automated Containment:** Wazuh SIEM ingesting pfSense syslog (UDP 514), endpoint telemetry, and File Integrity Monitoring (FIM), triggering custom Active Response scripts via `pfSense-pkg-API`
- **Control Plane & Automation:** Home Assistant OS (`10.10.10.220:8123`) running Mosquitto MQTT (438+ NetAlertX sensor entities) and `hass-pfsense` (`switch.pfsense_filter_rule_*` + `pfsense.kill_states`) for one-tap and scheduled `!RFC1918` WAN kill switches

---

## End-to-End Detection & Containment Workflow

```text
[NetBox IPAM] <--- Source of Truth
      │
      ▼
[Continuous Discovery] ---> (NetAlertX + pfSense SNMP + Pi-hole)
      │
      ▼
[Presence & Admin Controls] ---> (Home Assistant MQTT + hass-pfsense)
      │
      ▼
[Correlation & Active Defense] ---> (pfSense Syslog -> Wazuh SIEM -> pfSense API)
