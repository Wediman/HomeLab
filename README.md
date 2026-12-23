# 🏠 Homelab: OpenWrt, VLANs & Self-Hosting

**In one sentence:** One router segments my home network into five zones, while a small server hosts private services and a dedicated AI PC handles local LLM inference(WIP), all protected by strict firewall rules.

## Why I Built This

I come from an IT background and hold a CompTIA Security+ certification. Certifications provide a strong foundation, but hands-on experience matters too. I built this homelab as a safe, practical environment to experiment, troubleshoot, and document what I learn.

I also plan to use it to explore locally hosted LLMs, fine-tuning, and deployment—building my skills with a focus on running and managing AI systems locally.

> *If you have any advice or recommendations for improving my homelab, I’d be happy to hear them.*

## Work in Progress
- [ ] Local LLM Setup (RAM are Expensive 😤)

---

## Hardware

| Device          | Role                       | Notes                                                  |
| --------------- | -------------------------- | ------------------------------------------------------ |
| ASUS RT-AX1800S | Router, firewall, Wi-Fi    | Flashed with OpenWrt                                   |
| HP 260 G2 mini  | Docker server (VLAN 2)     | i3-6100U, 24GB RAM, 128GB SSD, Ubuntu Server 26.04 LTS |
| 1TB portable HD | Storage                    | Backups, photos, documents, media                      |
| Desktop PC      | Admin workstation (VLAN 1) | Ryzen 7 3700x, 16GB RAM, RTX 2080 Super 8GB, 1TB M.2, Pop_OS     |
| Local LLM *WIP* | Inference (VLAN5)          | Ryzen 5 5500F, RTX 3060 12GB, 1TB M.2, Ububtu OS  |

## Network Topology

![Homelab network diagram](docs/images/Network_topology.png)

> The router splits the network into five VLANs (separate virtual networks). Each has its own firewall zone and address range. Traffic between zones is **blocked by default**, and I open only the paths each device needs.

| VLAN | Name    | Connection    | Trust  | Purpose                      |
| ---- | ------- | ------------- | ------ | ---------------------------- |
| 1   | Desktop | Wired (LAN1)  | High   | Admin workstation            |
| 2   | Server  | Wired (LAN2)  | High   | Docker services              |
| 3   | IoT     | 2.4 GHz Wi-Fi | Low    | Printer, Alexa, smart switch |
| 4   | Home    | 5 GHz Wi-Fi   | Medium | Phones, laptops              |
| 5 *WIP* | LLM     | Wired (LAN3)  | High   | Local LLM inference          |

## Firewall Rules

| From → To          | Allowed                     | Why                                          |
| ------------------ | --------------------------- | -------------------------------------------- |
| VLAN 1 → VLAN 2    | SSH (TCP 22), Reverse proxy | Server admin and Docker services             |
| VLAN 1 → VLAN 3    | Yes                         | Reach printer and IoT devices                |
| VLAN 2 → VLAN 3    | Yes                         | Server can reach IoT devices                 |
| VLAN 4 → VLAN 3    | Yes                         | Phones and laptops control IoT               |
| VLAN 3 → VLAN 4    | Denied                      | IoT cannot start connections to home devices |
| VLAN 1/3/4 → VLAN 2 | DNS only (port 53)          | AdGuard Home DNS filtering                  |
| VLAN 3/4 → VLAN 1  | Denied                      | Protect the admin PC                         |
| VLAN 1/2 → VLAN 5  | Ollama only (port 11434)    | Local LLM inference                          |
| Router management  | VLAN 10 only                | SSH and web UI limited to the admin PC       |

> All VLANs can reach the internet. Replies to allowed connections are permitted automatically (stateful firewall).

## What's Running
| Service     | Purpose                                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| AdGuard     | DNS filtering.                                                                                                    |
| Caddy       | Reverse proxy.                                                                                                    |
| CrowdSec    | Watches security logs for suspicious activity.                                                                    |
| Diun        | Monitors container image updates and can notify you when new versions are available.                              |
| Restic      | Creates encrypted, duplicated backups. Saved <br>                                                                 |
| Loki        | Collects and stores logs so they can be searched and explored.                                                    |
| Prometheus  | Collects numbers about your system and services, such as usage and health, so you can monitor them over time.<br> |
| Grafana     | Displays metrics and logs in dashboards and supports monitoring alerts.<br>                                       |
| Open WebUI  | Local AI web interface.                                                                                           |
| Portainer   | Provides a web interface for managing Docker containers and resources.                                            |
| Vaultwarden | A lightweight, self-hosted server compatible with Bitwarden clients.                                              |
| Tailscale | Lets you securely connect to your homelab from your devices, without ports open |
