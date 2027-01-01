# SOC Lab Infrastructure

A segmented home SOC lab on Proxmox VE: pfSense, VLANs, firewall policy, and the VMs every later project runs on (SIEM, IDS, vulnerability scanning, incident response, attack simulation).

This is Project 1, the network and the core VMs. Each later tool gets its own repo.

The lab started in VirtualBox on a Windows PC and moved to a dedicated server in November 2026: a Dell OptiPlex 5060 (i5-8500, 16 GB RAM, 512 GB NVMe) running Proxmox VE. Zones, IPs and VM roles stayed the same. [`docs/06-proxmox-migration.md`](docs/06-proxmox-migration.md) covers what the move broke and how each problem was tracked down and fixed. In January 2027 I tested whether the zones were still isolated after the move, found five gaps, and closed them: [`docs/07-segmentation-review.md`](docs/07-segmentation-review.md).

## Overview

pfSense sits in the middle and enforces policy between four zones:

- **Attacker** (Kali): can reach the three target zones, but not the management network or my home network. Used to generate real attack traffic.
- **Victims** (Ubuntu Server): a typical modern endpoint target.
- **Legacy** (Metasploitable2): too old to tag VLANs, so it gets its own dedicated NIC instead.
- **Windows** (Windows 11): also on a dedicated NIC, but for a different reason. The emulated NIC driver has no VLAN ID field.

In the original build, remote admin access went through a WireGuard tunnel instead of exposing the pfSense web GUI. That tunnel still has to be rebuilt on Proxmox.

![Proxmox VM list](screenshots/proxmox-vm-list.png)

## Status

| Component | Status | Evidence |
|---|---|---|
| pfSense gateway and interfaces | Working | [pfsense-dashboard.png](screenshots/pfsense-dashboard.png) |
| VLAN segmentation (Victims, Attacker) | Working | [tcpdump-vlan-capture.png](screenshots/tcpdump-vlan-capture.png) shows 802.1Q tags on the trunk |
| Zone isolation after the migration | Reviewed, fixed and tested, January 2027 | [`docs/07-segmentation-review.md`](docs/07-segmentation-review.md) |
| Attack detected and blocked across zones | Working | [segmentation-attack-test-detected-and-blocked.png](screenshots/segmentation-attack-test-detected-and-blocked.png) |
| Firewall rules | Current list | [`configs/firewall-rules-summary.md`](configs/firewall-rules-summary.md) |
| WireGuard VPN for the laptop | Worked in the original build, to be rebuilt on Proxmox | [wireguard-status.png](screenshots/wireguard-status.png) |
| Kali, Ubuntu, Metasploitable2, Windows 11 | Working, survive reboot | [full-connectivity-sweep.png](screenshots/full-connectivity-sweep.png) |
| Windows 11 RDP | Working | [rdp-session.png](screenshots/rdp-session.png) |
| Full cold-boot connectivity test | Passed | [`docs/03-testing.md`](docs/03-testing.md) |
| Port mirror for the Suricata sensor | Working on Proxmox | [suricata-mirror-capture-success.png](screenshots/suricata-mirror-capture-success.png) |
| Automation scripts | In [`scripts/`](scripts) | |

## Network Architecture

![Network Topology](diagrams/network-topology.png)

The diagram shows the original VirtualBox build. The zones and subnets are the same today; the table has the current interfaces.

| Zone | pfSense Interface | Port | Subnet | Gateway | Tagged |
|---|---|---|---|---|---|
| Management | LAN | vtnet1 (native) | 10.10.10.0/24 | 10.10.10.1 | No |
| Victims | VICTIMS | vtnet1.20 | 10.10.20.0/24 | 10.10.20.1 | Yes |
| Attacker | ATTACKER | vtnet1.30 | 10.10.30.0/24 | 10.10.30.1 | Yes |
| Legacy | LEGACY | vtnet2 | 10.10.40.0/24 | 10.10.40.1 | No |
| Windows | WIN | vtnet3 | 10.10.50.0/24 | 10.10.50.1 | No |
| Azure tunnel | AZURESOC | tun_wg1 | 10.99.0.0/30 | 10.99.0.2 | N/A |

Kali and Ubuntu tag their own traffic (802.1Q) and share one trunked network. Metasploitable2 can't run VLAN tooling (Ubuntu 8.04, dead package repos), and Windows 11's emulated NIC driver has no VLAN ID field. Both get dedicated, untagged networks wired to their own pfSense interface. The reasoning is in [ADR-008](docs/adr/008-legacy-and-windows-zones-for-non-taggable-hosts.md).

## VMs

| VM | OS | Zone | IP | Setup |
|---|---|---|---|---|
| pfSense-Gateway | pfSense CE 2.8.1 | all zones | | [guide](docs/01-hypervisor-setup.md) |
| Kali-Attacker | Kali Linux | Attacker | 10.10.30.10 | [guide](docs/04-installation/kali-attacker.md) |
| Ubuntu-Victim | Ubuntu Server LTS | Victims | 10.10.20.10 | [guide](docs/04-installation/ubuntu-victim.md) |
| Metasploitable2-Victim | Metasploitable2 | Legacy | 10.10.40.10 | [guide](docs/04-installation/metasploitable2-victim.md) |
| Win11-Victim | Windows 11 Pro | Windows | 10.10.50.10 | [guide](docs/04-installation/windows11-victim.md) |

## Docs

- [`docs/00-glossary-and-tools.md`](docs/00-glossary-and-tools.md): tools, protocols, and terms used in this build
- [`docs/02-network-design.md`](docs/02-network-design.md): architecture and firewall policy
- [`docs/03-testing.md`](docs/03-testing.md): connectivity and isolation tests, with results
- [`docs/04-installation/`](docs/04-installation): per-VM build steps
- [`docs/adr/`](docs/adr): architecture decision records
- [`docs/05-lessons-learned.md`](docs/05-lessons-learned.md): troubleshooting notes worth keeping
- [`docs/06-proxmox-migration.md`](docs/06-proxmox-migration.md): moving the whole lab from VirtualBox to Proxmox VE
- [`docs/07-segmentation-review.md`](docs/07-segmentation-review.md): checking zone isolation after the move, with the problems, fixes, tools and proof
- [`scripts/`](scripts): automation to reproduce the network setup
- [`configs/`](configs): firewall rule reference and pfSense config export instructions

## Credentials

Not in this repo. Real values live in a local, gitignored `credentials.local.md`. Every doc here uses placeholders.

## Stack

Proxmox VE (current host) · VirtualBox (original build) · pfSense CE · Kali Linux · Ubuntu Server · Metasploitable2 · Windows 11 · WireGuard

## Built on this lab

- Project 2: [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh), Wazuh SIEM with custom detection and automated response
- Project 3: [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata), Suricata network IDS feeding Wazuh
- Project 4, in progress: [azure-hybrid-soc](https://github.com/sonmez-ozan/azure-hybrid-soc), an Azure VM reporting to the same Wazuh server over a WireGuard tunnel
- Next: identity, DevSecOps, vulnerability management, and attack simulation with incident response
