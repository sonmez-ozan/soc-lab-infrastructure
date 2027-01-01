# Firewall Rules Summary

Current pfSense rules for each lab zone, as of January 1, 2027. The reasoning is in [`docs/02-network-design.md`](../docs/02-network-design.md), and the review that led to these rules is in [`docs/07-segmentation-review.md`](../docs/07-segmentation-review.md).

Rules are listed in the order pfSense checks them. The first match wins, and anything not listed is denied by default.

## Aliases and built-in names

| Name | Value |
|---|---|
| `Attacker_Net` | 10.10.30.0/24 |
| `Victims_Net` | 10.10.20.0/24 |
| `Management_Net` | 10.10.10.0/24 |
| LAN subnets | The management network, 10.10.10.0/24 |
| WAN subnets | The home network that pfSense is connected to |
| This Firewall (self) | Every address pfSense itself has |

## ATTACKER

| # | Action | Protocol | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 1 | Block | TCP | This Firewall | 80 | pfSense login page |
| 2 | Block | TCP | This Firewall | 443 | pfSense login page |
| 3 | Block | Any | WAN subnets | Any | Home network |
| 4 | Pass | TCP | 10.10.10.10 | 1514-1515 | Wazuh agent to manager |
| 5 | Block | Any | LAN subnets | Any | Management network |
| 6 | Pass | UDP | Any | 53 | DNS |
| 7 | Pass | TCP | Any | 80 | Package installs |
| 8 | Pass | TCP | Any | 443 | Package installs |
| 9 | Pass | Any | 10.10.50.0/24 | Any | Attacker to Windows |
| 10 | Pass | Any | 10.10.40.0/24 | Any | Attacker to Legacy |
| 11 | Pass | Any | `Victims_Net` | Any | Attacker to Victims |

## VICTIMS

| # | Action | Protocol | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 1 | Block | TCP | This Firewall | 80 | pfSense login page |
| 2 | Block | TCP | This Firewall | 443 | pfSense login page |
| 3 | Block | Any | WAN subnets | Any | Home network |
| 4 | Pass | TCP | 10.10.10.10 | 1514-1515 | Wazuh agent to manager |
| 5 | Block | Any | LAN subnets | Any | Management network |
| 6 | Pass | TCP | Any | 80 | Package installs |
| 7 | Pass | UDP | Any | 53 | DNS |
| 8 | Pass | TCP | Any | 443 | Package installs |

## WIN

| # | Action | Protocol | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 1 | Block | TCP | This Firewall | 80 | pfSense login page |
| 2 | Block | TCP | This Firewall | 443 | pfSense login page |
| 3 | Block | Any | WAN subnets | Any | Home network |
| 4 | Pass | TCP | 10.10.10.10 | 1514-1515 | Wazuh agent to manager |
| 5 | Block | Any | LAN subnets | Any | Management network |
| 6 | Pass | TCP | Any | 443 | Updates |
| 7 | Pass | TCP | Any | 80 | Updates |
| 8 | Pass | UDP | Any | 53 | DNS |
| 9 | Pass | Any | VICTIMS subnets | Any | Windows to Victims |

## LEGACY

| # | Action | Protocol | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 1 | Pass | Any | VICTIMS subnets | Any | Legacy to Victims |

## AZURESOC

| # | Action | Protocol | Destination | Port | Purpose |
|---|---|---|---|---|---|
| 1 | Pass | ICMP echo | AZURESOC address | n/a | Tunnel test |
| 2 | Pass | TCP | 10.10.10.10 | 1514-1515 | Wazuh agent on the Azure VM |

The source for AZURESOC is the Azure VM's tunnel address, 10.99.0.1. For every other zone it is the zone's own subnet.
