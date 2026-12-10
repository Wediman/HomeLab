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


