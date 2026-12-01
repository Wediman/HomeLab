## Roadmap

### ✅ Done
- [x] OpenWrt on ASUS RT-AX1800S with 5 isolated VLANs
- [x] Default-deny inter-VLAN firewall policy
- [x] Dockerized services: Wazuh, AdGuard Home, Caddy, Vaultwarden,
      Uptime Kuma, Dozzle
- [x] TLS for Vaultwarden via Caddy, restricted to VLAN10
- [x] Network-wide DNS filtering through AdGuard

### 🔧 Phase 2: Make it reliable and visible
- [ ] Fix router → Wazuh log forwarding (and document the fix)
- [ ] Back up Vaultwarden and router configs, then test a restore
- [ ] Back up the OpenWrt config before every change
- [ ] Commit sanitized configs and the network diagram to this repo
- [ ] Write a first Wazuh detection example (e.g. blocked inter-VLAN traffic)

### 🚀 Phase 3: Expand
- [ ] Tailscale VPN for secure remote access
- [ ] Wazuh agents on the server and desktop
- [ ] Custom Wazuh alert rules for firewall events
- [ ] Docker Compose cleanup, with secrets in `.env` files that are not committed

### 🔮 Phase 4: Automate and experiment
- [ ] Ansible playbook to rebuild the server stack
- [ ] AI-assisted alert triage, starting with summarizing Wazuh alerts
- [ ] Add an IDS such as Suricata
