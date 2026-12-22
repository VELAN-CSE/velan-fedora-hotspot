# Troubleshooting

This guide covers the documented Velan Fedora Hotspot design. The current
checkout contains documentation only; the named service, programs, and
extension are not included here. Commands that refer to them apply only after
the corresponding files have been packaged and installed.

## Before troubleshooting

Record the Fedora release, kernel, adapter, interface names, and current
service state:

```sh
cat /etc/fedora-release
uname -r
lspci -nnk | grep -A4 -i network
ip -brief link
iw dev
nmcli device status
systemctl status velan-hotspot.service
```

Do not assume that `wlp2s0`, PCI address `0000:02:00.0`, or the service state
shown in examples matches your computer. Substitute verified values where
appropriate.

## 1. Architecture & Security Context

### MediaTek MT7902 (`14c3:7902`, `mt7921e`) firmware lockups

#### Symptoms

On some systems using the MediaTek MT7902 wireless adapter and `mt7921e`
driver, changing the global Wi-Fi radio state while the virtual AP is active
can be followed by a firmware or driver lockup. Reported symptoms include:

- `Failed to get patch semaphore`
- `driver own failed`
- `probe with driver mt7921e failed with error -5`
- `RTNETLINK answers: Connection timed out`
- `wlp2s0` disappearing or failing to return after the radio is re-enabled

#### Root-cause context

The suspected failure path is that the global RF-kill/radio switch
(`asus-wlan` or `phy0`) changes power state while the driver is managing both
the station and AP interfaces. This may interrupt firmware ownership or
access to an MCU semaphore. The driver can then fail to reacquire firmware
control, leaving the device unresponsive until it is reset.

This is a hardware-, firmware-, kernel-, and driver-specific failure mode,
not a universal behavior of all MediaTek adapters. The exact cause should be
confirmed from the logs on the affected machine. A software workaround does
not guarantee that the firmware lockup cannot recur.

#### Preventive workflow

When providing Internet through wired Ethernet while the hotspot is active:

1. Keep the global Wi-Fi radio enabled in GNOME Quick Settings.
2. Do not toggle the global Wi-Fi switch to disconnect the Wi-Fi network.
3. Disconnect the station connection while leaving the radio available:

   ```sh
   nmcli device disconnect wlp2s0
   ```

4. Use the wired Ethernet interface as the Internet uplink.
5. Keep `ap0` on a channel supported by the adapter/driver. Verify the
   interface combination with `iw list`.

If the Wi-Fi station connection is required, use the normal NetworkManager
connection controls while keeping the radio enabled. Do not assume that
disconnecting the client connection and disabling the radio are equivalent.

## 2. Executable Recovery Commands

> [!CAUTION]
> The PCIe reset is machine-specific and can disconnect devices. The ASUS EC
> procedure powers off the whole computer and requires physical access. Verify
> the PCI address, save work, and do not perform these steps remotely if you
> would lose access. Stop after the first step that restores `wlp2s0`.

If `wlp2s0` is missing with errors such as `driver own failed` or
`Failed to get patch semaphore`, use this staged procedure:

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

Only run the final two commands after the adapter has returned and the
hotspot's prerequisites are healthy. The PCI address `0000:02:00.0` is an
example; verify it with `lspci -D -nn`.

### Detailed recovery steps

Proceed in order and stop as soon as the wireless interface recovers. The
second and third tiers are disruptive and hardware-specific. Do not perform
them remotely if they could disconnect your only management connection.

#### Tier 1: Stop the hotspot service

Stop the service to remove activity from the AP interface before trying
device-level recovery:

```sh
sudo systemctl stop velan-hotspot.service
```

Check whether the interface returns:

```sh
iw dev
ip -brief link
nmcli device status
```

If the adapter recovers, inspect the logs and only restart the service after
the cause is understood:

```sh
journalctl -u velan-hotspot.service -b --no-pager
```

#### Tier 2: PCIe bus remove and rescan

Use this only if the adapter is confirmed at PCI address `0000:02:00.0` and
the driver has not recovered. Removing the device temporarily disconnects
all interfaces belonging to it. Verify the BDF with `lspci -D -nn` before
proceeding.

```sh
echo 1 | sudo tee /sys/bus/pci/devices/0000:02:00.0/remove
sleep 2
echo 1 | sudo tee /sys/bus/pci/rescan
```

Then check kernel and NetworkManager state:

```sh
dmesg | tail -100
ip -brief link
iw dev
nmcli device status
```

If the device does not reappear, do not repeatedly remove/rescan it. Save
relevant logs and proceed to a full system power-off if needed.

#### Tier 3: ASUS embedded-controller 60-second hard reset

This is a last-resort, physical recovery procedure for affected ASUS
hardware. It causes a complete shutdown and requires physical access:

1. Save work and perform a complete system power-off:

   ```sh
   sudo systemctl poweroff
   ```

2. After shutdown, unplug the AC adapter and all USB devices.
3. Hold the physical Power button continuously for 60 seconds. This is
   intended to drain residual 3.3 V M.2 standby power through the embedded
   controller.
4. Wait a further 10 seconds, reconnect power, and boot normally.
5. Once booted, clear the failed systemd state and start the hotspot only
   after confirming the wireless device is present:

   ```sh
   ip -brief link
   iw dev
   sudo systemctl reset-failed velan-hotspot.service
   sudo systemctl start velan-hotspot.service
   ```

The physical procedure is model-dependent. Consult the computer
manufacturer's instructions if the power-button behavior differs, and do
not open the chassis or disconnect internal components as part of this
procedure.

## 3. Verification & Diagnostics

### Common hotspot problems

#### `ap0` is missing

Check that the driver supports AP mode and the interface combination:

```sh
iw list
iw dev
ip -brief link
```

Confirm that the hotspot service is installed and inspect its logs:

```sh
systemctl status velan-hotspot.service
journalctl -u velan-hotspot.service -b --no-pager
```

Check for an existing `ap0` before attempting interface creation again. If
the adapter or driver cannot support simultaneous station/AP operation, use
a wired uplink or a separate supported Wi-Fi adapter.

#### NetworkManager changes or removes `ap0`

Confirm the udev rule is installed and matches the interface name. Reloading
rules does not necessarily retroactively change the management state of an
already-existing interface; inspect NetworkManager's device state and
recreate the interface through the service's supported procedure.

```sh
udevadm info /sys/class/net/ap0
nmcli device status
```

Avoid manually marking interfaces unmanaged as a permanent workaround unless
that behavior is understood and documented for the host.

#### Clients connect but have no IP address

Check that dnsmasq is running, bound to `ap0`, and using the intended DHCP
range. Check for address-pool conflicts with other local networks and inspect
the service logs. Confirm that the hotspot interface has the expected
`10.42.0.1/24` address.

```sh
ip address show dev ap0
systemctl status dnsmasq
journalctl -u dnsmasq -b --no-pager
```

The exact dnsmasq unit and log destination may differ if the implementation
uses a dedicated instance or launches dnsmasq under the hotspot service.

#### Clients have no Internet access

First determine whether local connectivity to `10.42.0.1` and DHCP work.
Then verify the selected uplink, IPv4 forwarding, firewalld zone assignment,
NAT/masquerading, and forwarding rules. Docker may install restrictive
forwarding behavior; inspect `DOCKER-USER` before changing it.

```sh
sysctl net.ipv4.ip_forward
firewall-cmd --zone=trusted --list-all
iptables -L DOCKER-USER -v -n
ip route
```

Do not add broad firewall accepts as a diagnostic shortcut. Determine which
interface and direction are blocked, make the smallest required change, and
verify that existing host and container firewall policy remains intact.

#### SSID or password changes do not take effect

Check that the active hostapd configuration is the file you changed and that
the service has reloaded it. Validate the SSID and passphrase against the
implementation's documented limits. Do not include the passphrase in shell
arguments, debug output, support requests, or public logs.

#### A client remains connected after being blocked

Check both persistent and active state: the MAC address should be in the
configured deny list and hostapd should have applied the updated ACL. A
client may need to be disconnected from the current session as well as denied
future association attempts. MAC filtering is not a substitute for WPA2
security because client addresses can be spoofed.

### Diagnostic commands

Collect these before changing firewall or driver state:

```sh
journalctl -u velan-hotspot.service -b --no-pager
journalctl -b _COMM=gnome-shell --no-pager
dmesg | grep -i mt7921e
iptables -L DOCKER-USER -v -n
firewall-cmd --zone=trusted --list-all
iw dev
nmcli device status
```

Redact SSIDs if they are private, passphrases, public IP addresses if
sensitive, and client MAC addresses before sharing diagnostic output.
Never attach `/etc/hostapd/hostapd.conf`, the deny list, QR-code images, or
backup files to a public issue.
