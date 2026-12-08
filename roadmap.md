# Homelab Roadmap

Hardware: ASUS RT-AX1800S (router) | HP 260 G2 Mini (server) | Desktop PC (admin)

Rule: finish each phase and pass its Verify step before starting the next.

---

## Phase 0: Prepare

- [x] Identify router hardware version (V1 or V2) and note stock firmware + bootloader version
- [x] Check the OpenWrt Table of Hardware for your exact version; download the FACTORY image + checksum
- [x] Back up stock router settings; note ISP login type (DHCP / PPPoE) and modem mode
- [x] Download Ubuntu Server 26.04 LTS ISO + checksum; verify with `sha256sum`
- [x] Create USB installer from the Desktop PC
- [x] Prepare a laptop/desktop with an Ethernet cable for recovery
- [x] Write the IP plan (VLAN10 Desktop, 20 Server, 30 IoT, 40 Home, 50 Guest)
- [x] Create a temporary password manager vault for admin passwords and SSH keys
- [x] **Verify:** checksums match, plan written down, router recovery steps known

## Phase 1: Router - Flash OpenWrt

- [x] Connect Desktop to a router LAN port; keep the old router/modem online
- [x] Flash the OpenWrt factory image via the stock ASUS web UI
- [x] Browse to `192.168.1.1`; set root password immediately
- [x] Set hostname, timezone, NTP; update packages
- [x] Configure WAN (DHCP or PPPoE) and confirm internet access
- [x] Export and save a config backup
- [x] **Verify:** internet works from the Desktop; router reachable; config backup saved

## Phase 2: Network Segmentation (VLANs, Wi-Fi, Firewall)

- [x] Keep a safe path to avoid lockout; use "Apply with auto-rollback"
- [x] Create 5 VLANs and interfaces with static gateway IPs and DHCP per VLAN
- [x] Assign ports: LAN1 -> VLAN10, LAN2 -> VLAN20 (untagged)
- [x] Wi-Fi: 2.4 GHz -> VLAN30, 5 GHz -> VLAN40, guest SSID -> VLAN50 with client isolation
- [x] Firewall zones: one per VLAN; default deny between zones; allow all -> WAN
- [x] Add allow/deny rules per the firewall policy table
- [x] Restrict router SSH/LuCI to VLAN10; set SSH key login
- [x] Disable unused services (WPS, UPnP); use WPA2/WPA3 with strong passwords
- [x] Save a config backup after every working change
- [x] **Verify:** guest cannot reach VLAN10/20/30; Desktop reaches Server; IoT cannot reach Home

## Phase 3: Server - Install Ubuntu Server

- [x] Plug HP Mini into LAN2 (VLAN20); boot USB installer; update BIOS if available
- [x] Install Ubuntu Server 26.04 LTS (minimal, OpenSSH); use whole 128GB SSD
- [x] Set DHCP reservation on OpenWrt (e.g. `10.10.20.10`)
- [x] SSH in from Desktop (VLAN10); create non-root admin user with sudo
- [x] Harden SSH: key-only login, disable root login
- [x] Run `apt update && apt full-upgrade`; reboot
- [x] Enable unattended-upgrades (security only); dry run; auto-reboot window (e.g. 04:00)
- [x] Enable `ufw`: SSH from VLAN10 only; allow 53/80/443 as needed
- [x] Set hostname, timezone, NTP; install `curl`, `htop`, `git`, `smartmontools`
- [ ] **Verify:** SSH works from VLAN10 only; password login refused; auto-update dry run succeeds

## Phase 4: Storage (1TB Portable SSD)

- [x] Plug SSD into rear USB 3.0 port; confirm UASP (`lsusb -t`) (UAS disabled for SMART)
- [x] Format ext4, label it, mount at `/mnt/storage` via `/etc/fstab` using UUID (`nofail`)
- [x] Create folders: `backups`, `photos`, `docs`, `media`, `wazuh`
- [x] Set up SMART checks (`smartd`) and disk-space alerts
- [x] Keep OS, Docker, images, and active databases on the internal 128GB SSD
- [x] **Verify:** reboot; disk mounts automatically; permissions correct

## Phase 5: Container Platform & Core Services

- [x] Install Docker Engine + Compose plugin (official repository)
- [x] Configure Docker log rotation (`max-size 10m`, `max-file 3`)
- [x] Deploy Portainer
- [x] Deploy AdGuard Home on VLAN20; point all VLAN DHCP to it; encrypted upstream (DoH/DoT)
- [x] OpenWrt: redirect/block port 53 bypass attempts
- [x] Deploy Caddy on an isolated proxy network with automatic TLS
- [x] Deploy Vaultwarden behind Caddy; move your password vault here
- [x] Deploy Prometheus + Grafana + Alertmanager (host/container metrics, disk alerts, health checks)
- [ ] Store compose files in `/opt/stacks` and a private Git repo
- [ ] **Verify:** DNS filtering works on all VLANs; HTTPS works on internal names; test alert fires

## Phase 6: Security, Remote Access & Backups

- [ ] Install Tailscale on the server; enable MagicDNS and ACLs; no inbound port forwards
- [x] Apply least-privilege Docker settings (non-root, minimal capabilities, separate networks)
- [ ] Add container image update notifications (Diun)
- [ ] Deploy Restic (systemd timer + failure alerts): `/opt/appdata` -> `/mnt/storage/backups`, plus a copy to the Desktop
- [ ] Set retention (7 daily / 4 weekly / 6 monthly); schedule `restic check`
- [ ] Do a full test restore to a temp folder
- [ ] (Later) Add offsite copy (Backblaze B2 / S3 / SFTP)
- [ ] **Verify:** deleted Vaultwarden file restored; Tailscale works from a phone off-Wi-Fi

## Phase 7: Security Monitoring (Wazuh)

- [ ] Check Wazuh requirements against the HP Mini (2 cores, 24GB RAM); choose single-node Docker install
- [ ] Deploy Wazuh on VLAN20; store its data on `/mnt/storage/wazuh`
- [ ] Set short retention (e.g. 30 days)
- [ ] Install Wazuh agent on the Ubuntu server
- [ ] OpenWrt: forward logs (syslog) to Wazuh
- [ ] Add firewall rule: router -> Wazuh, log port only
- [ ] Create basic alerts: SSH failed logins, new admin user, guest-VLAN firewall blocks
- [ ] Add Wazuh config to Restic
- [ ] Watch RAM/CPU for one week; if too heavy, switch to Grafana Loki
- [ ] **Verify:** a failed SSH login and a blocked guest connection both appear in Wazuh

## Phase 8: File, Photo & Document Services

- [ ] Deploy Nextcloud (DB/Redis on internal SSD; user data on `/mnt/storage`)
- [ ] Deploy Immich (DB/ML cache on internal SSD; uploads -> `/mnt/storage/photos`)
- [ ] Deploy Paperless-ngx (DB on internal SSD; archive -> `/mnt/storage/docs`)
- [ ] (Optional) Deploy Home Assistant on VLAN20 using the VLAN20 -> VLAN30 rule
- [ ] Add all new data paths to Restic; run a backup + restore test
- [ ] **Verify:** upload a photo and a document; restore both from backup

## Phase 9: Media (Jellyfin)

- [ ] Deploy Jellyfin: `/config` and `/cache` on internal SSD; `/mnt/storage/media` read-only
- [ ] Pass `/dev/dri` into the container for Intel Quick Sync
- [ ] Keep library H.264 8-bit 1080p; use Direct Play clients; cap remote bitrate to 4-8 Mbps
- [ ] Publish through Caddy; add proxy IP to Jellyfin "Known Proxies"
- [ ] Add Jellyfin `/config` to Restic
- [ ] **Verify:** TV or phone direct-plays a video with no transcode

## Phase 10: On-Demand AI (Idea)

- [ ] Deploy Open WebUI on VLAN20
- [x] Install Ollama (or llama.cpp / vLLM) on the Desktop (VLAN10, RTX 2080)
- [ ] OpenWrt rule: VLAN20 -> VLAN10 only TCP 11434 + UDP 9 (Wake-on-LAN)
- [ ] Enable Wake-on-LAN; set Desktop to sleep when idle
- [ ] Test: prompt wakes Desktop, gets an answer, Desktop sleeps again
- [ ] **Verify:** no other VLAN20 -> VLAN10 traffic is possible

## Phase 11: Document & Review

- [ ] Finish README: diagram, VLAN/IP table, firewall table, services, backup + restore steps
- [ ] Export sanitized OpenWrt config and compose files (no secrets)
- [ ] Audit: `nmap` from each VLAN, firewall tests, restore test, update status
- [ ] Record lessons learned and known risks
