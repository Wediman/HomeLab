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
