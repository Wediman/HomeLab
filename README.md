# 🏠 Homelab: OpenWrt, VLANs & Wazuh

Welcome to my homelab, where my smart switch isn't allowed to talk to
my password manager, and honestly, that's the healthiest relationship
boundary in the house.

This is a segmented home network built on OpenWrt, with five VLANs
separating my workstation, self-hosted services, IoT gadgets, and home
and guest WiFi. The services run in Docker on a dedicated server VLAN,
and the router is being wired up to Wazuh for centralized security
monitoring. (The "being wired up" part is a work in progress. Logs and I
are currently negotiating.)

## Goals and Motivation

I come from an IT background and hold a CompTIA Security+, but
certifications only go so far. I wanted a place to break things safely,
fix them, and keep my skills sharp, so I built a network that works
like a small real-world environment.

What this lab lets me practice:

- **Network segmentation.** Five VLANs with default-deny firewall
  rules between them.
- **Defensive monitoring.** Centralized logging with Wazuh, so I can
  see what my network is doing.
- **Self-hosting.** Running and securing services like Vaultwarden
  behind a TLS reverse proxy.
- **Documentation.** Writing everything down, including what went
  wrong.


**Status:** Phase 1, the initial build. The [Roadmap](roadmap.md) is
honest about what works and what's still in progress.

**Next up:** fix Wazuh log forwarding, then backups.


## Hardware

| Device | Role | Notes |
|--------|------|-------|
| ASUS RT-AX1800S | Router / firewall / WiFi (all VLANs) | Flashed with OpenWrt; chosen for OpenWrt support and VLAN capability |
| HP 260 G2 mini | Docker host (VLAN20) | i3-6100U, 24GB RAM, 128GB SSD, Ubuntu Server 26.04 LTS; repurposed low-power mini PC |
| Desktop PC | Admin workstation (VLAN10) | Ryzen 5 5600, 16GB RAM, RTX 2080, Fedora 45 |


## Network Segmentation

The router splits the network into five VLANs, each in its own firewall
zone with its own subnet. Traffic between VLANs is denied by default,
and I only open the paths each device actually needs.

> Subnets shown are example values and differ from my real network.

### VLANs

| VLAN | Name | Subnet | Connection | Trust | Purpose |
|------|------|--------|------------|-------|---------|
| 10 | Desktop | 10.10.10.0/24 | Wired (LAN1) | High | Admin workstation |
| 20 | Server | 10.10.20.0/24 | Wired (LAN2) | High | Docker services |
| 30 | IoT | 10.10.30.0/24 | 2.4 GHz SSID | Low | Printer, Alexa, smart switch |
| 40 | Home | 10.10.40.0/24 | 5 GHz SSID | Medium | Phones, laptops, personal devices |
| 50 | Guest | 10.10.50.0/24 | 5 GHz SSID | Untrusted | Visitors |

### Firewall policy

Default policy between zones is deny. All VLANs can reach the internet.

| From → To | Allowed | Why |
|-----------|---------|-----|
| VLAN10 → VLAN20 | TCP 22 (SSH), HTTPS to Caddy | Server administration and Vaultwarden access |
| VLAN10 → VLAN30 | Yes | Reach the printer and other IoT devices |
| VLAN20 → VLAN30 | Yes | Server can reach IoT devices |
| VLAN40 → VLAN30 | Yes | Home devices can control IoT (printing, smart switch, Alexa) |
| VLAN30 → VLAN40 | Denied | IoT cannot initiate connections to home devices |
| VLAN30 ↔ VLAN50 | Denied | Guests and IoT stay fully separate |
| VLAN30/40/50 → VLAN20 | UDP/TCP 53 only | DNS filtering through AdGuard Home |
| VLAN30/40/50 → VLAN10 | Denied | Protect the admin workstation |
| VLAN10/20 → VLAN40/50 | Denied | No need for trusted networks to reach wireless clients |
| All VLANs → Internet | Allowed | General connectivity |

Return traffic for allowed connections is permitted automatically
(stateful firewall), so a home device that starts a connection to the
printer still gets its replies.

### Design reasoning

- **IoT is one-way.** Printers and smart devices often run outdated
  firmware, so they're the least trusted devices. Home, desktop and
  server devices can start connections to them, but IoT can't start
  connections to any other network. Guests can't reach IoT at all.
- **Wireless can't reach the server, except for DNS.** WiFi is the
  easiest place for an attacker to get a foothold, so home, guest and
  IoT networks only get access to AdGuard on port 53.
- **Vaultwarden is wired-only(for now).** Only VLAN10 can reach it, which keeps
  my password vault away from every wireless network.
- **Guest is isolated.** Guests get internet and DNS and nothing else.
- **Trusted networks don't reach into wireless ones.** I open specific
  ports when a real need comes up, instead of leaving broad access in
  place "just in case".

