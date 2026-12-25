# Installing Ubuntu Server on docker01

I created VM 100 (`docker01`) on my Proxmox VE host `pve1` and installed Ubuntu Server 24.04 LTS from the server ISO. I want to run Docker in this VM so I can update or rebuild the container host independently of Proxmox.

## VM settings

| Setting | Value |
| --- | --- |
| Installation image | `ubuntu-24.04.5-live-server-amd64.iso` |
| CPU | 1 socket, 2 cores, `x86-64-v2-AES` |
| Memory | 4096 MiB |
| Disk | 32 GiB on `local-lvm`, VirtIO SCSI single, I/O thread enabled |
| Network | VirtIO on `vmbr0`, firewall flag enabled on the virtual NIC |

## What I learned during setup

The Ubuntu installer offered Prometheus as an optional snap. I plan to manage Prometheus and Grafana together with Docker Compose, so I can keep their configuration in one place and avoid running two copies of Prometheus.

The VM shares `vmbr0` with the [Proxmox management interface](../Diagrams/README.md#1-proxmox-host-cabling). The firewall flag alone does not tell me which devices can reach the VM. I still need to check access before exposing any services.

## Next steps

- [ ] Boot from the virtual disk and confirm the Ubuntu release with `cat /etc/os-release` in the VM console.
- [ ] Check the guest's IPv4 address with `ip -br -4 addr` and its default gateway with `ip route`.
- [ ] Restrict SSH to my admin PC and test access from both an allowed and a blocked device.
- [ ] Install Docker Engine and the Compose plugin, then deploy the monitoring services.

If the VM causes a network conflict, I can disconnect its virtual NIC in Proxmox and use the VM console to correct the guest settings without changing the host bridge.
