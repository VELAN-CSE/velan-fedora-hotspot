# Velan Fedora Hotspot

A design and operating guide for a Fedora Linux Wi-Fi hotspot that uses a
separate virtual access-point interface (`ap0`) while keeping a Wi-Fi client
connection (`wlp2s0`) available when the wireless adapter and driver support
that combination. The hotspot uses `10.42.0.1/24` as its local network and can
also provide Internet access through a wired Ethernet uplink.

> **Repository status:** This checkout currently contains documentation only.
> It does not include the manager programs, systemd or udev files, GNOME
> extension, configuration templates, or installer/uninstaller described
> below. As a result, this checkout cannot install or run the hotspot yet.
> The behavior and commands in this guide describe the intended system; verify
> them against the packaged implementation and your Fedora version before
> deploying it.

## Contents

- [1. Architecture & Security](#1-architecture--security)
- [2. Executable Setup Commands](#2-executable-setup-commands)
- [3. Verification & Recovery Commands](#3-verification--recovery-commands)
- [Detailed troubleshooting guide](docs/TROUBLESHOOTING.md)

## 1. Architecture & Security

### Why this exists

The built-in GNOME Wi-Fi hotspot is useful for simple, temporary sharing, but
falls short for persistent use: it can disable the active client Wi-Fi
connection, may reset credentials across sessions, and does not provide
persistent MAC blocking or a live connected-device list.

This design runs an independent virtual access point (`ap0`) at
`10.42.0.1/24`. It can share wired Ethernet such as `enp3s0f4u2`, or run
concurrently with a Wi-Fi client interface such as `wlp2s0` when the adapter
and driver support that combination.

The names `wlp2s0` and `enp3s0f4u2` are examples, not universal interface
names. Determine the actual names on each computer before configuring the
system.

### System architecture

```mermaid
flowchart LR
    Clients["Hotspot clients<br/>10.42.0.0/24"] --> AP["ap0<br/>10.42.0.1/24"]
    AP --> Hostapd["hostapd<br/>WPA2 access point"]
    AP --> DNS["dnsmasq<br/>DHCP"]
    NM["NetworkManager"] -. "udev marks ap0 unmanaged" .-> AP
    Manager["GTK4 / Libadwaita manager"] --> Service["velan-hotspot.service"]
    Extension["GNOME Quick Settings toggle"] --> Manager
    Service --> AP
    Service --> Firewall["firewalld trusted zone<br/>IPv4 forwarding"]
    Firewall --> Docker["iptables DOCKER-USER<br/>forward accepts"]
    AP --> Uplink{"Internet uplink"}
    Uplink --> WiFi["wlp2s0<br/>same supported channel"]
    Uplink --> Wired["Wired Ethernet<br/>e.g. enp3s0f4u2"]
```

### System component and file map

These are the roles of the intended installed components. They are not
present in this documentation-only checkout.

| Component | Intended role |
|---|---|
| `/usr/local/sbin/velan-hotspot` | Start/stop orchestration for the virtual AP, hostapd, DHCP, and network setup. |
| `/usr/local/sbin/velan-hotspot-manager` | Narrow privileged helper for hotspot runtime operations requested by the GUI. |
| `/usr/local/sbin/velan-hotspot-config` | Validate and safely apply hotspot settings such as SSID, passphrase, and client limit. |
| `/usr/local/bin/velan-hotspot-manager-gui` | GTK4 / Libadwaita user interface for status, clients, configuration, blocking, and QR display. |
| `/etc/systemd/system/velan-hotspot.service` | systemd unit that manages hotspot lifecycle and startup/shutdown integration. |
| `/etc/udev/rules.d/99-velan-ap0-unmanaged.rules` | udev rule that marks `ap0` unmanaged by NetworkManager. |
| `/etc/sudoers.d/velan-hotspot` | Least-privilege policy for the two privileged helper commands only. |
| `~/.local/share/gnome-shell/extensions/velan-hotspot-toggle@local/` | GNOME Shell Quick Settings extension that exposes hotspot state and launches the GUI. |
| `/etc/hostapd/hostapd.conf` | Private hostapd configuration containing the hotspot credentials. |
| `/etc/hostapd/deny_mac.txt` | Local persistent deny list; do not publish because it may contain identifying MAC addresses. |

### Virtual access point and NetworkManager

The design creates an AP-type interface on the wireless device:

```sh
sudo iw dev wlp2s0 interface add ap0 type __ap
```

A udev rule marks the interface unmanaged so NetworkManager does not
reconfigure it:

```udev
SUBSYSTEM=="net", ACTION=="add|change", KERNEL=="ap0", ENV{NM_UNMANAGED}="1"
```

The service is responsible for setting up the interface address and bringing
up the AP and DHCP services. Interface creation and teardown must be
coordinated with the wireless driver; do not run the `iw` command repeatedly
against an already-existing `ap0`.

### Channel synchronization and adapter limits

One physical radio generally cannot use different channels for its station
and AP interfaces at the same time. The manager inspects the active Wi-Fi
link with `iw dev wlp2s0 link` and selects the corresponding AP channel. If
`wlp2s0` is disconnected, the design defaults to 2.4 GHz channel 6.

The reported `#channels <= 1` constraint means the interfaces must share a
channel; it does not mean every adapter can operate in AP and station modes
simultaneously. Check the adapter's supported interface combinations and
driver behavior. If the driver cannot support the requested combination, use
a separate Wi-Fi adapter or a wired uplink.

### DHCP, forwarding, firewall, and Docker

The example DHCP pool is `10.42.0.10` through `10.42.0.250`, with 12-hour
leases. The DHCP service is bound to `ap0`. Clients use `10.42.0.1` as their
local gateway.

The intended firewall integration:

1. Adds `ap0` to firewalld's `trusted` zone.
2. Enables IPv4 forwarding.
3. Inserts accept rules at the top of iptables' `DOCKER-USER` chain, where
   needed, to keep Docker's forwarding policy from dropping hotspot client
   traffic.

Forwarding alone does not guarantee Internet access: routing, NAT/masquerading,
firewalld policy, and the selected uplink must also be configured correctly.
The exact rules depend on the packaged implementation and the host's network
configuration. Review the generated rules before applying them, especially on
hosts with custom firewall or container networking policies.

### GNOME Shell extension

The planned extension ID is `velan-hotspot-toggle@local`, for GNOME Shell
45–51+. It provides an independent `QuickMenuToggle`, a live connected-client
list, and a way to open the hotspot manager. Collision-free GObject type names
are required when registering extension classes.

Before launching the GUI, the extension closes Quick Settings with
`Main.panel.closeQuickSettings()`. This is intended to let the manager window
receive focus promptly under Wayland.

GNOME Shell extension APIs can change between Shell releases. Confirm
compatibility with the installed GNOME version rather than assuming that a
version-range declaration guarantees runtime compatibility.

### GTK4 / Libadwaita manager

The planned GTK4 / Libadwaita manager GUI provides:

- Live hotspot status polling.
- A connected-device view with hostname, IP address, and MAC address.
- One-click MAC blocking through the hostapd control interface and
  `/etc/hostapd/deny_mac.txt`.
- SSID, passphrase, and maximum-client configuration.
- A centered modal `Adw.Window` for displaying a Wi-Fi QR code.

The QR payload follows the common Wi-Fi QR format:

```text
WIFI:T:WPA;S:<SSID>;P:<passphrase>;H:false;;
```

It is intended to be generated with `qrencode`; temporary PNG images should
be removed after use. Anyone who can scan or photograph the QR code can obtain
the hotspot credentials, so share it only with trusted users.

### Hardware and network requirements

The intended target is Fedora Linux with:

- A Wi-Fi adapter and driver supporting AP mode (`nl80211`) and the desired
  concurrent interface combination.
- A working `wlp2s0`-style station interface or a separately configured
  wired Internet uplink.
- A supported GNOME Shell version if using the Quick Settings extension.
- Administrative access to install packages, create system services, and
  configure firewall rules.

The planned runtime dependencies include `hostapd`, `dnsmasq`, `iw`,
`qrencode`, GTK4, Libadwaita, Python GObject bindings, firewalld, and
iptables. Package names and availability can differ by Fedora release.

Useful initial checks:

```sh
cat /etc/fedora-release
ip -brief link
iw list
iw dev
nmcli device status
```

Check `iw list` for supported interface modes and valid interface
combinations. A successful `iw dev ... interface add` is not proof that
concurrent AP and station operation will remain stable under load.

### Security model

The intended security model is least privilege:

- The sudoers policy should grant passwordless privilege only for the
  `velan-hotspot-manager` and `velan-hotspot-config` commands, with no broad
  shell, editor, or wildcard command access.
- GUI-to-privileged-helper credentials should be passed through standard
  input rather than process arguments, avoiding exposure in tools such as
  `ps`.
- Input validation should strictly constrain SSIDs, WPA2 passphrases, MAC
  addresses, and station limits before writing configuration or invoking
  privileged operations.
- `/etc/hostapd/hostapd.conf` contains a secret and should be mode `0600`.
  The deny list contains potentially identifying MAC addresses and should
  not be published.
- Public examples must contain placeholders only. Never commit live
  credentials, client identifiers, local backups, or generated QR images.

These are design requirements, not verified properties of the current
documentation-only checkout. Audit the actual installer, privileged helper
argument handling, file permissions, and firewall changes before deployment.

## 2. Executable Setup Commands

### Installation and initial setup

**Installation is not available from this documentation-only checkout.**
There is currently no `install.sh`, service unit, executable manager, GNOME
extension, or configuration template to install. Do not run installer
commands copied from this guide until those files are present and reviewed.
The steps below are the intended deployment sequence for a complete,
reviewed package; they will fail in this documentation-only checkout.

> [!CAUTION]
> The `cp` command below overwrites `/etc/hostapd/hostapd.conf`. Use it only
> for a fresh setup when no local configuration needs to be preserved. Back up
> and review an existing configuration before replacing it.

```bash
# 1. Install Fedora system dependencies
sudo dnf install -y hostapd dnsmasq iw qrencode gtk4 libadwaita python3-gobject firewalld iptables

# 2. Run the repository installer (deploys binaries, systemd unit, udev rule, sudoers, and GNOME extension)
chmod +x install.sh
./install.sh

# 3. Configure initial Wi-Fi credentials (if setting up from scratch)
sudo cp config/hostapd.conf.example /etc/hostapd/hostapd.conf
sudo chmod 0600 /etc/hostapd/hostapd.conf
sudo touch /etc/hostapd/deny_mac.txt

# 4. Reload system daemons and start the hotspot service
sudo udevadm control --reload-rules
sudo systemctl daemon-reload
sudo systemctl start velan-hotspot.service

# 5. Enable the GNOME Quick Settings extension (if not already active)
gnome-extensions enable velan-hotspot-toggle@local
```

The intended packaging workflow is:

1. Review the installer and source files before granting them root access.
2. Install the required Fedora packages through the supported package
   manager.
3. Install the manager programs, systemd unit, udev rule, sudoers policy, and
   GNOME extension with their documented ownership and permissions.
4. Create `/etc/hostapd/hostapd.conf` and
   `/etc/hostapd/deny_mac.txt` only if they do not already exist. Preserve
   existing local configuration.
5. Validate any sudoers policy with `visudo` before relying on it, then reload
   systemd and udev rules as appropriate.
6. Review firewall, forwarding, and uplink behavior before enabling the
   service.
7. Test startup, shutdown, client connectivity, and recovery on the target
   machine before relying on the hotspot.

Do not overwrite an existing hostapd configuration automatically. Protect
the live configuration because it contains the hotspot passphrase.

### Configuration and everyday use

#### SSID, passphrase, and client limit

The intended hostapd configuration includes these settings:

```ini
interface=ap0
driver=nl80211
ssid=YourHotspotName
hw_mode=g
channel=6
wpa=2
wpa_passphrase=<choose-a-unique-passphrase>
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
macaddr_acl=0
deny_mac_file=/etc/hostapd/deny_mac.txt
max_num_sta=10
```

Use a unique SSID and a strong WPA2 passphrase. The example values are
illustrative only; do not deploy the example name or a publicly known sample
password. Keep the actual hostapd file private and restrict its permissions
(the intended mode is `0600`). The passphrase should not appear in command-line
arguments, shell history, screenshots, logs, or public repository files.

The DHCP service is intended to bind to `ap0`, using a pool such as:

```ini
interface=ap0
bind-interfaces
dhcp-range=10.42.0.10,10.42.0.250,12h
```

Change settings using the manager when available, or follow the packaged
configuration/restart procedure. Do not edit a live configuration and assume
that hostapd has loaded it; use the supported reload or restart operation.

#### Blocking and unblocking clients

Use the manager's client list and blocking control when available. It should
identify a client by its MAC address and update the hostapd deny list, then
apply the change to active hostapd state. Verify that both the persistent
deny-list entry and the live hostapd ACL have changed.

MAC filtering is not strong authentication: MAC addresses can be spoofed.
Use WPA2 and a strong passphrase as the primary access control. Only add
addresses you have verified; avoid publishing client MAC addresses.

#### Joining with a QR code

Open the manager's QR-code dialog, check that the SSID is correct, and show
the code only to intended guests. The QR code encodes the Wi-Fi passphrase.
Close the dialog when finished, and do not save or share a screenshot.

## 3. Verification & Recovery Commands

### Verification checklist

Run these checks after installation. Expected output is indicative; exact
formatting varies by Fedora, systemd, GNOME, and iptables version.

| Layer | Command to run | Expected result |
|---|---|---|
| systemd service | `systemctl is-active velan-hotspot.service` | `active` |
| Virtual AP interface | `ip -4 addr show ap0` | Interface is `UP` and has `inet 10.42.0.1/24`. |
| RF-kill radio state | `rfkill list wifi` | `Soft blocked: no` and `Hard blocked: no`. |
| firewalld zone | `sudo firewall-cmd --zone=trusted --query-interface=ap0 && echo "OK"` | `OK` (the query exits with status 0). |
| Docker NAT rules | `sudo iptables -L DOCKER-USER -v -n` | Intended `ACCEPT` rules for forwarding between `ap0` and the upstream are present. |
| sudoers policy | `sudo visudo -c -f /etc/sudoers.d/velan-hotspot` | Policy parses successfully (typically `parsed OK`). |
| GNOME extension | `gnome-extensions info velan-hotspot-toggle@local` | `Enabled: Yes` and `State: ACTIVE` (wording may vary by GNOME release). |
| Extension logs | `journalctl -b _COMM=gnome-shell --since "10 minutes ago" --no-pager \| grep -i "velan-hotspot"` | No error or warning lines. The command can also show normal informational log lines. |
| GUI Python syntax | `python3 -m py_compile /usr/local/bin/velan-hotspot-manager-gui && echo "GUI OK"` | `GUI OK`. If the cache directory is not writable, run with appropriate privilege or set `PYTHONPYCACHEPREFIX` to a writable directory. |

The `DOCKER-USER` check applies when Docker is installed and uses that chain.
An absent chain is not proof that the hotspot firewall is correct or broken;
inspect the active firewall backend and routing path. A successful service
check also does not by itself prove clients can obtain DHCP leases or reach
the Internet.

### MT7902 emergency recovery

> [!CAUTION]
> The PCIe reset may disconnect devices and the ASUS EC reset powers off the
> entire computer. Confirm the PCI address locally, save work, and do not run
> these steps remotely if you would lose access. The PCI address below is
> machine-specific.

If `wlp2s0` disappears with `mt7921e` errors such as `driver own failed` or
`Failed to get patch semaphore`, follow the stages in order and stop once the
interface returns:

```bash
# Step 1: Stop the hotspot service
sudo systemctl stop velan-hotspot.service

# Step 2: Attempt PCIe bus remove and rescan (replace 0000:02:00.0 if your bus ID differs)
echo 1 | sudo tee /sys/bus/pci/devices/0000:02:00.0/remove
sleep 2
echo 1 | sudo tee /sys/bus/pci/rescan
sleep 2
ip link show wlp2s0

# Step 3: If wlp2s0 is still missing, run an ASUS EC 60-second hard reset:
#   1) Run: systemctl poweroff
#   2) Unplug AC charger and all USB cables/adapters
#   3) Hold the physical Power button continuously for 60 seconds, wait 10s, and boot up

# Step 4: Once wlp2s0 is back, reset the failed flag and start the hotspot
sudo systemctl reset-failed velan-hotspot.service
sudo systemctl start velan-hotspot.service
```

For detailed cautions, symptoms, and the full physical recovery procedure,
see [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

### Preventive workflow

Do not toggle the global GNOME **Wi-Fi** switch (RF-kill) while `ap0` is
active on affected MT7902 systems. When using wired Ethernet, keep the global
radio on and use **Disconnect** on the Wi-Fi network instead:

```sh
nmcli device disconnect wlp2s0
```

## License

No license has been added in this documentation-only checkout. Until a
license is selected and included, do not assume that the repository grants
permission to redistribute or modify its contents.
