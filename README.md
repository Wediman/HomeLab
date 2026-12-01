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
