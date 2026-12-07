# 🏠 Homelab: OpenWrt, VLANs & Self-Hosting

A segmented home network where my smart switch isn't allowed to talk to my password manager. That's the healthiest boundary in the house.

**In one sentence:** one router splits my home network into five separate zones, and a small server runs my private services (DNS filtering, password manager, backups, security monitoring) behind strict firewall rules.

## Why I Built This

I come from an IT background and hold a CompTIA Security+. Certifications only go so far, so I built a small real-world environment to break things safely, fix them, and write down what I learned.

It lets me practice:

- **Network segmentation:** five VLANs with default-deny firewall rules
- **Self-hosting:** running and securing services behind HTTPS
- **Backups and recovery:** encrypted backups with tested restores
- **Security monitoring:** central logging and alerts with Wazuh
- **Documentation:** including what went wrong

## Current Status

The full checklist is in the [Roadmap](roadmap.md).

| Phase | Area | Status |
|-------|------|--------|
| 0-2 | Preparation, OpenWrt, VLANs and firewall | Done |
| 3 | Ubuntu Server install and hardening | Mostly done |
| 4 | Storage (1TB SSD) | Not started |
| 5 | Docker and core services | In progress |
| 6 | Remote access and backups | In progress |
| 7 | Security monitoring (Wazuh) | Planned |
| 8 | Files, photos, documents | Planned |
| 9 | Media (Jellyfin) | Planned |
| 10 | On-demand AI | Idea |
| 11 | Final documentation and audit | Planned |

**Next up:** backups (Phase 6), then Wazuh (Phase 7). Backups come first because the password manager holds data I can't replace.

## Hardware

| Device | Role | Notes |
|--------|------|-------|
| ASUS RT-AX1800S | Router, firewall, Wi-Fi | Flashed with OpenWrt |
| HP 260 G2 mini | Docker server (VLAN 20) | i3-6100U, 24GB RAM, 128GB SSD, Ubuntu Server 26.04 LTS |
| 1TB portable SSD | Storage | Backups, photos, documents, media, Wazuh data |
| Desktop PC | Admin workstation (VLAN 10) | Ryzen 5 5600, 16GB RAM, RTX 2080, Fedora 45 |

## Network Design

The router splits the network into five VLANs (separate virtual networks). Each has its own firewall zone and address range. Traffic between zones is **blocked by default**, and I open only the paths each device needs.

> Subnets shown are examples and differ from my real network.

| VLAN | Name | Subnet | Connection | Trust | Purpose |
|------|------|--------|------------|-------|---------|
| 10 | Desktop | 10.10.10.0/24 | Wired (LAN1) | High | Admin workstation |
| 20 | Server | 10.10.20.0/24 | Wired (LAN2) | High | Docker services |
| 30 | IoT | 10.10.30.0/24 | 2.4 GHz Wi-Fi | Low | Printer, Alexa, smart switch |
| 40 | Home | 10.10.40.0/24 | 5 GHz Wi-Fi | Medium | Phones, laptops |
| 50 | Guest | 10.10.50.0/24 | 5 GHz Wi-Fi | Untrusted | Visitors |

### Firewall Rules

All VLANs can reach the internet. Replies to allowed connections are permitted automatically (stateful firewall).

| From → To | Allowed | Why |
|-----------|---------|-----|
| VLAN 10 → 20 | SSH (TCP 22), HTTPS to Caddy | Server admin and Vaultwarden |
| VLAN 10 → 30 | Yes | Reach printer and IoT devices |
| VLAN 20 → 30 | Yes | Server can reach IoT devices |
| VLAN 40 → 30 | Yes | Phones and laptops control IoT |
| VLAN 30 → 40 | Denied | IoT cannot start connections to home devices |
| VLAN 30 ↔ 50 | Denied | Guests and IoT stay separate |
| VLAN 30/40/50 → 20 | DNS only (port 53) | AdGuard Home DNS filtering |
| VLAN 30/40/50 → 10 | Denied | Protect the admin PC |
| VLAN 10/20 → 40/50 | Denied | Trusted networks don't reach wireless devices |
| Router → Wazuh (VLAN 20) | Log port only | Security logs (planned, Phase 7) |
| Router management | VLAN 10 only | SSH and web UI limited to the admin PC |

### Design Reasoning

- **IoT is one-way.** Smart devices often run old firmware, so they can't start connections to anything else.
- **Wireless reaches only DNS on the server.** Wi-Fi is the easiest place for an attacker to get in.
- **Vaultwarden is wired-only for now.** Phone access will come later through Tailscale, not by opening the firewall.
- **Guests get internet and nothing else.**
- **Ports open only when needed**, never "just in case".
- **DNS can't be skipped.** A router rule redirects or blocks outside DNS.

## Services

| Service | Purpose | Phase |
|---------|---------|-------|
| AdGuard Home | DNS filtering for all VLANs | 5 |
| Caddy | HTTPS reverse proxy | 5 |
| Vaultwarden | Password manager | 5 |
| Prometheus + Grafana | Health monitoring and alerts | 5 |
| Tailscale | Remote access with no open ports | 6 |
| Restic | Encrypted backups | 6 |
| Wazuh | Security log monitoring | 7 |
| Nextcloud, Immich, Paperless-ngx | Files, photos, documents | 8 |
| Jellyfin | Media (1080p, direct play) | 9 |
| Open WebUI + Ollama | On-demand AI on the desktop GPU | 10 |

## Key Decisions

- **Restic for backups:** one simple tool that works with cloud storage later. Borg and Kopia were the alternatives.
- **Wazuh for security monitoring:** the lightest full SIEM. It runs single-node with short retention and its data on the 1TB disk. If it's too heavy for the server's 2-core CPU, I'll switch to Grafana Loki.
- **Automatic security updates** with a scheduled reboot window. Containers are updated manually after review.
- **Storage split:** OS, Docker and databases on the internal SSD; bulk data on the 1TB SSD.
- **Router configured offline:** I set it up over SSH with the internet unplugged.
- **AI runs on the desktop:** the server's CPU is too weak, so the desktop wakes on demand.

## Known Risks

- One server and one USB disk are single points of failure.
- DNS runs on the server. If it's down, DNS filtering stops.
- No offsite backup yet.
- Wazuh may strain the server's CPU. I'll measure it for a week before keeping it.
- IPv6 and DNS-over-HTTPS bypass handling: `TODO`
- Device discovery (printer, Alexa) across VLANs: `TODO`
- 1TB SSD does not support SMART check.

## Testing

`TODO:` add results as they are run.
