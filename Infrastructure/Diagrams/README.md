# Home lab network diagrams

**21 December 2026** · Two Proxmox hosts and the MikroTik IPv4 firewall

[Host cabling](#1-proxmox-host-cabling) · [Firewall decisions](#2-mikrotik-ipv4-input) · [Test results](#test-results)

## 1. Proxmox host cabling

[Editable draw.io source](01-cabling.drawio) · [Full-size preview](previews/01-cabling.svg)

![Both hosts use their onboard port for management. Each nic1 runs towards the MikroTik, each nic2 connects to the HP switch and the two nic4 ports connect directly.](previews/01-cabling.svg)

The [earlier hardware plan](../Hardware/General%20Overview%20Selection.txt) reserved port 2 for management. The [port checks](../MySteps/Firewall.txt) identified the onboard interface as the management link. On `pve1`, `bridge link` showed `nic0` forwarding on `vmbr0`, and `ip -br addr` showed the management address on that bridge. The second host follows the same reported cabling pattern.

| Physical port | Interface | pve1 | pve2 | Purpose |
| --- | --- | --- | --- | --- |
| Motherboard | `nic0` | HP switch · `192.168.88.10` | HP switch · `192.168.88.11` | Proxmox management via `vmbr0` |
| PCIe port 1 | `nic1` | MikroTik, jack to verify | MikroTik, jack to verify | Planned OPNsense WAN |
| PCIe port 2 | `nic2` | HP switch | HP switch | Planned OPNsense LAN and VLANs |
| PCIe port 3 | `nic3` | Spare | Spare | Unassigned |
| PCIe port 4 | `nic4` | Direct to `pve2 nic4` | Direct to `pve1 nic4` | Planned firewall synchronization |

The [management addresses](../Configs/Firewall) identify the two hosts. Cable colours indicate roles. The dashed lines show the reported routes to the MikroTik for the future OPNsense WAN interfaces. The MikroTik itself uses `ether1` for the modem and `ether2` for the [switch uplink on port 1](../MySteps/Switch.txt).

**Before enabling failover**, trace both `nic1` cables, record the router and switch port numbers, and check that both future WAN interfaces share a Layer 2 network. The direct `nic4` cable is intended for pfSync state replication and XMLRPC configuration sync. CARP would provide shared virtual addresses on the WAN and LAN networks. See the [OPNsense CARP guide](https://docs.opnsense.org/manual/how-tos/carp.html).

## 2. MikroTik IPv4 input

[Editable draw.io source](02-ipv4-input.drawio) · [Full-size preview](previews/02-ipv4-input.svg)

The [router setup](../MySteps/Router.txt) started with masquerading and no IPv4 filter rules. The goal was to limit new management connections while keeping local administration, DHCP and DNS working. The [change log](../MySteps/Firewall.txt) records the backup, Safe Mode session, rule order and second WinBox login before releasing Safe Mode.

![Nine RouterOS input rules. Invalid packets drop first. Established and related packets pass. Specific LAN and WAN exceptions follow. The final rule drops everything else addressed to the router.](previews/02-ipv4-input.svg)

**How the rules handle WinBox**

A new TCP connection to port `8291` from `192.168.88.0/24` arriving on `LAN_bridge` reaches rule 2 and passes. A new WinBox connection arriving on `ether1` should miss that rule and reach the drop at rule 8.

The [RouterOS filter documentation](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter/) distinguishes traffic addressed to the router (`input`) from traffic routed through it (`forward`). This diagram covers IPv4 input only. Proxmox exposure, IPv6 and MAC-based management need separate checks.

### Test results

| Check | Observation | What it shows |
| --- | --- | --- |
| Gateway ping | 2 of 2 replies | The router answered the LAN client. |
| DNS through `192.168.88.1` | A and AAAA records returned | The router resolved a name for the client. |
| Internet ping | 3 of 3 replies | The client retained internet connectivity. |
| Second WinBox session | Login succeeded | Local administration still worked after the change. |
| WAN management attempt | Pending | The expected drop still needs an independent test. |
| DHCP lease renewal | Pending | A successful renewal still needs to be observed. |

The [test log](../Hardware/General%20Overview%20Selection.txt) records the results. A successful LAN login alone cannot establish whether management is reachable from outside.

## Editing the diagrams

Open the `.drawio` source in draw.io to move devices or edit rules. After a change, export the matching SVG to `previews/` under the same base name so GitHub displays the updated diagram.
