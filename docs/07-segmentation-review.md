# Segmentation Review

On January 1, 2027 I checked whether the lab zones were still isolated after the move from VirtualBox to Proxmox. They were not. The lab was working and its agents were reporting, but the attacker and victim machines could open the SIEM dashboard, and lab machines could reach my home router.

This page covers the five problems I found, why each fix was chosen, and the test that proves it works.

## Result

| # | Problem | Fix | Proof |
|---|---|---|---|
| 1 | A leftover rule gave the Windows zone access to everything | Replaced with rules for what Windows needs | Agent port open, dashboard blocked |
| 2 | Victims and Attacker rules allowed the management network | Only the Wazuh agent ports are allowed, the rest is blocked | Dashboard request times out |
| 3 | Kali and Ubuntu also had an address inside the management network | Removed the extra address on both | One address each, dashboard blocked |
| 4 | The Suricata capture interface had an address | Capture interface now has none | Interface up, services running |
| 5 | Lab zones could reach the home router and the pfSense login page | Blocked in all three zones | Requests time out, internet still works |

After the fixes, a simulated attack from Kali was still detected by Suricata and blocked by Wazuh.

## Tools used

| Tool | What it is for | Why I used it here |
|---|---|---|
| pfSense firewall rules | Decide which zone can talk to which | All traffic between zones should pass through here, so this is where isolation is enforced |
| pfSense DHCP leases | Lists which machine received which address | Showed Kali and Ubuntu holding management addresses, which the rules page cannot show |
| Proxmox console | Screen and keyboard access to a VM | Still works when a VM's network settings are wrong, so a mistake does not lock me out |
| netplan | Network settings on Ubuntu Server | Ubuntu-Victim and the Suricata sensor are configured with it |
| nmcli (NetworkManager) | Network settings on Kali | It was the service requesting the extra address |
| `ip addr` | Shows interfaces and addresses | Confirms how many networks a machine is really on |
| `curl` | Sends a web request | Shows if a page is reachable: 200 or 302 means it answered, 000 means no answer |
| `nc` | Tests a single TCP port | Confirms the agent port stays open after the blocks |
| Test-NetConnection | The same port test on Windows | Built into PowerShell, nothing to install |
| `sshpass` | Gives SSH a password without typing it | Repeats wrong logins to simulate a brute force attack |
| Suricata | Network intrusion detection | Shows whether the attack is visible on the network |
| Wazuh | SIEM: collects logs, alerts, responds | Shows whether the attack is detected on the host and blocked |
| `iptables` | Linux host firewall | Shows the block that Wazuh added on Ubuntu |

## 1. A leftover rule opened the Windows zone

**Problem.** The WIN tab had one rule, "Allow VPN traffic to lab", from any source to any destination. I wrote it for my laptop VPN in the old build. pfSense saves rules against an interface ID (`opt2`), not a name. After the migration WIN became `opt2` and took over the VPN's rule.

**Fix.** I limited that rule to Windows to Victims, which is the access the design calls for, and renamed it. Then I added the Wazuh agent ports, the blocks described below, and outbound DNS, HTTP and HTTPS for updates.

**Mistake along the way.** I first put the internet rules above the management block. pfSense uses the first rule that matches, and "HTTPS to any" also matches the Wazuh dashboard, so the block below it would never have applied. Moving the block higher fixed it.

![WIN rules before and after](../screenshots/segmentation-win-rules-before-after.png)

## 2. Victims and Attacker could reach management

**Problem.** Both zones allowed web traffic to any address so they could install packages. "Any" includes the Wazuh dashboard. Victims also had a rule allowing the whole management network.

**Why it matters.** The SIEM holds the evidence. If an attacker on a victim machine can reach it, they can go after the logs and alerts that would show what they did.

**Fix.** The same order in all three zones:

1. Allow TCP 1514 and 1515 to the Wazuh manager only. Port 1514 carries agent events and 1515 is for enrollment.
2. Block everything else in the management network.
3. Keep the existing rules below that.

The agents keep working because their ports are allowed before the block.

![VICTIMS rules before and after](../screenshots/segmentation-victims-rules-before-after.png)

![ATTACKER rules before and after](../screenshots/segmentation-attacker-rules-before-after.png)

LEGACY needed no change. Its only rule goes to Victims, so the default deny already covers management and the home network.

## 3. Kali and Ubuntu went around the firewall

**Problem.** Both machines tag their own VLAN traffic, but the untagged side of the same network card was also getting a management address by DHCP. They were directly on the SIEM's network, so that traffic never passed through pfSense and the rules from section 2 could not stop it.

**How I found it.** The pfSense DHCP leases listed both machines on 10.10.10.x. A request to the Wazuh dashboard returned 302 from both, which means it answered.

**Fix.** I turned off addressing on the untagged interface and left the VLAN interface alone.

Ubuntu-Victim, `/etc/netplan/00-installer-config.yaml`:

```yaml
    ens18:
      dhcp4: false
      accept-ra: false
```

Kali:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.method disabled ipv6.method disabled
```

Kali had been getting its DNS server from that same connection, so I set DNS to its own gateway, 10.10.30.1, and rebooted to make sure the settings stay.

![Ubuntu and Kali before and after](../screenshots/segmentation-dual-homed-hosts-before-after.png)

## 4. The Suricata capture interface had an address

**Problem.** The sensor has two interfaces: `ens18` captures traffic and `ens19` is for management. Both had a management address. The netplan file still used the VirtualBox names `enp0s3` and `enp0s8`, so its settings applied to nothing.

**Why it matters.** A capture interface only needs to listen. An address makes it reachable from the traffic it is watching.

**Fix.** A new netplan file with the real interface names:

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      accept-ra: false
      link-local: []
      optional: true
    ens19:
      dhcp4: true
```

![Suricata interfaces before and after](../screenshots/segmentation-suricata-interface-before-after.png)

In the second check, `inactive` is the SSH service. On this Ubuntu version it starts when someone connects, and port 22 was listening. Suricata and the Wazuh agent are both active.

## 5. Lab zones could reach the home network

**Problem.** The same "web to any" rules also allowed my home router and the pfSense login page. An attack lab should not be able to touch either one.

**Fix.** Three blocks at the top of ATTACKER, VICTIMS and WIN: the home network (WAN subnets), and the firewall itself on ports 443 and 80.

**Proof.** I added the rules to ATTACKER first and sent the same request from two machines. Kali timed out and Ubuntu still got the router page, so the rule was what made the difference. After adding it everywhere, all three zones were blocked from the router and still had internet.

![Home network blocked, internet working](../screenshots/segmentation-home-network-blocked.png)

## Attack test after the changes

Blocking traffic can also break detection, so I ran the full chain again. Kali made eight wrong SSH logins to Ubuntu-Victim:

1. Five attempts were refused, then the connection was cut.
2. Suricata raised my custom brute force alert, with the source in Attacker and the target in Victims.
3. Wazuh reached its limit of five failures in 120 seconds and added a block for Kali on Ubuntu's firewall.

![Attack detected and blocked](../screenshots/segmentation-attack-test-detected-and-blocked.png)

## Windows 11 added to Wazuh

With its zone fixed, Windows 11 now has the Wazuh agent (4.14.7, the same version as the manager). The first service start failed with error 2186 and the second one worked. The agent port is open, and the dashboard and pfSense login page are blocked.

![Agents and Windows access](../screenshots/segmentation-windows-agent-and-access.png)

## Test results

| Test | Kali | Ubuntu-Victim | Windows 11 |
|---|---|---|---|
| Wazuh agent port 1514 | Open | Open | Open |
| Wazuh dashboard | Blocked | Blocked | Blocked |
| Home router | Blocked | Blocked | Blocked |
| pfSense login page | Blocked (80 and 443) | Blocked (80) | Blocked (80 and 443) |
| Internet | Works | Works | Works |

The full rule list is in [`configs/firewall-rules-summary.md`](../configs/firewall-rules-summary.md).

## What I learned

- **Working is not the same as isolated.** Nothing was broken, so nothing pointed to the problem. Only testing what should fail showed it.
- **"Any" means everything.** A rule meant for internet access also covers every internal network unless a block sits above it.
- **Firewall rules only apply to traffic that passes the firewall.** Check how many networks each machine is on before trusting the rules.
- **Check every rule after a migration.** Rules follow interface IDs, and IDs can end up on a different zone.

## Known limit and next steps

- Kali and Ubuntu are kept off the management network by their own settings. Their Proxmox network ports still carry it, so someone with root on Kali could add an address back. The next step is to enforce this in Proxmox.
- The laptop VPN still has to be rebuilt after the migration.
