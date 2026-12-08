# Phase 2: VLANs, Wi-Fi, and Firewall in LuCI (SOP)

**Goal:** Split the network into 5 isolated VLANs with default-deny firewall rules.
**Time:** 2-3 hours | **Risk:** High (a mistake can lock you out)
**Requires:** Phase 1 Verify passed.
**Method:** LuCI web UI only. Stage everything with **Save**, then apply once at the end.

**Official references:**
- VLAN: https://openwrt.org/docs/guide-user/network/vlan/switch_configuration
- Firewall: https://openwrt.org/docs/guide-user/firewall/firewall_configuration

---

## 0. Design (example values)

| VLAN | Name | Subnet | Gateway | Connection |
|------|------|--------|---------|------------|
| 10 | desktop | 10.10.10.0/24 | 10.10.10.1 | Wired LAN1 |
| 20 | server | 10.10.20.0/24 | 10.10.20.1 | Wired LAN2 |
| 30 | iot | 10.10.30.0/24 | 10.10.30.1 | 2.4 GHz Wi-Fi |
| 40 | home | 10.10.40.0/24 | 10.10.40.1 | 5 GHz Wi-Fi |
| 50 | guest | 10.10.50.0/24 | 10.10.50.1 | 5 GHz guest Wi-Fi |
| 1 | lan (rescue) | 192.168.1.0/24 | 192.168.1.1 | Wired LAN4 (temporary) |

Forwarding plan (zone -> allowed destination zones):

| Zone | Allow forward to |
|------|------------------|
| desktop | wan, iot |
| server | wan, iot |
| home | wan, iot |
| iot | wan |
| guest | wan |

Everything else between zones stays blocked.

Your port names (LAN1-LAN4) and radio names may differ. Match what LuCI shows.

---

## 1. Safety Rules

- Plug the admin PC into **LAN4** (the rescue port) for the whole setup. Do not use LAN1 until Section 9.
- Use **Save** while editing. Use **Save & Apply** only once, in Section 8.
- Leave "Apply unchecked" off. Without it, LuCI auto-reverts if the browser loses the router.
- Take a backup first: **System > Backup / Flash Firmware > Generate archive**.
- If you get locked out: wait for the auto-revert, otherwise use OpenWrt failsafe mode from your device page.

---

## 2. Enable VLAN Filtering and Create VLANs

1. Go to **Network > Interfaces > Devices** tab.
2. On `br-lan`, click **Configure**.
3. Open the **Bridge VLAN filtering** tab.
4. Tick **Enable VLAN filtering**.
5. Click **Add** six times and create VLAN IDs: `1`, `10`, `20`, `30`, `40`, `50`.
6. Set the port columns:

| VLAN | lan1 | lan2 | lan3 | lan4 |
|------|------|------|------|------|
| 1 | not member | not member | not member | Untagged + **Primary VLAN** |
| 10 | Untagged + **Primary VLAN** | not member | not member | not member |
| 20 | not member | Untagged + **Primary VLAN** | not member | not member |
| 30, 40, 50 | not member | not member | not member | not member |

7. Click **Save** in the dialog (not Save & Apply).

Notes:
- A port can be Untagged in only one VLAN.
- VLANs 30, 40, and 50 have no wired ports. Wi-Fi joins them in Section 6.
- Unused LAN3 carries no traffic until you assign it.

---

## 3. Move the Old LAN to VLAN 1

1. Go to **Network > Interfaces** > `LAN` > **Edit**.
2. On **General Settings**, change **Device** to `br-lan.1`.
3. Leave the address as `192.168.1.1`. Click **Save**.

---

## 4. Create the Five VLAN Interfaces

Repeat for each row: `desktop` (br-lan.10), `server` (br-lan.20), `iot` (br-lan.30), `home` (br-lan.40), `guest` (br-lan.50).

1. **Network > Interfaces > Add new interface...**
2. **Name:** `desktop` | **Protocol:** Static address | **Device:** `br-lan.10`. Click **Create interface**.
3. **General Settings:**
   - IPv4 address: `10.10.10.1`
   - IPv4 netmask: `255.255.255.0`
   - Leave the gateway empty.
4. **Firewall Settings** tab: in *Create / Assign firewall-zone*, choose **custom** and type the same name (`desktop`).
5. **DHCP Server** tab: click **Set up DHCP Server**. On General Setup use Start `100`, Limit `100`, Lease time `12h`.
6. Click **Save**.

Use the matching device and IP for each: `10.10.20.1`, `10.10.30.1`, `10.10.40.1`, `10.10.50.1`.

---

## 5. Firewall Zones and Forwarding

Go to **Network > Firewall > General Settings > Zones**. Edit each zone and set:

| Zone | Input | Output | Forward | Allow forward to destination zones |
|------|-------|--------|---------|------------------------------------|
| desktop | accept | accept | reject | wan, iot |
| server | reject | accept | reject | wan, iot |
| iot | reject | accept | reject | wan |
| home | reject | accept | reject | wan, iot |
| guest | reject | accept | reject | wan |

Leave **Allow forward from source zones** empty to avoid duplicate rules. Masquerading and MSS clamping stay only on `wan`. Click **Save**.

Why this works: `Input` controls access to the router itself, so only `desktop` can manage it. `Forward` set to reject blocks traffic between interfaces inside a zone. Forwardings are one-way, and reply traffic is allowed automatically.

---

## 6. Traffic Rules

Go to **Network > Firewall > Traffic Rules > Add**. Create these:

**Router DHCP and DNS (temporary until Phase 5).** Make one pair of rules for each of `server`, `iot`, `home`, `guest`. Use **Clone** to speed it up.

| Name | Protocol | Source zone | Destination zone | Dest. port | Action |
|------|----------|-------------|------------------|------------|--------|
| Allow-DHCP-`<zone>` | UDP | `<zone>` | Device (input) | 67 | Accept |
| Allow-DNS-`<zone>` | TCP + UDP | `<zone>` | Device (input) | 53 | Accept |

**Desktop to Server:**

| Name | Protocol | Source | Destination | Dest. address | Dest. port | Action |
|------|----------|--------|-------------|---------------|------------|--------|
| Desktop-to-Server | TCP | desktop | server | 10.10.20.0/24 | 22 443 | Accept |
| Desktop-to-Server-Ping | ICMP (echo-request) | desktop | server | 10.10.20.0/24 | n/a | Accept |

Phase 3 will narrow the destination to the server's single reserved address.

Click **Save** after the last rule.

---

## 7. Wi-Fi

Go to **Network > Wireless**. Phase 1 left the radios disabled.

1. For **each radio**, click **Edit**. Under **Device Configuration > Advanced Settings**, set the **Country Code**. Save.
2. **2.4 GHz radio** > existing SSID > **Edit**:
   - General: Mode `Access Point`, ESSID `<IOT-SSID>`, Network: tick **only** `iot` (untick `lan`).
   - Wireless Security: `WPA2-PSK`, strong key. (Many IoT devices lack WPA3.)
3. **5 GHz radio** > existing SSID > **Edit**:
   - ESSID `<HOME-SSID>`, Network: **only** `home`.
   - Security: `WPA2-PSK/WPA3-SAE Mixed Mode`, strong key.
4. **5 GHz radio** > **Add**:
   - ESSID `<GUEST-SSID>`, Mode `Access Point`, Network: **only** `guest`.
   - Security: `WPA2-PSK/WPA3-SAE Mixed Mode`, strong key.
   - **Advanced Settings:** tick **Isolate Clients**.
5. Click **Enable** on each radio and **Save**.

Use unique passwords from your vault. The 5 GHz radio may take 1-10 minutes to start (radar scan).

---

## 8. Router Access and Cleanup

1. **System > Administration > SSH-Keys** tab: paste your public key (`id_ed25519.pub`).
2. Open a second terminal and confirm key login works before the next step:

```bash
ssh root@192.168.1.1
```

3. **SSH Access** tab: untick **Password authentication** and **Allow root logins with password**. Save.
4. **System > Software > Installed** tab: filter for `upnp` and `wps`. If a package appears, remove it.
5. Now apply everything. Click the **Unsaved Changes** banner, review it, then **Save & Apply**.
6. LuCI shows a confirmation countdown. If you can still reach `192.168.1.1`, click **Apply and keep settings**. If not, wait for the auto-revert.

---

## 9. Move to the Real Admin Port

1. Move the admin PC cable from **LAN4** to **LAN1**.
2. Renew DHCP:

```bash
# Linux
sudo dhclient -r && sudo dhclient
# Windows (PowerShell, as admin)
ipconfig /release ; ipconfig /renew
```

3. Confirm the PC gets `10.10.10.x`, then open `http://10.10.10.1` and log in.
4. Back up: **System > Backup / Flash Firmware > Generate archive**.

Optional hardening, after every test below passes: remove the rescue path.
**Network > Interfaces > Devices > br-lan > Bridge VLAN filtering**: delete VLAN 1 and set `lan4` to VLAN 10 (Untagged), then delete the `LAN` interface. After that, failsafe mode is your only fallback.

---

## Verify (Pass Before Phase 3)

| Test | From | Expected |
|------|------|----------|
| Internet | Desktop (VLAN10) | Works |
| Router admin | Desktop | Web UI and SSH work |
| Router admin | Phone on Home Wi-Fi | **Fails** |
| Guest to other VLANs | Guest device pings `10.10.10.1`...`10.10.40.x` hosts | **Fails** |
| Guest isolation | Two guest devices | Cannot reach each other |
| Guest internet | Guest device | Works |
| IoT to Home | IoT device pings a Home device | **Fails** |
| Home to IoT | Home device pings an IoT device | Works |
| Desktop to Server | Desktop to a temp laptop on LAN2 | Ping/SSH works |
| Wi-Fi subnets | Phones | IoT = 10.10.30.x, Home = 10.10.40.x, Guest = 10.10.50.x |

- [ ] 5 VLANs with interfaces, DHCP, and a firewall zone each
- [ ] LAN1 = VLAN10, LAN2 = VLAN20
- [ ] 2.4 GHz -> VLAN30, 5 GHz -> VLAN40, guest SSID -> VLAN50 with isolation
- [ ] Router admin reachable from VLAN10 only; SSH key login works
- [ ] WPS/UPnP absent; WPA2/WPA3 with strong passwords
- [ ] Backup saved after the last working change

**Next:** Phase 3, Install Ubuntu Server.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Lost router access | Wait for auto-revert; else failsafe mode |
| PC gets no `10.10.10.x` | Renew DHCP; check cable is in LAN1; recheck VLAN 10 on `lan1` is Untagged + Primary |
| Wi-Fi joins but no internet | Check the SSID's Network value and the zone's forward-to-`wan` setting |
| 5 GHz Wi-Fi missing | Wait 1-10 min; confirm the country code |
| A VLAN gets no DHCP | Check the interface's DHCP Server tab and the Allow-DHCP rule for that zone |
