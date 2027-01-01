# Physical Migration: VirtualBox to Proxmox VE

In November 2026, the whole lab (pfSense plus every VM across this repo and
the later projects) was migrated off VirtualBox on a Windows PC onto a
dedicated physical server — a Dell OptiPlex 5060 (i5-8500, 16GB RAM, 512GB
NVMe SSD) running Proxmox VE. The network design, zones, and VM roles
documented elsewhere in this repo didn't change; only the hypervisor and
host hardware did. This doc covers what broke in that move, why, and how
each issue was actually diagnosed rather than guessed at.

![All 7 VMs running under the physical Proxmox host](../screenshots/proxmox-vm-list.png)

## Final VM configuration

| VM | vCPU | RAM | Disk (bus) | NIC (model, bridge) | Zone |
|---|---|---|---|---|---|
| pfSense-Gateway (100) | — | — | — | vtnet0 WAN, vtnet1 LAN/trunk 20;30 (vmbr1), vtnet2 LEGACY (vmbr2), vtnet3 WIN (vmbr3), tun_wg0 WireGuard | all zones |
| Kali-Attacker (101) | 2 (1 socket) | 2048 MiB | VirtIO SCSI | virtio, vmbr1, trunk 30 | Attacker |
| Ubuntu-Victim (102) | 2 | 4096 MiB | VirtIO SCSI | virtio, vmbr1, trunk 20 | Victims |
| Metasploitable2-Victim (103) | 1 (1 socket) | 512 MiB | **IDE** (`ide0`) | virtio, vmbr2, no VLAN | Legacy |
| Win11-Victim (104) | 2 (1 socket) | 4096 MiB | **SATA** (`sata0`) + EFI disk + TPM v2.0 | **e1000**, vmbr3, no VLAN | Windows |
| Wazuh-Manager (105) | 4 | 8192 MiB | VirtIO SCSI | virtio, vmbr1, native/untagged | Management |
| Suricata-Sensor (106) | 2 (1 socket) | 2048 MiB | VirtIO SCSI | net0: virtio, vmbr1, trunk 20;30 (sniffing) / net1: virtio, vmbr1, native (management) | Management + all (mirrored) |

Screenshots of the three VMs with a non-default hardware profile - the whole
point of each one's fix - below.


## How a VM gets from VirtualBox to Proxmox

Each VM's `.vdi`/`.vmdk` disk file was copied to the Proxmox host over
WinSCP into `/root/migration/` (which lives on `local`, Proxmox's directory
storage), then converted into a real Proxmox disk with:

```bash
qm importdisk <vmid> /root/migration/<name>.vdi local-lvm
```

This copies the disk's contents into `local-lvm` (Proxmox's LVM-thin pool),
which is what the VM actually boots from — the original file in
`/root/migration/` becomes a redundant copy at that point and is safe to
delete. A new VM shell (CPU/RAM/NIC config) was built in the Proxmox GUI
first, then the imported disk was attached to it as an "Unused Disk."

## VLAN tagging must be a hypervisor *trunk*, not a hypervisor *tag*

Guests that do their own 802.1Q tagging in-guest (Kali's `eth0.30`, Ubuntu's
`ens18.20`, and pfSense's own LAN NIC, which carries VLANs 20/30 on top of
its native/untagged role) were initially given a hypervisor-level `tag=X` on
the Proxmox NIC. That double-tags the frame and breaks connectivity
("Destination Host Unreachable"). Fix: remove `tag=`, add `trunks=X` (or
`trunks=X;Y` for more than one VLAN) instead:

```bash
qm set <vmid> -net<N> "virtio=<mac>,bridge=vmbr1,firewall=1,trunks=20;30"
```

The semicolon has to be quoted or bash splits it into two commands. A hot
change doesn't take effect either — it needs a full `qm stop` / `qm start`
(not just an in-guest reboot) to recreate the tap interface with the new
VLAN filter rules.

## Guest interface names and configs drift after migration

Ubuntu-Victim's `/etc/netplan/00-installer-config.yaml` matched the dead
VirtualBox MAC address on `enp0s3`, with no VLAN stanza at all — this turned
out to be a pre-existing gap in the original lab design (confirmed against
the original VirtualBox file), not something the migration broke. Rewritten
to match the real Proxmox-assigned interface and add the missing VLAN:

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true
      dhcp6: true
  vlans:
    ens18.20:
      id: 20
      link: ens18
      dhcp4: true
```

**Update, January 2027:** `ens18` no longer takes an address. It gave this machine a
direct path into the management network. See [Segmentation Review](07-segmentation-review.md).

Also had to enable DHCP on pfSense's VICTIMS interface (Services -> DHCP
Server -> VICTIMS), which was disabled by default — the VLAN sub-interface
came up with a link-local IPv6 address only until that was fixed.

**Lesson:** any config file that references a NIC by MAC address or
hardware-specific name (`enp0s3`, `eth0`) needs to be checked after a
hypervisor change, even if the VM boots and looks healthy at first glance.

## Old kernels and VirtIO don't mix: Metasploitable2 needed IDE, not SCSI

Metasploitable2's 2.6.24 kernel booted straight into a busybox initramfs
shell with `ALERT! /dev/mapper/metasploitable-root does not exist` and an
empty `/proc/partitions` — not an LVM activation problem (there was no
`vgscan`/`vgchange` in that minimal environment to even try), but the kernel
never seeing the disk at all. Root cause: the image's initramfs has no
VirtIO SCSI driver. Fixed by switching the controller to plain IDE, which
every kernel this old already supports natively:

```bash
qm stop 103
qm set 103 -delete scsi0
qm set 103 -ide0 local-lvm:vm-103-disk-0
qm set 103 -boot order=ide0
```

![Metasploitable2-Victim's final Hardware tab: disk on ide0, not scsi0](../screenshots/metasploitable2-hardware-tab.png)

## Windows 11 needs matching hardware classes, not VirtIO

Win11-Victim needed: machine type `q35`, BIOS `OVMF (UEFI)`, an EFI disk
with pre-enrolled Microsoft keys, a `tpmstate0` (TPM 2.0), the disk on
**SATA** (not VirtIO/SCSI), and the NIC model set to **e1000** (not VirtIO)
— matching the hardware classes the original VirtualBox VM presented, so
no in-guest driver injection was needed. Booted straight to the desktop on
the first attempt with this configuration. The WIN zone (vmbr3, dedicated
bridge, no VLAN) also needed its own DHCP server enabled on pfSense, same
pattern as VICTIMS.

![Win11-Victim's final Hardware tab: SATA disk, EFI disk, TPM state](../screenshots/win11-hardware-tab.png)


## A restored pfSense config can have real gaps, not just migration bugs

Comparing the restored pfSense's firewall rules against the original
VirtualBox pfSense (screenshot by screenshot) turned up one rule missing
from the LEGACY tab: `10.10.40.0/24 -> 10.10.20.0/24`, any protocol
("Allow Legacy zone to reach Victims"). This wasn't something the migration
broke — it was absent from the backup that was restored. Recreated manually
via Firewall -> Rules -> LEGACY -> Add.

**Takeaway:** a restore is not a verification. Compare the new config
against the original side by side rather than assuming a config.xml import
carried everything over correctly.

## Wazuh-Manager: the LVM logical volume didn't use the whole imported disk

After the disk import, Wazuh-Manager's `/` filesystem showed 99.9% used out
of only 29GB, even though the imported virtual disk was 60GB. The
`wazuh-manager` service had already failed at boot with:

```
ERROR: Could not write PID file 'var/run/wazuh-modulesd-1702.pid': No space left on device
```

`lsblk` showed why: `sda3` (58GB) was already partitioned as an LVM physical
volume, but the logical volume (`ubuntu-vg/ubuntu-lv`) had only ever been
created at 29GB, leaving the rest of the volume group unallocated. Not a
Proxmox problem at all — fixed entirely inside the guest:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
sudo systemctl restart wazuh-manager
```

![Wazuh-Manager LVM resize fix](../screenshots/wazuh-lvm-resize-fix.png)

## Suricata: the real structural difference between VirtualBox and Proxmox

**Symptom:** after migrating Suricata-Sensor and confirming promiscuous mode
was active on its sniffing NIC (`ens18`), `eve.json` only ever logged flow
events involving the sensor's own management IP. Traffic generated from
Kali-Attacker (`10.10.30.10`, verified with `ping` and `curl` against
`example.com`) never appeared, no matter how many times promiscuous mode
was toggled or the service restarted.

**Root cause:** VirtualBox's "Internal Network" behaves like a hub — every
attached NIC receives every frame, which is why promiscuous mode alone was
enough for Suricata to see all traffic in the original build (see this
repo's build notes and `soc-lab-suricata`'s own docs, both written assuming
that model). Proxmox's `vmbr1` is a real Linux bridge — an actual learning
switch. Once it learns which port a MAC address sits behind, it forwards
unicast traffic *only* to that port. Promiscuous mode has no effect if the
switch never delivers the frame to Suricata's port in the first place.

**Fix — port mirroring with `tc`.** Since essentially all inter-zone traffic
in this lab passes through pfSense, mirroring its LAN-trunk NIC
(`fwpr100p1`, the Proxmox-side link for pfSense's VM 100 `net1`, trunked for
VLANs 20/30) onto Suricata's inner sniffing tap (`tap106i0`, backing VM 106's
`net0`/`ens18`) gives the sensor visibility into LAN/VICTIMS/ATTACKER
traffic without mirroring every VM's tap individually:

```bash
tc qdisc add dev fwpr100p1 clsact
tc filter add dev fwpr100p1 ingress matchall action mirred egress mirror dev tap106i0
tc filter add dev fwpr100p1 egress matchall action mirred egress mirror dev tap106i0
```

Proxmox's firewall-enabled NICs insert an extra `fwbr`/`fwpr`/`fwln` bridge
chain between a VM's tap and the main bridge, so the exact interface names
needed here were found on the Proxmox host (not inside any guest) with:

```bash
ip link show master vmbr1        # -> fwpr100p1, fwpr106p0, ...
ip link show master fwbr106i0    # -> tap106i0
```

Suricata's own sniffing NIC also needed the VLAN-trunk fix from earlier
(`trunks=20;30` on `net0`), since the bridge won't even consider delivering
a VLAN-tagged frame to a port with no trunk membership — mirroring alone
isn't enough without that.

![Suricata-Sensor's final Hardware tab: two NICs on vmbr1, net0 trunked for sniffing](../screenshots/suricata-hardware-tab.png)

**Verified working** by generating traffic from Kali and checking Suricata's
own log, not just assuming the mirror was in place:

```bash
# on Kali (10.10.30.10)
ping -c 5 10.10.10.1
curl -4 -I http://example.com

# on Suricata-Sensor
sudo tail -n 50 /var/log/suricata/eve.json | grep -i '"src_ip":"10.10.30.10"'
```

This returned a full HTTP event — `"vlan":[30]`, `"src_ip":"10.10.30.10"`,
`"in_iface":"ens18"`, `hostname":"example.com"`, `http_method":"HEAD"`,
`status":200` — confirming genuine cross-VLAN capture, not just self-traffic.

![Suricata capturing cross-VM traffic after the port-mirror fix](../screenshots/suricata-mirror-capture-success.png)

**Persistence.** `tc` mirror rules die whenever either VM's interfaces are
torn down (VM stop/start, host reboot) — they're attached to a specific
kernel interface instance, not saved as config. Made durable with a Proxmox
hookscript (`/var/lib/vz/snippets/mirror-hook.sh`) attached to **both** VM
100 and VM 106 via `qm set <vmid> -hookscript local:snippets/mirror-hook.sh`,
re-applying the mirror on `post-start` only once both interfaces exist —
so whichever VM happens to boot second is the one that actually succeeds,
regardless of boot order:

```bash
#!/bin/bash
VMID="$1"
PHASE="$2"
if [ "$PHASE" = "post-start" ]; then
    IFACE="fwpr100p1"
    TARGET="tap106i0"
    sleep 2
    if ip link show "$IFACE" &>/dev/null && ip link show "$TARGET" &>/dev/null; then
        tc qdisc del dev "$IFACE" clsact 2>/dev/null
        tc qdisc add dev "$IFACE" clsact
        tc filter add dev "$IFACE" ingress matchall action mirred egress mirror dev "$TARGET"
        tc filter add dev "$IFACE" egress matchall action mirred egress mirror dev "$TARGET"
    fi
fi
```

One more drift fix needed in `suricata.yaml` itself: the af-packet
`interface:` entry still referenced the stale VirtualBox-era name
(`enp0s3`), which doesn't exist under Proxmox. Updated to `ens18` — see
`soc-lab-suricata`'s own docs for that repo's side of this fix.

**Takeaway:** a networking fix that works in one hypervisor's virtual switch
model does not automatically carry over to another's. VirtualBox's internal
networks are not switches; Proxmox's Linux bridges are. Any "it just needs
promiscuous mode" assumption from the VirtualBox build had to be re-verified,
not assumed, on the new platform — and was only caught by actually generating
cross-VM traffic and checking the sensor's own log, rather than trusting that
`ip link show` reporting `PROMISC` meant the job was done.

## Proxmox storage layout, for reference

- `local` — directory storage (~100GB): ISOs, backups, and where
  WinSCP-uploaded source `.vdi`/`.vmdk` files land (`/root/migration/`).
- `local-lvm` — LVM-thin pool (~375GB): where `qm importdisk` actually
  places the VM's running disk. Once `qm importdisk` succeeds, the source
  file in `/root/migration/` is a redundant copy and safe to delete.
