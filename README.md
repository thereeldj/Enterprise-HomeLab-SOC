# Enterprise-HomeLab-SOC
Segmented multi-VLAN Zero Trust homelab &amp; SOC built on Proxmox, pfSense, NetBox IPAM, NetAlertX, Pi-hole, Wazuh SIEM, and Home Assistant.                                         

Features automated Layer 2 asset discovery, programmatic firewall kill switches, and Wazuh Active Response quarantine mapped to the NIST CSF.


Zone / VLAN
Subnet CIDR
Description & Key Network Hosts
Management / Main LAN (VLAN 10)
10.10.10.0/24
pfSense (10.10.10.1), Debian Docker Host Boston (10.10.10.210: NetBox, NetAlertX, Pi-hole, Portainer, Termix), Wazuh SIEM (10.10.10.15), Home Assistant OS (10.10.10.220), Synology DS220+ (10.10.10.241), Catalyst 9800-CL WLC (10.10.10.16), Cisco Switches/APs (10.10.10.17–19), Netgear Switch (10.10.10.6).
Home Network (VLAN 20)
10.10.20.0/24
Trusted household workstations, primary mobile devices, and private family endpoints. Unrestricted outbound WAN with DNS routed exclusively through Pi-hole.
Enterprise / Cyber Lab (VLAN 30)
10.10.30.0/24
Isolated testing zone hosting Active Directory lab environments, Windows target boxes, and Kali Linux penetration host (10.10.10.215 / lab range). Zero ingress allowed into other internal VLANs.
Work (VLAN 40)
10.10.40.0/24
Corporate workstations, enterprise VPN-connected appliances, and client laptops isolated from all personal and smart-home broadcast traffic.
IoT & Quarantine (VLAN 50 & 55)
10.10.50.0/2410.10.55.0/24
Segregated smart-home endpoints (VLAN 50) and untrusted/quarantined devices (VLAN 55). Blocked from inter-VLAN routing, restricted internet access via pfSense rule sets.
Remote Access VPN (WireGuard)
10.10.60.0/2410.100.0.0/24
Secure administrative tunnels termination on pfSense. Out-of-band management traffic routed with DNS resolution enforced through Pi-hole (10.10.10.210).

Tech Stack & Integrations
Virtualization & Infrastructure: Proxmox VE bare-metal hypervisor cluster hosting virtual appliances and LXC containers; Debian Linux server (Docker Engine + Docker Compose runtime); Synology DS220+ NAS providing automated SMB/NFS snapshots and off-site replication.
Routing, Switching & Wireless: pfSense firewall and core router; Cisco Catalyst enterprise layer-3 switching; Cisco Catalyst 9800-CL Wireless Controller orchestrating Cisco C9105AXW-B access points; WireGuard cryptographic VPN gateways.
IPAM & Asset Discovery: NetBox v4.7 authoritative source of truth deployed as a 5-container architecture (Core Web/API, Celery Worker, PostgreSQL 16 database, Valkey/Redis cache and queuing instances). NetAlertX real-time discovery engine running multi-VLAN promiscuous ARP sweeps over host interfaces (ens18, ens19, ens20), SNMP ARP polling against pfSense, and bi-directional Pi-hole API synchronization.
DNS Filtering & Sinkholing: Pi-hole instance (10.10.10.210:8666) enforcing custom client group filtering, ad/tracker sinkholing, conditional local reverse lookups (.lab.local), and scheduled weekly gravity database updates.
SIEM & Automated Containment: Wazuh SIEM (Manager, Indexer, and Dashboard) ingesting pfSense firewall states and audit logs via syslog over UDP 514, endpoint telemetry via lightweight Wazuh Agents, and File Integrity Monitoring (FIM). Integrates custom Active Response scripts interacting with pfSense-pkg-API to enact real-time threat containment.
Control Plane & Presence Automation: Home Assistant OS (10.10.10.220:8123) executing an embedded Mosquitto MQTT broker ingesting 438+ device sensors from NetAlertX. Orchestrates hass-pfsense integrations (switch.pfsense_filter_rule_* coupled with pfsense.kill_states) for manual dashboard-driven or automated scheduled !RFC1918 WAN kill switches.
End-to-End Detection & Containment Workflow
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

Authoritative Source of Truth (NetBox): Every physical interface, VLAN trunk, IP prefix, VM assignment, and MAC-to-IP reservation is programmatically maintained within NetBox v4.7.
Continuous Layer 2/3 Discovery (NetAlertX + SNMP + Pi-hole): NetAlertX conducts multi-interface ARP sweeps every 5 minutes across subnets, enriches discovered MAC identifiers via Pi-hole DHCP leases and pfSense SNMP OID .1.3.6.1.2.1.4.22.1.2, and triggers alerts upon unexpected IP conflicts or unmapped MAC addresses.
Presence Telemetry & Programmatic Kill Switches (Home Assistant): NetAlertX publishes state changes to Mosquitto MQTT via on_notification. Security administrators utilize custom Mushroom and Tile dashboard components to toggle hass-pfsense rules, invoking pfsense.kill_states to terminate established WAN state tables immediately while preserving local LAN routing for forensics.
SIEM Correlation & Active Response Quarantine (Wazuh): Ingress and egress firewall logs stream from pfSense to Wazuh Manager over UDP 514. When detection rules flag malicious activity (e.g., authentication brute force, internal scanning, or unauthorized C2 beaconing), Wazuh Active Response initiates a webhook execution against pfSense-pkg-API, appending the target host IP to the Wazuh_Quarantine firewall alias and committing full forensic trails to alerts.log and active-responses.log.
NIST Cybersecurity Framework (CSF) Alignment
NIST CSF Function
Implementation within Lab Architecture
Govern (GV)
Documented IPAM allocation schemes in NetBox; established Zero Trust network boundaries; mandatory MFA and WireGuard encryption for out-of-band administration; clear separation of detonation and production workloads.
Identify (ID)
Authoritative asset catalog in NetBox IPAM/DCIM; real-time Layer 2 inventory mapping via NetAlertX continuous scanning; host operating system and software vulnerability enumeration through Wazuh agents.
Protect (PR)
Strict 802.1Q VLAN separation; pfSense stateful egress filtering; programmatic !RFC1918 WAN drop rules; DNS-layer domain sinkholing via Pi-hole; principle of least privilege enforced across Docker UID:GID runtimes.
Detect (DE)
Centralized pfSense syslog aggregation into Wazuh SIEM; endpoint File Integrity Monitoring (FIM Rule 550); real-time SSH brute-force detection patterns (Rules 5712/5720); NetAlertX rogue MAC notifications.
Respond (RS)
Wazuh Active Response automated firewall ban triggers via pfSense-pkg-API; Home Assistant one-tap isolation switches to sever active WAN states on compromised endpoints; forensic audit trail generation.
Recover (RC)
Automated hypervisor snapshots via Proxmox VE; immutable system state backups to Synology DS220+; standardized GitOps repository recovery procedures; documented playbooks for clean-state image restoration.

Validation & Purple-Team Labs Executed
MAC Spoofing & Static IP Hijacking: Generated spoofed Layer 2 packets and duplicate IP assignments from a Kali Linux VM into the primary subnet. NetAlertX identified the ARP conflict within its sweep cycle, flagging an unknown MAC mapping to an authoritative NetBox IP and issuing an MQTT alert payload.
DNS Exfiltration & C2 Tunneling Simulation: Executed multi-stage DNS exfiltration utilities from the cyber lab subnet attempting outbound queries via custom domains. Pi-hole DNS sinkhole dropped queries referencing unapproved threat lists, while Wazuh correlated anomalous request frequency from Pi-hole audit logs.
Automated Active Response via SSH Brute-Force: Ran high-frequency authentication spraying via Hydra against an internal Debian host. Wazuh agent telemetry captured sequential failures, matched Rule 5712/5720 thresholds, and initiated the Active Response Python script. The endpoint was placed in the Wazuh_Quarantine pfSense firewall alias within 1.4 seconds, dropping active TCP sessions.
Recommended GitHub Repository Structure
t
enterprise-homelab-soc/
├── README.md
├── architecture/
│   ├── network-diagram.png
│   └── data-flow.md
├── configs/
│   ├── docker-compose/
│   │   ├── docker-compose.netbox.yml
│   │   └── docker-compose.netalertx.yml
│   ├── wazuh/
│   │   ├── local_rules.xml
│   │   └── ossec.conf
│   └── pfsense/
│       └── aliases-and-rules.xml
├── automation/
│   ├── pfsense_quarantine.py
│   └── homeassistant_automations.yaml
├── playbooks/
│   ├── incident-response.md
│   └── nist-csf-mapping.md
└── labs/
├── 01-mac-spoofing-test.md
├── 02-dns-exfil-c2.md
└── 03-wazuh-active-response.md


## Pre-Publish Sanitization Checklist

* Audit all committed configuration files, compose files, and scripts to replace sensitive fields (`SECRET_KEY`, `API_TOKEN_PEPPER_1`, `POSTGRES_PASSWORD`, pfSense REST API tokens, MQTT broker passwords, and WireGuard private keys) with `<REDACTED>` or clean `.env.example` templates.
* Verify no real public IP addresses, WAN gateway allocations, public VPS IPs, or personal domain names are embedded; replace all external endpoints with standard RFC 5737 documentation ranges (`203.0.113.10`) and example hostnames (`lab.example.com`).
* Sanitize all screenshots and YAML configuration snippets to obscure personal hardware serial numbers, personal device hostnames, user accounts, and home identifiers.
* Preserve internal private `10.10.x.x` RFC 1918 addressing unaltered across markdown documentation and architecture charts to ensure architectural integrity and technical reproducibility.

## Screenshots to Capture & Embed

* **NetBox IPAM Overview:** Prefix hierarchy table showing VLAN 10 through VLAN 60 and authoritative IP assignment listings.
* **NetAlertX Discovered Devices:** Live asset table highlighting ARP-discovered nodes, vendor mappings, and interface tags (`ens18`, `ens19`, `ens20`).
* **Home Assistant SOC Dashboard:** Operational control view displaying Mushroom card toggles for pfSense filter rules and emergency state-killing automations.
* **Wazuh Security Dashboard:** Real-time event telemetry stream highlighting SSH brute-force alert visualizations and triggered Active Response execution entries.
* **pfSense Firewall Configuration:** Rules list verifying the `Wazuh_Quarantine` alias positioning at the top of the ingress rule stack.

