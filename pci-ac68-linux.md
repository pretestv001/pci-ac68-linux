# ASUS PCE-AC68 AC1900 WiFi PCIe Card — Linux Setup Guide

Tested on: Linux 7.0.0-15-generic (Ubuntu/Debian-based)  
Chipset: Broadcom BCM4360 (PCI ID `14e4:43a0`)  
Driver: `brcm80211` (built into kernel)

---

## Quick Setup (copy-paste)

### 1. Check if your adapter is detected

```bash
lspci -nn | grep -i wire
```

Expected output:
```
04:00.0 Network controller [0280]: Broadcom Inc. and subsidiaries BCM4360 802.11ac Dual Band Wireless Network Adapter [14e4:43a0] (rev 03)
```

### 2. Check that the driver is loaded

```bash
ls /sys/class/net/wlp4s0/device/driver
```

You should see `brcm80211` — this means the open-source driver is active and the interface is up.

### 3. Bring the interface up (if not already)

```bash
sudo ip link set wlp4s0 up
```

### 4. Unblock wireless (if blocked)

```bash
sudo rfkill unblock all
```

### 5. Scan for networks

```bash
sudo iw dev wlp4s0 scan | grep -E '^BSS|SSID:'
```

### 6. Connect to a network (WPA2-PSK example)

```bash
# Replace with your actual interface name, SSID, and password
WIFI_IFACE="wlp4s0"
WIFI_SSID="YourNetworkName"
WIFI_PASS="YourPassword"

sudo nmcli device wifi connect "$WIFI_SSID" password "$WIFI_PASS" ifname "$WIFI_IFACE"
```

### 7. Verify connection

```bash
ip addr show wlp4s0
ping -I wlp4s0 8.8.8.8 -c 3
```

---

## Troubleshooting

### Device not showing up?

```bash
# Reload the brcm driver
sudo modprobe -r brcmutil && sudo modprobe brcmutil
sudo modprobe -r brcmfmac && sudo modprobe brcmfmac
```

### PCI passthrough / VM issue

If running in a VM, the card needs PCI passthrough configured:
```bash
# On the host, ensure VT-d / IOMMU is enabled in BIOS
# Then vfio-pcibind the device:
sudo modprobe vfio-pci
echo "14e4 43a0" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id
```

### Low speed?

```bash
# Check current link speed
iw dev wlp4s0 link

# Set to optimal channel (5GHz recommended for AC)
sudo iw dev wlp4s0 set channel 36 width 80
```

---

## Key File Locations

| Purpose | Path |
|---|---|
| Wireless interface | `/sys/class/net/wlp4s0` |
| Driver module | `/sys/bus/pci/drivers/brcm80211/` |
| Firmware | `/lib/firmware/brcm/` |
| PCI device | `0000:04:00.0` |
| Device ID | `14e4:43a0` |

---

## How It Works

1. Kernel loads `brcmfmac` driver for the BCM4360 chip
2. Driver reads firmware from `/lib/firmware/brcm/brcmfmac4360-pcie.bin`
3. Network interface `wlp4s0` appears
4. `NetworkManager` or `wpa_supplicant` handles the connection

No manual compilation needed — the driver is in every modern kernel.