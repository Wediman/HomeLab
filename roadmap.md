# Homelab Implementation Roadmap

**Hardware:** ASUS RT-AX1800S (router) | HP 260 G2 Mini (server) | Desktop PC (admin)

> **Rule:** Finish each phase and pass its **Verify** step before starting the next.

---

## Phase 0: Prepare (no changes yet)

- [x] Identify router hardware version (label on bottom: V1 or V2) and note the stock firmware + bootloader version
- [x] Check the OpenWrt Table of Hardware page for your exact version; download the matching FACTORY image + checksum
- [x] Back up stock router settings; write down ISP login type (DHCP / PPPoE) and any ISP modem mode
- [x] Download Ubuntu Server 26.04 LTS ISO + checksum; verify with `sha256sum`
- [x] Create USB installer (Fedora Media Writer or `dd`) from the Desktop PC
- [x] Prepare a laptop/desktop with an Ethernet cable (needed if the router locks you out)
- [x] Write the IP plan:

| VLAN | Zone    | Subnet         |
|------|---------|----------------|
| 10   | Desktop | 10.10.10.0/24  |
| 20   | Server  | 10.10.20.0/24  |
| 30   | IoT     | 10.10.30.0/24  |
| 40   | Home    | 10.10.40.0/24  |
| 50   | Guest   | 10.10.50.0/24  |

- [x] Create a password manager vault (temporary, on the Desktop) for admin passwords and SSH keys

**Verify:** checksums match, plan written down, recovery steps for router known

---

## Phase 1: Router - Flash OpenWrt

- [x] Connect Desktop to a router LAN port by cable; keep the old router/modem online for internet
- [x] Flash the OpenWrt factory image through the stock ASUS web UI (Firmware Upgrade); do not power off during flash
- [x] Wait for reboot; browse to `192.168.1.1` (LuCI); set root password immediately
- [x] Set hostname, timezone, and NTP; update packages (`opkg` or `apk`, depending on release)
- [x] Export and save a config backup (System > Backup)

**Verify:** LuCI reachable; config backup saved

---

## Phase 2: Network Segmentation (VLANs + Wi-Fi + Firewall)

- [x] Keep a safe path: set VLAN10 to desktop (avoid lockout); use "Apply with auto-rollback"
- [x] Create 5 VLANs and interfaces (10/20/30/40/50) with static gateway IPs and DHCP per VLAN
- [x] Assign ports: LAN1 -> VLAN10 (Desktop, untagged), LAN2 -> VLAN20 (Server, untagged)
- [x] Wi-Fi: 2.4 GHz SSID -> VLAN30 (IoT), 5 GHz SSID -> VLAN40 (Home), second 5 GHz guest SSID -> VLAN50 with client isolation
- [x] Firewall zones: one zone per VLAN; default policy deny between zones; allow all -> WAN
- [x] Add rules:
  - VLAN10 -> VLAN20 (TCP 22, 443)
  - VLAN10/20/40 -> VLAN30 allowed
  - VLAN30/40/50 -> VLAN20 DNS only (TCP/UDP 53)
  - VLAN30/40/50 -> VLAN10 denied
  - VLAN30 <-> VLAN50 denied
- [x] Restrict LuCI and SSH management to VLAN10 only; set SSH key login for the router
- [x] Disable unused services (WPS, UPnP) and set strong Wi-Fi passwords (WPA2/WPA3)
- [x] Save a config backup after every working change

**Verify:** from a guest phone you cannot reach VLAN10/20/30; Desktop can reach the Server; IoT cannot reach Home

---

## Phase 3: Server - Install Ubuntu Server

- [x] Plug the HP Mini into LAN2 (VLAN20); boot USB installer (F9 boot menu); update BIOS if available
- [x] Install Ubuntu Server 26.04 LTS (minimal, OpenSSH enabled); use whole 128GB SSD
- [x] Set static address via DHCP reservation on OpenWrt (e.g. `10.10.20.10`) so the IP never changes
- [x] Log in over SSH from the Desktop (VLAN10); create a non-root admin user with sudo
- [x] Harden SSH: key-only login (`PasswordAuthentication no`), disable root login
- [x] Update the system: `apt update && apt full-upgrade`; reboot
- [ ] Enable unattended-upgrades (security only); verify with a dry run; schedule auto-reboot in a quiet window (e.g. 04:00)
- [x] Enable the host firewall (`ufw`): allow SSH from VLAN10 only; allow 53/80/443 as needed
- [x] Set hostname, timezone, NTP; install essentials (`curl`, `htop`, `git`, `smartmontools`)

**Verify:** SSH works from VLAN10 only; password login refused; auto-update dry run succeeds

---

## Phase 4: Storage (1TB Portable SSD)

- [ ] Plug the SSD into rear USB 3.0 port; confirm detected as UASP (`lsusb -t`)
- [ ] Format ext4, label it, and mount at `/mnt/storage` via `/etc/fstab` using UUID (use `nofail`)
- [ ] Create folders: `backups`, `photos`, `docs`, `media`
- [ ] Set up SMART health checks (`smartd`) and disk-space alerts
- [x] Keep OS, Docker, images, and active databases on the internal 128GB SSD

**Verify:** reboot; disk mounts automatically; folders have correct permissions

---

## Phase 5: Container Platform & Core Services

- [x] Install Docker Engine + Compose plugin (from Docker's official repository)
- [ ] Configure Docker log rotation (`/etc/docker/daemon.json`: max-size 10m, max-file 3)
- [ ] Deploy Portainer for container and stack management
- [x] Deploy AdGuard Home on VLAN20; point all VLAN DHCP to it; set encrypted upstream (DoH/DoT)
- [x] OpenWrt: redirect/block port 53 bypass attempts so devices cannot skip your DNS
- [ ] Deploy Caddy on an isolated proxy network with automatic TLS
- [ ] Deploy Vaultwarden behind Caddy; data on the internal SSD; move your password vault here
- [ ] Deploy Prometheus + Grafana + Alertmanager: host/container metrics, disk alerts for 128GB and 1TB, health checks
- [ ] Store compose files in `/opt/stacks` and in a private Git repo

**Verify:** DNS filtering works on all VLANs; HTTPS works on internal names; alerts fire in a test

---

## Phase 6: Security, Remote Access & Backups

- [ ] Install Tailscale on the server; enable MagicDNS and ACLs; no inbound port forwards on the router
- [x] Apply least-privilege Docker settings (non-root users, no unneeded capabilities, separate networks)
- [ ] Add container image update notifications (Diun); review and update manually
- [ ] Deploy Restic (systemd timer + failure alerts): encrypted snapshots of `/opt/appdata` -> `/mnt/storage/backups`, plus a second copy to the Desktop (VLAN10)
- [ ] Set retention (7 daily / 4 weekly / 6 monthly); schedule `restic check`
- [ ] Do a full test restore to a temp folder
- [ ] (Later) Add an offsite copy (Backblaze B2 / S3 / SFTP) for 3-2-1

**Verify:** you can restore a deleted Vaultwarden file; Tailscale works from a phone off-Wi-Fi

---

## Phase 7: File, Photo & Document Services

- [ ] Deploy Nextcloud (DB/Redis on internal SSD; user data on `/mnt/storage`)
- [ ] Deploy Immich (DB/ML cache on internal SSD; uploads -> `/mnt/storage/photos`)
- [ ] Deploy Paperless-ngx (DB on internal SSD; archive -> `/mnt/storage/docs`)
- [ ] (Optional) Deploy Home Assistant on VLAN20 using the existing VLAN20 -> VLAN30 rule
- [ ] Add all new data paths to Restic and run a fresh backup + restore test

**Verify:** upload a photo and a document; restore both from backup

---

## Phase 8: Media (Jellyfin, with limitations)

- [ ] Deploy Jellyfin: `/config` and `/cache` on internal SSD; `/mnt/storage/media` mounted read-only
- [ ] Pass `/dev/dri` into the container to enable Intel Quick Sync hardware transcoding
- [ ] Keep the library in H.264 8-bit 1080p where possible; use Direct Play clients; cap remote (Tailscale) bitrate to 4-8 Mbps
- [ ] Publish through Caddy; add the proxy IP to Jellyfin "Known Proxies"
- [ ] Add Jellyfin `/config` to Restic

**Verify:** a TV or phone direct-plays a video; the dashboard shows no transcode for normal files

---

## Phase 9: On-Demand AI (Idea)

- [ ] Deploy Open WebUI on VLAN20
- [x] Install Ollama (or llama.cpp / vLLM) on the Desktop (VLAN10, RTX 2080)
- [ ] OpenWrt rule: VLAN20 -> VLAN10 only TCP 11434 (inference) + UDP 9 (Wake-on-LAN)
- [ ] Enable Wake-on-LAN in BIOS/OS; set the Desktop to sleep when idle
- [ ] Test: a prompt wakes the Desktop, gets an answer, then the Desktop sleeps again

**Verify:** no other VLAN20 -> VLAN10 traffic is possible

---

## Phase 10: Document & Review (for portfolio)

- [x] Write the README: diagram, VLAN/IP table, firewall rules table, service list, backup + restore procedure (in progress)
- [ ] Export final OpenWrt config and docker compose files (remove all secrets first)
- [ ] Run a checklist audit: open ports (`nmap` from each VLAN), firewall tests, backup restore test, update status
- [ ] Record lessons learned and known risks (single server, USB disk, no offsite until added)
