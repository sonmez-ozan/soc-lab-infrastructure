# SOC Lab Infrastructure

A segmented home SOC lab on Proxmox VE: pfSense, VLANs, firewall policy, and the VMs every later project runs on (SIEM, IDS, vulnerability scanning, incident response, attack simulation).

This is Project 1, the network and the core VMs. Each later tool gets its own repo.

The lab started in VirtualBox on a Windows PC and moved to a dedicated server in November 2026: a Dell OptiPlex 5060 (i5-8500, 16 GB RAM, 512 GB NVMe) running Proxmox VE. Zones, IPs and VM roles stayed the same. [`docs/06-proxmox-migration.md`](docs/06-proxmox-migration.md) covers what the move broke and how each problem was tracked down and fixed.

## Overview

pfSense sits in the middle and enforces policy between four zones:

- **Attacker** (Kali): can reach the other zones, used to generate real attack traffic.
- **Victims** (Ubuntu Server): a typical modern endpoint target.
- **Legacy** (Metasploitable2): too old to tag VLANs, so it gets its own dedicated NIC instead.
- **Windows** (Windows 11): also on a dedicated NIC, but for a different reason. The emulated NIC driver has no VLAN ID field.

Remote admin access goes through a WireGuard tunnel instead of exposing the pfSense web GUI.

![Proxmox VM list](screenshots/proxmox-vm-list.png)

## Status

| Component | Status | Evidence |
|---|---|---|
| pfSense gateway and interfaces | Working | [pfsense-dashboard.png](screenshots/pfsense-dashboard.png) |
| VLAN segmentation (Victims, Attacker) | Working | [tcpdump-vlan-capture.png](screenshots/tcpdump-vlan-capture.png) shows 802.1Q tags on the trunk |
| Firewall aliases and inter-zone policy | Tested | [firewall-rules-attacker.png](screenshots/firewall-rules-attacker.png), results in [`docs/03-testing.md`](docs/03-testing.md) |
| WireGuard VPN | Working | [wireguard-status.png](screenshots/wireguard-status.png) |
| Kali, Ubuntu, Metasploitable2, Windows 11 | Working, survive reboot | [full-connectivity-sweep.png](screenshots/full-connectivity-sweep.png) |
| Windows 11 RDP | Working | [rdp-session.png](screenshots/rdp-session.png) |
| Full cold-boot connectivity test | Passed | [`docs/03-testing.md`](docs/03-testing.md) |
| Port mirror for the Suricata sensor | Working on Proxmox | [suricata-mirror-capture-success.png](screenshots/suricata-mirror-capture-success.png) |
| Automation scripts | In [`scripts/`](scripts) | |

## Network Architecture

![Network Topology](diagrams/network-topology.png)

| Zone | pfSense Interface | Port | Subnet | Gateway | Tagged |
|---|---|---|---|---|---|
| Management | LAN | em1 (native) | 10.10.10.0/24 | 10.10.10.1 | No |
| Host Access | HOSTACCESS | em2 (host-only) | 192.168.56.0/24 | 192.168.56.10 | N/A |
| WireGuard | WIREGUARDNET | tun_wg0 | 10.10.99.0/24 | 10.10.99.1 | N/A |
| Victims | VICTIMS | em1.20 | 10.10.20.0/24 | 10.10.20.1 | Yes |
| Attacker | ATTACKER | em1.30 | 10.10.30.0/24 | 10.10.30.1 | Yes |
| Legacy | LEGACY | em3 | 10.10.40.0/24 | 10.10.40.1 | No |
| Windows | WIN | em4 | 10.10.50.0/24 | 10.10.50.1 | No |

Kali and Ubuntu tag their own traffic (802.1Q) and share one trunked network. Metasploitable2 can't run VLAN tooling (Ubuntu 8.04, dead package repos), and Windows 11's emulated NIC driver has no VLAN ID field. Both get dedicated, untagged networks wired to their own pfSense interface. The reasoning is in [ADR-008](docs/adr/008-legacy-and-windows-zones-for-non-taggable-hosts.md).

## VMs

| VM | OS | Zone | IP | Setup |
|---|---|---|---|---|
| pfSense-Gateway | pfSense CE 2.8.1 | all zones | | [guide](docs/01-hypervisor-setup.md) |
| Kali-Attacker | Kali Linux | Attacker | 10.10.30.10 | [guide](docs/04-installation/kali-attacker.md) |
| Ubuntu-Victim | Ubuntu Server LTS | Victims | 10.10.20.10 | [guide](docs/04-installation/ubuntu-victim.md) |
| Metasploitable2-Victim | Metasploitable2 | Legacy | 10.10.40.10 | [guide](docs/04-installation/metasploitable2-victim.md) |
| Win11-Victim | Windows 11 Pro | Windows | 10.10.50.100 | [guide](docs/04-installation/windows11-victim.md) |

## Docs

- [`docs/00-glossary-and-tools.md`](docs/00-glossary-and-tools.md): tools, protocols, and terms used in this build
- [`docs/02-network-design.md`](docs/02-network-design.md): architecture and firewall policy
- [`docs/03-testing.md`](docs/03-testing.md): connectivity and isolation tests, with results
- [`docs/04-installation/`](docs/04-installation): per-VM build steps
- [`docs/adr/`](docs/adr): architecture decision records
- [`docs/05-lessons-learned.md`](docs/05-lessons-learned.md): troubleshooting notes worth keeping
- [`docs/06-proxmox-migration.md`](docs/06-proxmox-migration.md): moving the whole lab from VirtualBox to Proxmox VE
- [`scripts/`](scripts): automation to reproduce the network setup
- [`configs/`](configs): firewall rule reference and pfSense config export instructions

## Credentials

Not in this repo. Real values live in a local, gitignored `credentials.local.md`. Every doc here uses placeholders.

## Stack

Proxmox VE (current host) · VirtualBox (original build) · pfSense CE · Kali Linux · Ubuntu Server · Metasploitable2 · Windows 11 · WireGuard

## Built on this lab

- Project 2: [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh), Wazuh SIEM with custom detection and automated response
- Project 3: [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata), Suricata network IDS feeding Wazuh
- Next: Azure Hybrid SOC, then identity, DevSecOps, vulnerability management, and attack simulation with incident response
