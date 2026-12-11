# Homelab Infrastructure

This is a Proxmox VE homelab built to practice Linux system administration, secure remote access and self-hosting as a side project of mine. The present repository documents what is running, the design decisions behind it, and what I plan to improve next.

> **Status:** actively evolving. Sections marked **Planned and TODO** are not implemented yet; the roadmap at the bottom is kept up to date as things change.

## Overview

Everything runs on a single Proxmox VE node. The setup covers:

- A **self-hosted blog** published to the internet through a Cloudflare Tunnel, so no inbound  ports are opened on my home router for the website.
- **Secure remote access** with WireGuard (managed with WGDashboard).
- A **media server** (Plex) in a lightweight container.
- A **RHEL-compatible lab VM** (AlmaLinux) used to prepare for the Red Hat RHCSA exam.

See [docs/architecture.md](docs/architecture.md) for the diagram and details.

## What's running

| ID  | Name             | Type      | OS / Stack                          | Purpose                                      |
|-----|------------------|-----------|-------------------------------------|----------------------------------------------|
| 100 | webserver-ubuntu | VM        | Ubuntu Server, Caddy, cloudflared   | Self-hosted blog behind Cloudflare Tunnel    |
| 101 | plex             | Container | Plex Media Server                   | Media streaming                              |
| 102 | wireguard        | Container | WireGuard + WGDashboard             | Remote access to the home network            |
| 103 | AlmaLinux        | VM        | AlmaLinux (RHEL-compatible)         | RHCSA exam practice and Linux labs           |

**Proxmox storage:** `local` (ISOs/templates), `local-lvm` (guest disks) and `backup`
(backup target).

## Key design decisions

- **No inbound ports for the website.** The blog is exposed through Cloudflare Tunnel, which makes an outbound connection from the VM instead of port-forwarding to it. This keeps my home IP off the public site and shrinks the attack surface.
- **One controlled entry point for remote access.** WireGuard is the only service reachable from the internet on my router (a single UDP port forward), authenticated with public keys. Dynamic DNS keeps the endpoint reachable on a changing home IP.
- **Containers for lightweight services, VMs for full OS needs.** Plex and WireGuard run in LXC containers to save resources; the web server and the RHEL lab run as full VMs.
- **Separate lab environment.** AlmaLinux is isolated as its own VM so certification
  exercises can break things without touching real services.

## Security notes

- SSH key authentication and a hardening checklist: **TODO — document what is applied.**
- WireGuard: key-based peers only, no shared credentials.
- Public site exposed only via Cloudflare Tunnel.
- Network segmentation (DMZ / trusted LAN / media) is **Planned**; today everything shares one LAN. The target design is described in [docs/architecture.md](docs/architecture.md).

## Skills demonstrated

- Linux administration (Ubuntu, AlmaLinux) 
- Proxmox virtualization (VMs and LXC) 
- VPN (WireGuard) 
- reverse proxy (Caddy) 
- Cloudflare Tunnel 
- DNS / dynamic DNS 
- network design 
- backup strategy 
- technical documentation

## Roadmap TODO

- [ ] Network diagram exported from draw.io into `diagrams/`
- [ ] Document and test a backup and restore of a guest (time the restore)
- [ ] Enable VLAN-aware bridging and implement the segmentation design
- [ ] Firewall rules between segments, verified with Nmap from each network
- [ ] Automate base hardening of the Linux guests with Ansible (Ubuntu and AlmaLinux)
- [ ] Monitoring (LibreNMS)
- [ ] RHCSA lab notes in `labs/rhcsa/`

## Repository layout

```
.
├── README.md
├── docs/
│   └── architecture.md
├── diagrams/            # draw.io sources and exported images (planned)
└── configs/             # sanitized example configs only (planned)
```

## A note on secrets

This repo contains **no** real keys, tokens, hostnames or public IPs. Example configs use
placeholders such as `<YOUR_DOMAIN>` and `192.0.2.10`.

## License

0d3ss4
