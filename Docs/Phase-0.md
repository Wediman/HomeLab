# Phase 0: Prepare (SOP)

**Goal:** Gather files and make a recovery plan *before* changing anything.
**Time:** 1-2 hours | **Risk:** Low (nothing is modified yet)
**Rule:** Do not start Phase 1 until every Verify item is checked.

**Official references (always win over this SOP):**
- OpenWrt: Factory Install - https://openwrt.org/docs/guide-quick-start/factory_installation
- OpenWrt: Verify firmware - https://openwrt.org/docs/guide-quick-start/verify_firmware_checksum
- OpenWrt: Release signing - https://openwrt.org/docs/guide-user/security/release_signatures
- Ubuntu: Download Server - https://ubuntu.com/download/server
- Ubuntu: Bootable USB - https://ubuntu.com/os/docs/latest/how-to/installation/create-a-bootable-usb-stick/

---

## 0. Read This First

- Flashing third-party firmware may void the warranty and can brick the router.
- Most bricks come from a wrong image, wrong hardware version, or corrupt download.
- Use Ethernet for flashing. Use Wi-Fi only if the device has no Ethernet option.
- Never cut power during a flash.
- Keep your old internet working until Phase 1 is verified.

---

## 1. What You Need

| Item | Purpose |
|------|---------|
| OpenWrt-compatible router | Router, firewall, Wi-Fi |
| Mini PC / old PC (server) | Runs Ubuntu Server |
| Admin PC | Downloads, flashing, SSH |
| 8 GB+ USB stick | Ubuntu installer |
| 2+ Ethernet cables | Router-to-PC, router-to-server |
| Password manager | Admin passwords, SSH keys |

Buying a new router? OpenWrt suggests at least 16 MB flash and 128 MB RAM.

---

## 2. Identify Your Router

1. Read the label: note **model** and **hardware version** (V1, V2...).
2. Log in to the stock web UI and note the **firmware version**.
3. Save your notes privately:

```text
Router model:        <model>
Hardware version:    <V1 / V2 / ...>
Stock firmware:      <version>
Stock login URL:     <ip>
```

---

## 3. Find the Correct OpenWrt Image

1. Open the OpenWrt **Table of Hardware** and search your model.
2. Confirm your **exact hardware version** is listed. If not, **stop**.
3. Click "View/edit data" to open the device **Techdata** page. Bookmark it.
4. Read the device page's install notes and warnings first.
5. Download the image from the Firmware Selector.
6. Choose a **stable release**. Do not use snapshots for a first install.

Image naming:

| Image | When to use |
|-------|-------------|
| `...factory.bin` / `.img` | First install, flashed from the stock web UI |
| `...sysupgrade.bin` | Upgrading a router already running OpenWrt |
| Other name / custom method | Many devices have no "factory" file. Follow the device page |

---

## 4. Verify the Router Image

Put the image and its release `sha256sums` (plus `sha256sums.asc`) in the same folder.

Step 1, check the signature (proves the checksum file is authentic):

```bash
gpg --with-fingerprint --verify sha256sums.asc sha256sums
# Needs "Good signature" and a fingerprint matching
# the OpenWrt fingerprints page.
```

Step 2, check the image:

```bash
sha256sum -c --ignore-missing sha256sums
```

Windows (PowerShell):

```powershell
Get-FileHash .\<image-file> -Algorithm SHA256
```

Compare the result to the checksum on the download page. If it differs, **do not flash**. Re-download.

---

## 5. Record Your Internet Setup

```text
ISP connection type:   DHCP / PPPoE / Static
PPPoE username:        <only if PPPoE>
Modem mode:            Router / Bridge
Current LAN subnet:    <e.g. 192.168.1.0/24>
```

---

## 6. Back Up Stock Settings

1. In the stock UI, find the settings Save/Backup option (menu names vary).
2. Save the file and screenshot the WAN and Wi-Fi pages.
3. Download the stock firmware file for your exact version from the vendor, in case you need to go back.

---

## 7. Download and Verify Ubuntu Server

1. Go to ubuntu.com/download/server and download the **current LTS** live server ISO.
2. Download `SHA256SUMS` and `SHA256SUMS.gpg` from the same release page.
3. Verify the checksum:

```bash
sha256sum -c SHA256SUMS --ignore-missing
# Expected: <iso-filename>: OK
```

4. (Recommended) Verify the signature by following Ubuntu's "Create a bootable USB stick" guide.

---

## 8. Create the USB Installer

**Warning:** this erases the stick. Confirm the device name first.

Easiest, any OS: use **balenaEtcher** or **Rufus**, or Ubuntu's `isoimagewriter`.

Linux command line:

```bash
lsblk                                  # identify the USB, e.g. /dev/sdX
sudo umount /dev/sdX* 2>/dev/null
sudo dd if=<ubuntu-iso-file> of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

Wrong `/dev/sdX` can wipe your main disk. Check the size in `lsblk`.

---

## 9. Recovery Plan

- [ ] I read the device page's recovery / unbrick section.
- [ ] I can set a static IP on my admin PC (OpenWrt default: `192.168.1.1`).
- [ ] I have a wired PC and an Ethernet cable.
- [ ] I saved the stock firmware file.
- [ ] I have a second device (phone) with internet access during the work.

---

## 10. Write Your IP Plan

Example only:

| VLAN | Name | Subnet | Trust |
|------|------|--------|-------|
| 10 | Admin | 10.10.10.0/24 | High |
| 20 | Server | 10.10.20.0/24 | High |
| 30 | IoT | 10.10.30.0/24 | Low |
| 40 | Home | 10.10.40.0/24 | Medium |
| 50 | Guest | 10.10.50.0/24 | Untrusted |

Do not overlap your ISP modem's subnet or any VPN subnet.

---

## 11. Credential Storage

1. Create a password vault. Store router, Wi-Fi, server, and SSH passphrase secrets there.
2. Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "homelab-admin"
```

Never share the private key (the file without `.pub`).

---

## Verify (Pass Before Phase 1)

- [ ] Router model and hardware version recorded
- [ ] Version confirmed in the OpenWrt Table of Hardware
- [ ] Device install notes read
- [ ] Image downloaded; signature good; checksum matches
- [ ] Stock config and stock firmware saved; ISP type recorded
- [ ] Ubuntu ISO checksum matches; USB installer created
- [ ] Recovery steps read; wired PC ready
- [ ] IP plan and credential vault done

**Next:** Phase 1, Flash OpenWrt.
