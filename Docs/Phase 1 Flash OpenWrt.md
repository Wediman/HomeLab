# Phase 1: Flash OpenWrt (SOP)

**Goal:** Replace stock firmware with OpenWrt and get basic internet working.
**Time:** 1 hour | **Risk:** Medium (a bad flash can brick the router)
**Requires:** Phase 0 Verify checklist fully passed.

**Official references (always win over this SOP):**
- Factory install: https://openwrt.org/docs/guide-quick-start/factory_installation
- Troubleshooting: https://openwrt.org/docs/guide-quick-start/checks_and_troubleshooting

---

## 0. Read This First

- Use Ethernet to flash. Never flash over Wi-Fi unless the device has no Ethernet.
- Do not unplug power or press buttons while flashing. It can take several minutes.
- The router reboots by itself when done.
- **After flashing, Wi-Fi is usually disabled.** You must connect by Ethernet.
- Keep your old router/modem online so you can read guides and download updates.
- If your device page has no "factory" image (about 70% of devices), follow the device-specific install steps on its Techdata/device page instead of Section 3.

---

## 1. Pre-Flash Checks

- [ ] Phase 0 image checksum matches (re-run if unsure)
- [ ] Image matches your exact model and hardware version
- [ ] Stock settings backed up
- [ ] Device page install notes re-read
- [ ] Recovery steps known

Re-check the image:

```bash
sha256sum -c --ignore-missing sha256sums
```

---

## 2. Connect the Hardware

1. Power on the router.
2. Plug the admin PC into a **LAN** port (not WAN) with Ethernet.
3. Disable the admin PC's Wi-Fi so it does not use the old network.
4. Leave the router's WAN port **unplugged** for now. (This avoids IP conflicts during the flash.)

---

## 3. Flash the Firmware

1. Log in to the stock web UI.
2. Open the firmware upgrade page (often *Administration > Firmware Upgrade*).
3. Select the OpenWrt **factory** image.
4. Start the upgrade and **wait**. Do not refresh or close the browser.
5. Wait until the router reboots by itself. Give it 5 minutes after the lights settle.

If nothing responds after 10 minutes, go to Section 10 (If Something Goes Wrong).

---

## 4. Set the Admin PC's Network

OpenWrt gives out addresses by DHCP, so the PC should get one automatically. If it does not:

```text
Set the PC to obtain an IP automatically (DHCP).
Fallback: static IP 192.168.1.10, mask 255.255.255.0, gateway 192.168.1.1
```

Renew the address:

```bash
# Linux
sudo dhclient -r && sudo dhclient
# Windows (PowerShell, as admin)
ipconfig /release ; ipconfig /renew
```

Test that the router answers:

```bash
ping 192.168.1.1
```

---

## 5. First Login and Set Password

1. Browse to `http://192.168.1.1` (LuCI web UI).
2. Log in as `root` and leave the password **empty**.
3. LuCI automatically prompts you to set a new password. Enter a strong password and save it in your password vault.
4. Click **Save**, then log in again with the new password.

If no prompt appears, set it manually:
**System > Administration > Router Password**, then **Save & Apply**.

Optional, via SSH:

```bash
ssh root@192.168.1.1
passwd
```

Snapshot builds do not enable the web UI by default, so use SSH if you flashed one.

---

## 6. Wi-Fi Is Off by Default

After a fresh flash the radios are normally disabled. Leave them off for now. Phase 2 sets up Wi-Fi per VLAN.

Check the state (optional):

```bash
ssh root@192.168.1.1
uci show wireless | grep disabled
```

Output with `disabled='1'` means the radio is off. This is expected.

To enable Wi-Fi later, set your **country code** first:
**Network > Wireless > Edit radio > Device Configuration > Advanced Settings > Country Code**

Then click **Enable**. A 5 GHz radio may take 1-10 minutes to start while it scans for radar.

---

## 7. Basic System Setup

In **System > System**:

1. Set **Hostname** (e.g. `router`).
2. Set **Timezone**.
3. Confirm NTP time sync is on in the **Time Synchronization** tab.
4. Save & Apply.

---

## 8. Connect to the Internet (WAN)

1. Plug the WAN port into your modem or old router's LAN port.
2. **Check for a subnet clash:** if the upstream network is also `192.168.1.x`, change OpenWrt's LAN address first:

```bash
ssh root@192.168.1.1
uci set network.lan.ipaddr='192.168.8.1'
uci commit network
/etc/init.d/network restart
# Reconnect at the new address (renew your PC's DHCP lease)
```

3. Go to **Network > Interfaces > WAN > Edit**.
4. Choose the protocol you recorded in Phase 0:
   - **DHCP client** (most common)
   - **PPPoE** (enter your ISP username and password)
5. Save & Apply.
6. Test:

```bash
ping -c 4 openwrt.org
```

You want 0% packet loss. Also try the web UI under **Network > Diagnostics**.

---

## 9. Update Packages and Back Up

Check which package manager you have:

```bash
which apk opkg
```

Newer releases (`apk`):

```bash
apk update
apk upgrade
```

Older releases (`opkg`). Do not blanket-upgrade all packages on these.

```bash
opkg update
```

Back up the config in the web UI at **System > Backup / Flash Firmware > Generate archive**, or via SSH:

```bash
ssh root@192.168.1.1 "sysupgrade -b /tmp/backup.tar.gz"
scp root@192.168.1.1:/tmp/backup.tar.gz ./router-backup-phase1.tar.gz
```

---

## 10. If Something Goes Wrong

| Symptom | What to do |
|---------|------------|
| No response after 10 min | Power-cycle once; retry `ping 192.168.1.1` with a static PC IP |
| Can't reach `192.168.1.1` | Check the cable is in a LAN port; set PC static IP in 192.168.1.x |
| No Wi-Fi network visible | Expected after flashing; use Ethernet. Enable Wi-Fi later (Section 6) |
| No password prompt | Set it at System > Administration, or run `passwd` over SSH |
| No internet | Check WAN protocol; check for a subnet clash (Section 8) |
| Wi-Fi up but no access | Ensure the wireless network is attached to a defined interface |
| Still stuck | Run `logread` over SSH; follow the device page's recovery section |

---

## Verify (Pass Before Phase 2)

- [ ] Router boots OpenWrt and `192.168.1.1` (or your new address) loads
- [ ] New root password set and saved in the vault
- [ ] Wi-Fi confirmed off (expected) and country code noted for Phase 2
- [ ] Hostname, timezone, and NTP set
- [ ] WAN working: `ping openwrt.org` shows 0% loss
- [ ] Admin PC has internet through the router
- [ ] Config backup saved

**Next:** Phase 2, VLANs, Wi-Fi, and Firewall.
