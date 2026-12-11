# Architecture

This document describes the current state of the homelab and the target design I am working
towards. Keeping the two separate is intentional: the current section only states what is
actually implemented.

## 1. Current state

### Hardware and hypervisor

- Single physical host running **Proxmox VE**, with one NIC (`enp3s0`) attached to the Linux
  bridge `vmbr0`.
- `vmbr0` carries the host's management address and all guest network interfaces.
- The bridge is **not VLAN-aware**: all guests share one flat LAN with the other devices at
  home.

### Guests

| ID  | Name             | Type      | Role                                           |
|-----|------------------|-----------|------------------------------------------------|
| 100 | webserver-ubuntu | VM        | Ubuntu Server, Caddy, cloudflared (blog)       |
| 101 | plex             | Container | Plex Media Server                              |
| 102 | wireguard        | Container | WireGuard + WGDashboard                        |
| 103 | AlmaLinux        | VM        | RHCSA practice lab                             |

### Storage

| Name       | Purpose                                   |
|------------|-------------------------------------------|
| `local`    | ISO images, container templates           |
| `local-lvm`| Guest disks (LVM-thin)                    |
| `backup`   | Backup target. 

### Network diagram (current)

```mermaid
flowchart TB
    Internet((Internet))
    CF[Cloudflare edge]
    Router[Home router<br/>NAT + UDP port forward]

    Internet -->|HTTPS| CF
    CF ---|Cloudflare Tunnel<br/>outbound from VM| Web
    Internet -->|WireGuard UDP| Router
    Router -->|port forward| WG

    subgraph LAN["Home LAN 192.168.1.0/24 (flat, single bridge vmbr0)"]
        direction TB
        subgraph PVE["Proxmox VE host"]
            Web["100 webserver-ubuntu<br/>VM: Caddy + cloudflared"]
            Plex["101 plex<br/>LXC"]
            WG["102 wireguard<br/>LXC: WireGuard + WGDashboard"]
            Alma["103 AlmaLinux<br/>VM: RHCSA lab"]
        end
        Clients[Home devices]
    end

    Router --- LAN
```

### Traffic flows

**Public website**
1. A visitor connects to the blog's public hostname, served by Cloudflare.
2. Cloudflare forwards the request through the Cloudflare Tunnel to `cloudflared` on the web
   server VM, which hands it to Caddy.
3. No inbound port is opened on the home router for this service.

**Remote access**
1. A remote client sends WireGuard traffic (UDP) to the home endpoint, resolved through dynamic DNS (`<YOUR_DDNS_HOSTNAME>`).
2. The router forwards that single UDP port to the WireGuard container (102).
3. After the handshake with a valid key, the client reaches home resources over the tunnel.
   **TODO: document which resources are reachable (e.g. the Proxmox web UI) and the AllowedIPs policy.**

## 2. Known limitations

- **Flat network.** The public-facing web server VM sits on the same LAN as personal devices. Mitigated today by the Cloudflare Tunnel (no inbound exposure), but a compromise of that VM would have direct LAN reach. This is the main driver for the target design below.
- Backup schedule and restore testing are not yet documented.

## 3. Target design (planned)

Segment the network so the internet-facing and media services cannot reach trusted devices.

| Segment  | VLAN ID (placeholder) | Subnet (placeholder) | Members                    |
|----------|-----------------------|----------------------|----------------------------|
| Trusted  | 10                    | 192.168.10.0/24      | Personal devices, Proxmox management |
| DMZ      | 20                    | 192.168.20.0/24      | 100 webserver-ubuntu       |
| Media    | 30                    | 192.168.30.0/24      | 101 plex                   |
| Lab      | 40                    | 192.168.40.0/24      | 103 AlmaLinux              |

The WireGuard container (102) will need a deliberate placement and rule set, since it is the
bridge between remote clients and internal resources.

### Intended firewall policy

| From \ To | Internet | Trusted | DMZ | Media | Lab |
|-----------|----------|---------|-----|-------|-----|
| Trusted   | allow    | n/a     | allow (admin) | allow | allow |
| DMZ       | allow (outbound only) | **deny** | n/a | **deny** | **deny** |
| Media     | allow (updates) | **deny** | deny | n/a | deny |
| Lab       | allow (updates) | **deny** | deny | deny | n/a |

### Implementation plan (TODO)

1. Back up `/etc/network/interfaces` and make sure I have console access to the host.
2. Introduce a firewall/router (for example OPNsense as a VM) or a VLAN-capable router, since
   the ISP router cannot do inter-VLAN firewalling.
3. Enable **VLAN aware** on `vmbr0` and assign a VLAN tag to each guest NIC.
4. Write the inter-VLAN rules from the policy table above.
5. Verify isolation with Nmap and ping from each segment, and record the results in this repository.

## 4. Decisions log

| Decision | Reason |
|----------|--------|
| Cloudflare Tunnel for the blog | No inbound ports, home IP not exposed |
| WireGuard for remote access | Small, fast, key-based, single UDP port |
| LXC for Plex and WireGuard | Lower overhead than full VMs |
| Separate AlmaLinux VM for RHCSA | Safe environment to practice and break things |
